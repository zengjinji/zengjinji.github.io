+++
title = "nginx master进程内存翻倍解决"
description = "记录 nginx reload 后 master 与 worker 进程内存翻倍的排查、复现，以及通过 malloc_trim 和 jemalloc purge 归还空闲内存的处理。"
date = "2023-07-31"
lastmod = "2026-12-11"
slug = "nginx-master-memory-doubling"
translationKey = "nginx-master-memory-doubling"
tags = ["Nginx", "glibc", "jemalloc", "Troubleshooting"]
draft = false
+++

## 1. 问题

某天，线上生产环境发现一个问题：

某一台机器上的 nginx 进程占用的内存是其他机器的 2 倍，尝试对 nginx 进行 reload 后，并没有恢复。

内存占用翻倍的机器：

![内存占用翻倍机器上的 nginx master 和 worker 进程](/posts/nginx-master-memory-doubling/images/1.jpg)

正常机器：

![正常机器上的 nginx master 和 worker 进程](/posts/nginx-master-memory-doubling/images/2.jpg)

## 2. 分析

1. 每次 reload 或者启动时，worker 进程从 master 进程 fork 出来，所以 reload 后 worker 进程的内存和 master 进程内存大小应该保持一致。

2. 由于 master 进程 reload 时，是先用一个全新的结构体解析配置后，再 free 释放原有配置的结构体，所以 master 进程在 reload 过程中，会短暂地保持 2 个结构体（内存 2 倍），再变为 1 个全新配置结构体（内存正常）。所以猜测 2 倍的原因和这个原理有关，很可能是内存泄漏，没有释放原有结构体。

3. 在内存占用 2 倍的机器上对 nginx 进行不断的 reload，发现内存保持不变，依然保持 2 倍。所以推翻第 2 步的猜测：若是 nginx 每次 reload 都泄漏配置内存，那每次 reload 都会造成内存不断增长，而不是一直保持 2 倍状态。

4. 由于 nginx 中使用的是 glibc 的 `malloc` / `free`，即在程序中调用 `malloc` 函数开辟一段空间后，再次调用 `free` 函数，程序会把开辟的空间还给 glibc，但是 glibc 不一定会把内存还给操作系统。因此怀疑需要加上一个 `malloc_trim(0)`，尝试将空闲内存归还给操作系统。

## 3. 复现

### 3.1 准备

在本地机器上准备一个简单的 nginx，配置中包含众多 `server {}` 块。server 数量多时比较容易复现。

`nginx.conf` 配置如下：

```nginx
worker_processes  1;
error_log  logs/error.log  debug;
events {
    worker_connections  1024;
}

http {
    include       mime.types;
    default_type  application/octet-stream;
    server_names_hash_max_size 8192;
    server_names_hash_bucket_size 256;
    server {
        listen 80;
        location / {
            root html;
        }
    }
    include server/*.conf;
}
```

`server` 目录下是一组包含 `server {}` 块的配置文件，例如：

```nginx
server {
        listen 80;
        server_name www.a.com1;
        location / {
                return 200 okokokokok;
        }
 }
server {
        listen 80;
        server_name www.a.com2;
        location / {
                return 200 okokokokok;
        }
 }
####大量不同server_name 的server{}
```

### 3.2 测试

启动 nginx，观察当前内存：

![nginx 启动后的初始内存占用](/posts/nginx-master-memory-doubling/images/3.jpg)

进行 reload 操作，再次观察当前内存，发现内存翻了一倍：

![nginx reload 前后的内存占用对比](/posts/nginx-master-memory-doubling/images/4.jpg)

## 4. 解决

在 `src/os/unix/ngx_process_cycle.c` 中，解析完新配置并释放旧配置的结构体后，增加一行 `malloc_trim(0)`，然后重新编译。再次启动 nginx 并执行 reload，观察到内存不再翻倍。

![在 nginx master 的 reload 路径中加入 malloc_trim(0)](/posts/nginx-master-memory-doubling/images/5.jpg)

有些 nginx 使用 jemalloc 替换了 glibc 的内存分配器，也可能遇到这个问题。对应的处理需要将 `malloc_trim` 函数替换为 `mallctl`，同时加上三个 jemalloc 头文件。原文中的代码差别如下：

```diff
12,15d11
< #include <jemalloc/jemalloc.h>
< #include <jemalloc/internal/jemalloc_internal_defs.h>
< #include <jemalloc/internal/util.h>
<
235c231
< 	    mallctl("arena." STRINGIFY(MALLCTL_ARENAS_ALL) ".purge", NULL, NULL, NULL, 0);
---
> 	    malloc_trim(0);
```

---

本文最初发表于[天翼云开发者社区](https://www.ctyun.cn/developer/article/444952717525061)，原始发布日期为 2023-07-31。迁移至个人博客时调整了标题和排版。
