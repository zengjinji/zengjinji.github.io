+++
title = "Python 3 aiohttp 服务内存泄漏排查"
date = "2026-12-01"
slug = "python-aiohttp-memory-leak"
translationKey = "python-aiohttp-memory-leak"
description = "从约 325 GiB 的 RSS 出发，结合 Memray、pymalloc arena 抽样和请求头对象，定位 multidict 6.3.1 的引用计数缺陷。"
tags = ["Python", "aiohttp", "multidict", "ARM64", "Troubleshooting"]
draft = false
+++

> 线上节点触发内存告警后，发现一个使用 aiohttp 的 Python 3 健康检查进程 RSS 持续涨到了约 325 GiB。结合 Memray 分配记录、原进程的堆采样和源码对比，最终定位到 `multidict 6.3.1` 的 `CIMultiDict` 构造器漏掉了一次请求头列表的引用释放。线上升级到 `multidict 6.7.1` 后，RSS 不再持续增长。

`health_web` 是一个使用 aiohttp 的 Python 健康检查脚本。

线上发现异常时，`health_web` 已经连续运行约两个月，两台 ARM64 节点上的进程 RSS 都涨到了约 325 GiB。处置时要先切走异常节点的业务流量，再保留原进程和 PID 取证。重启会释放已经积累在堆里的对象，新进程短时间内未必复现。因此，这次排查需要在原进程上直接读 `/proc`，并用 GDB 等工具检查现场。

同一批线上机器出现了相同的问题。Memray 截图取自其中一台，后续用节点 A 和节点 B 展示堆排查。进程名和 PID 以各台机器的现场记录为准。输出只摘录用于判断的字段。

## 先用 Memray 找到 aiohttp 的分配位置

Memray 的实时采集中，归到 aiohttp 请求接收函数的在用分配比较显眼。我先怀疑请求处理过程中有对象被长期保留。安装 Memray 时使用运行服务的 Python 解释器。 [Memray 安装文档](https://bloomberg.github.io/memray/getting_started.html#installation)

```bash
/usr/bin/python3.9 -m pip install --only-binary=:all: memray
```

这次用 `memray attach` 直接跟踪已经在运行的线上进程，保留了原进程。用截图中的 PID 举例，下面的命令会打开实时视图。 [Memray attach 文档](https://bloomberg.github.io/memray/attach.html)

```bash
sudo /usr/bin/python3.9 -m memray attach 11002
```

下图来自这批故障机器中 PID 为 `11002` 的现场进程。截图时已跟踪 843.9 秒，`Heap Usage` 显示 32.922 MB，对应这次 Memray 跟踪中仍在使用的分配。

![Memray 实时视图，按 Own Bytes 排序后 aiohttp.web_protocol 的 data_received 位于首行](/posts/python-aiohttp-memory-leak/health-web-blog-assets/memray-live-aiohttp.png)

按 `Own Bytes` 排序时，首行是 `aiohttp.web_protocol` 的 `data_received`。它的 `Own Bytes` 为 11.912 MB，占 36.18%，`Total Bytes` 为 12.175 MB。`Own Bytes` 统计归到该函数自身的分配，`Total Bytes` 还包含它调用的函数。图中也能看到路由匹配的 `resolve` 和写响应头的 `_write_headers`。 [Memray 实时表格字段说明](https://bloomberg.github.io/memray/live.html#overview)

`data_received` 处理普通 HTTP 请求时会调用 `self._request_parser.feed_data(data)`，所以先把怀疑范围缩到入站请求解析。图里可见的是 attach 后、截图时仍在使用的几十 MB 分配。要确认这条线索能否解释长期涨到 325 GiB 的 RSS，我转到同一批受影响的节点 A、B，直接检查其原进程里已经积累的堆对象。 [aiohttp 3.11.16 的 data_received 源码](https://github.com/aio-libs/aiohttp/blob/v3.11.16/aiohttp/web_protocol.py#L372-L390)

## 回到原进程检查 300 多 GiB RSS 的构成

我用 `ps` 确认异常节点上要保留和检查的进程。

```text
[root@vbox] #ps aux | grep '[h]ealth_web'
root  11030  6.8  60.0  320816512  320715200  ?  Ssl  Sep22  5759:44  health_web
```

`health_web` 占了节点 A 约 60% 的机器内存。我先怀疑堆里积累了对象，于是按 PID 看匿名内存、文件映射和共享内存各占多少。

```text
[root@vbox] #PID=11030
[root@vbox] #grep -E '^(Name|VmSize|VmRSS|VmSwap|RssAnon|RssFile|RssShmem|Threads):' "/proc/$PID/status"
Name:        health_web
VmSize:      320836224 kB
VmRSS:       320734784 kB
RssAnon:     320729216 kB
RssFile:          5568 kB
RssShmem:            0 kB
VmSwap:              0 kB
Threads:             2
[root@vbox] #sudo readlink "/proc/$PID/exe"
/usr/bin/python3.9
```

`VmRSS` 约 305.88 GiB，`RssAnon` 几乎一样大。要进一步确认这部分内存是否由该进程独占，以及集中在哪些映射里，我又查了 `smaps_rollup` 和 `pmap`。

```text
[root@vbox] #sudo cat "/proc/$PID/smaps_rollup"
Rss:            320736320 kB
Pss_File:            1807 kB
Private_Dirty:  320730752 kB
Anonymous:      320730752 kB
AnonHugePages:  265289728 kB
Swap:                   0 kB
[root@vbox] #sudo pmap -x "$PID" | sort -k3,3nr | head -n 12
0000ffbf9b0e0000  134193152  134193152  134193152  rw---  [ anon ]
0000ffdf998f0000   67145728   67145728   67145728  rw---  [ anon ]
0000ffb326b10000   52139776   52139712   52139712  rw---  [ anon ]
0000ffef9bd00000   33572864   33572864   33572864  rw---  [ anon ]
```

`Anonymous` 和 `Private_Dirty` 都约为 305.87 GiB，排查范围缩到了进程独占的匿名内存。排在前面的 VMA 很大，但一段地址范围可以覆盖很多相邻分配。下一步需要判断其中有多少还在被活跃对象使用。 [Linux smaps 文档](https://man7.org/linux/man-pages/man5/proc_pid_smaps.5.html)

## 检查现存连接和透明大页

服务走 HTTP，我接着怀疑是不是 keep-alive 连接积得太多。节点 A 的文件描述符数和 8100 端口上的 TCP 状态可以先给出量级。

```text
[root@vbox] #sudo ls -1 "/proc/$PID/fd" | wc -l
136
[root@vbox] #sudo ss -Htanp '( sport = :8100 )' |
  awk -v pid="$PID" 'index($0, "pid=" pid ",") {count[$1]++}
                    END {for (state in count) print state, count[state]}'
LISTEN 2
ESTAB 128
```

进程当时有 2 个线程和 128 条已建立连接，「当前有海量连接同时存着请求」这个猜测说服力下降了。与此同时，`smaps_rollup` 里有约 253 GiB 的 `AnonHugePages`。我在同样异常的节点 B 上确认页大小和 THP 配置，看看大映射跟机器环境有什么关系。

```text
[root@vbox] #uname -m
aarch64
[root@vbox] #getconf PAGESIZE
65536
[root@vbox] #cat /sys/kernel/mm/transparent_hugepage/enabled
[always] madvise never
[root@vbox] #cat /sys/kernel/mm/transparent_hugepage/hpage_pmd_size
536870912
```

节点 B 的基础页为 64 KiB，THP 处于 `always`，PMD 尺寸为 512 MiB。这组参数帮助解释映射的页大小。接下来要查的是这些页里的 Python 小对象块有多少还在用，多少已经空出来了。

## 验证 pymalloc arena 里还有多少活跃块

如果大部分 arena 都已经空了，排查就该继续看分配器的回收和碎片情况。如果抽样 arena 仍接近满载，就该查活跃块里装的是什么。我先在节点 B 用 GDB 读取原进程的 pymalloc arena 计数和表指针。attach 会短暂停住进程，适合在节点摘流后执行。命令末尾用 `detach` 让目标进程继续运行。

```text
[root@vbox] #PID=11026
[root@vbox] #sudo env DEBUGINFOD_URLS= gdb -nx -q -batch \
  -iex 'set auto-load off' -p "$PID" \
  -ex 'p narenas_currently_allocated' \
  -ex 'p narenas_highwater' \
  -ex 'p maxarenas' \
  -ex 'p/x arenas' \
  -ex 'detach'
No symbol "narenas_currently_allocated" in current context.
No symbol "arenas" in current context.
```

这条路暂时读不到 arena 计数，我又看了一下用 PyHeap 做完整堆转储的余量。

```text
[root@vbox] #sudo df -hT "/proc/$PID/root/tmp" /var/tmp
Filesystem  Type   Size  Used  Avail  Use%  Mounted on
tmpfs       tmpfs  255G   64K   255G    1%  /tmp
/dev/sda3   ext4   147G   60G    80G   43%  /
[root@vbox] #awk '/^MemAvailable:/ {print}' /proc/meminfo
MemAvailable:   17353664 kB
```

`/tmp` 虽然显示还有 255 GiB，但它是 tmpfs，机器的 `MemAvailable` 只有约 16.6 GiB。全量构建对象图的时间和额外空间开销都难以控制，这时更合适的问题是能不能直接抽取一小部分 arena 读对象头。

### 用 health_web_heap_sample.py 取样

`health_web_heap_sample.py` 是这次排查编写的临时诊断脚本。它用原进程的 PID 做两件事。先估算 pymalloc 的 arena 总容量，再抽样看看里面主要是活跃对象还是空闲空间，以及活跃对象是什么类型。这样即使 GDB 缺少 arena 表的符号，也能从还在运行的进程取到证据。

脚本先从 `/proc/<pid>/maps` 选出候选范围，再以只读方式从 `/proc/<pid>/mem` 验证表结构。现场有一段约 96 MiB 的匿名映射。按该 CPython 3.9 构建的 64 位布局，`2^21 × 48` 字节正好是 96 MiB，再加上分配器头部和页对齐，就与候选映射的尺寸吻合。脚本还核对了表项指向的 arena 地址、pool 计数和 pool 记录里的 arena 索引。 [CPython 3.9.9 的 pymalloc 源码](https://github.com/python/cpython/blob/v3.9.9/Objects/obmalloc.c)

找到表后，脚本统计映射中的 arena 数量，随机抽取 24 个 arena，根据 pool 的空闲链和对象头统计活跃块及其类型。它读取的是运行中的现有堆，读取上限为 112 MiB。`arena_mapping_GiB` 来自 arena 表，活跃块比例和类型分布来自抽样。加上 `--details` 还能看列表、元组里的子对象类型和字符串分类。

下面节选了采样主流程。`proc` 指向 `/proc/<pid>`，`page` 是基础页大小。完整脚本包含 arena 表校验、对象类型识别以及读取上限的检查。附件用示例域名代替了现场探测配置值。 [完整脱敏脚本](/posts/python-aiohttp-memory-leak/health-web-blog-assets/health_web_heap_sample.py)

```python
with (proc / "mem").open("rb", buffering=0) as source:
    memory = Memory(proc, source.fileno())
    table, _ = locate_table(memory, page)
    rng = random.Random(39)
    current, _, _, entries = scan_table(memory, table, page, rng)
    accepted, _, sizes, types, _ = sample_blocks(
        memory, table, entries, rng, details
    )

sampled_bytes = accepted * ARENA_BYTES
live_percent = round(100 * sum(sizes.values()) / sampled_bytes, 1) if sampled_bytes else None
result = {
    "arena_mapping_GiB": round(current * ARENA_BYTES / GIB, 2),
    "sampled_live_block_percent": live_percent,
    "type_then_estimated_live_KiB_in_sample": [
        [name, round(value / 1024, 1)] for name, value in types.most_common(12)
    ],
}
```

把脚本复制到节点 A 的 `/tmp` 后，用保留的 PID 跑了一次基本采样。

```text
[root@vbox] #PID=11030
[root@vbox] #sudo /usr/bin/python3.9 -B /tmp/health_web_heap_sample.py "$PID"
{
  "rss_GiB": 325.55,
  "arenas_mapped": 1332998,
  "arena_mapping_GiB": 325.44,
  "sampled_arenas": 24,
  "sampled_live_block_percent": 98.3,
  "object_headers_sampled": 9216,
  "type_then_estimated_live_KiB_in_sample": [
    ["str", 3566.8],
    ["tuple", 1761.4],
    ["list", 380.6],
    ["<unidentified>", 328.9]
  ],
  "target_MiB_read": 102.25
}
```

按每个 arena 256 KiB 计算，总容量几乎和 RSS 重合，抽样 arena 的活跃块占比又到了 98.3%。这让「大部分都是空闲块或碎片」的怀疑降了优先级。按抽样活跃字节估算，`str`、`tuple` 和 `list` 合计约占 94%。下一步是看这些容器装了什么，找到能在源码里识别的对象形状。

## 用容器的内容验证请求头假设

只看字符串和元组，很难判断是请求头、业务缓存还是别的中间对象。我给采样加了 `--details`，跟进一级容器元素，先看到大量 `(str, str)` 和 `(multidict._multidict.istr, str)` 二元组。看到 `istr` 后，我开始怀疑是 aiohttp 的解码头，进一步统计了白名单内的标准头名，以及值和已知探测配置是否相符。

```text
[root@vbox] #sudo /usr/bin/python3.9 -B /tmp/health_web_heap_sample.py --details "$PID"
{
  "rss_GiB": 325.61,
  "arena_mapping_GiB": 325.5,
  "target_MiB_read": 102.72,
  "object_details": {
    "container_shape_then_count": [
      ["tuple[2](str, str)", 472],
      ["tuple[2](multidict._multidict.istr, str)", 438],
      ["list[2](tuple, tuple)", 129]
    ],
    "list_length_and_first_pair_keys_or_types_then_count": [
      [2, ["host", "via"], 128],
      [11, ["host", "user-agent", "accept", "str + str"], 23],
      [2, ["host", "connection"], 1]
    ],
    "configured_probe_value_then_count": [
      ["configured upstream-check host", 154],
      ["configured monitor host", 103],
      ["configured LVS probe URL", 95]
    ]
  }
}
```

128 个反复出现的 `Host` 和 `Via` 头部列表，加上命中的探测配置，把范围缩到了入站请求头。我回到仓库里查 handler 和服务入口，想看业务代码是否保存过这些头部。

```text
[root@vbox] #rg -n 'async def health|add_route|make_handler|create_server' health_web.py
69:async def health(request):
82:    app.router.add_route('GET', '/probe/{name}', health)
83:    srv = await loop.create_server(app.make_handler(), ['127.0.0.1', '127.0.0.2'], sport)
```

`/probe/{name}` 的业务逻辑是检查探测文件并返回响应。Memray 指向接收数据的 `data_received`，原进程的堆采样认出了成批的请求头列表。两条线索都指向入站处理，我接着查 aiohttp 在进入 handler 前如何构造和释放解码后的头部。

## 比较 Python 和 aiohttp 版本后追到 multidict

最初的疑点是旧节点用 Python 3.6 运行正常，异常节点用的是 Python 3.9。我在本地 Python 3.9 镜像里跑了 104,000 次正常探测，内存趋于稳定。既然同为 Python 3.9 的两套环境表现不同，我开始查差异是否出在实际安装的库上。安装脚本有跳过已安装 aiohttp 的分支，所以我直接查了目标服务器，并查看进程的 `maps` 来确认加载了哪些 C 扩展。

```text
[root@vbox] #sudo /usr/bin/python3.9 -B -m pip show aiohttp multidict yarl |
  grep -E '^(Name|Version|Location):'
Name: aiohttp
Version: 3.11.16
Location: /usr/local/lib64/python3.9/site-packages
Name: multidict
Version: 6.3.1
Location: /usr/local/lib64/python3.9/site-packages
Name: yarl
Version: 1.18.3
Location: /usr/local/lib64/python3.9/site-packages
```

再查旧进程实际加载的扩展。这里从 `maps` 里只取路径列。

```text
[root@vbox] #sudo awk '$6 ~ /\/(aiohttp|multidict|yarl)\/.*\.so$/ {print $6}' "/proc/$PID/maps" |
  sort -u
/usr/local/lib64/python3.9/site-packages/aiohttp/_http_parser.cpython-39-aarch64-linux-gnu.so
/usr/local/lib64/python3.9/site-packages/multidict/_multidict.cpython-39-aarch64-linux-gnu.so
/usr/local/lib64/python3.9/site-packages/yarl/_quoting_c.cpython-39-aarch64-linux-gnu.so
```

最初的本地 amd64 镜像用的是 aiohttp 3.13.3、multidict 6.7.1 和 yarl 1.22.0。当时还观察到一个用 aiohttp 3.13.5 的正常节点。我一度怀疑新版解析器改了头部的释放方式，便对照了 3.11.16 和 3.13.5 的 C 源码。两版都会先把解码后的头部追加进列表，再调用 `CIMultiDict(self._headers)`。这让我转向检查构造器对这个入参做了什么。 [aiohttp 3.11.16 解析器源码](https://github.com/aio-libs/aiohttp/blob/v3.11.16/aiohttp/_http_parser.pyx#L356-L394) · [aiohttp 3.13.5 解析器源码](https://github.com/aio-libs/aiohttp/blob/v3.13.5/aiohttp/_http_parser.pyx#L383-L427)

上游的 #1117 正好报告了 multidict 6.3.1 的泄漏。我怀疑修复处会涉及输入列表的引用计数，于是从两个源码包里抽出参数解析和构造器，对比 6.3.1 到 6.3.2 的变化。 [6.3.1 源码包](https://pypi.org/project/multidict/6.3.1/#files) · [6.3.2 源码包](https://pypi.org/project/multidict/6.3.2/#files)

```text
[root@vbox] #for v in 6.3.1 6.3.2; do
  tar -xOf "multidict-$v.tar.gz" "multidict-$v/multidict/_multidict.c" |
    sed -n '/^_multidict_extend_parse_args(/,/^}/p; /^cimultidict_tp_init(/,/^}/p' \
    > "multidict-$v-init.c"
done
[root@vbox] #diff -u multidict-6.3.1-init.c multidict-6.3.2-init.c
     if (_multidict_extend(self, arg, kwds, "CIMultiDict", 1) < 0) {
-        return -1;
+        goto fail;
     }
+    Py_CLEAR(arg);
     return 0;
+fail:
+    Py_CLEAR(arg);
+    return -1;
 }
```

构造器的参数解析通过 `Py_NewRef` 取得输入对象的新引用。6.3.1 的构造器返回时漏掉了释放，diff 显示 6.3.2 在成功和失败路径上都补了 `Py_CLEAR(arg)`。这也对上了前面的堆样本。即使解析器为下一条请求换了列表，那次额外的 C 引用计数仍然存在，原列表连同二元组和字符串一起留在内存里。 [multidict 上游问题 #1117](https://github.com/aio-libs/multidict/issues/1117) · [上游修复 #1121](https://github.com/aio-libs/multidict/pull/1121) · [6.3.2 变更记录](https://multidict.aio-libs.org/en/stable/changes/)

## 线上替换后的 RSS

在线上分别替换了这两个依赖，观察 `health_web` 的 RSS。

| 线上替换项 | 替换前 | 替换后 | RSS 观察 |
| --- | --- | --- | --- |
| `multidict` | `6.3.1` | `6.7.1` | 不再持续增加 |
| `aiohttp` | `3.11.16` | `3.13.5` | 仍然持续增加 |

## 结论

这次内存持续增长由 `multidict 6.3.1` 的引用计数缺陷引起。`CIMultiDict` 的 C 构造器多持有了一次输入列表的引用，旧请求头列表及其中的对象随请求积累。线上替换后的 RSS 变化与堆采样和上游修复一致。
