+++
title = "如何在服务端进行HTTPS抓包，使用eCapture"
date = "2026-12-18"
slug = "server-side-https-capture"
translationKey = "server-side-https-capture"
description = "以 Nginx 为例，介绍 curl SSLKEYLOGFILE、OpenSSL keylog 回调和 eCapture 三种 HTTPS 抓包与会话密钥采集方法。"
tags = ["Nginx", "HTTPS", "TLS", "eCapture", "Troubleshooting"]
draft = false
+++

本文以 Nginx 使用 TLS 的场景为例，介绍如何在服务端抓取 HTTPS 流量、获取会话密钥和查看明文。其他使用 TLS 的服务也可以沿用这套排查流程，具体的密钥采集方式取决于服务所用的 TLS 实现。

Nginx 常作为业务流量的第一道接入入口。排查请求有没有到达、客户端发了什么、服务端回了什么时，经常要在这一层抓包。

普通 HTTP 抓包可以直接读到请求行、响应头和正文。通常执行一次 `tcpdump`，抓一份包含请求和响应的 pcap 就够了。

HTTPS 也可以用一次 `tcpdump` 抓到连接和 TLS 记录，但请求和响应在包里是密文。要用 Wireshark 还原明文，还需要抓包中对应连接的 **TLS 会话密钥**。 [Wireshark TLS 解密说明](https://wiki.wireshark.org/TLS#tls-decryption)

2019 年时，同一个域名同时有 HTTP 和 HTTPS 流量还比较常见，很多问题只抓 HTTP 就能说明。现在大多数域名都走 HTTPS，用 TLS 防止传输内容被篡改。排查时遇到的绝大多数情况都需要抓 HTTPS。

## 一个简单的 Nginx 域名配置

```nginx
http {
    server {
        listen 80;
        listen 443 ssl;
        server_name www.a.test;

        ssl_certificate cert.pem;
        ssl_certificate_key key.pem;
        ssl_protocols TLSv1.2;

        location / {
            default_type text/plain;
            return 200 "hello from nginx\n";
        }
    }
}
```

## 能用 curl 复现时，从客户端保存 keylog

先开一个终端，抓取 443 端口的流量并保存到 `/tmp/a.pcap`。

```bash
tcpdump -i any port 443 -w /tmp/a.pcap
```

另开一个终端，用 curl 发起 HTTPS 请求，同时通过 `SSLKEYLOGFILE` 把这次连接的会话密钥写到 `/tmp/sslkeylog`。curl 使用的 TLS 后端需要支持这个环境变量。 [curl 的 SSLKEYLOGFILE 文档](https://curl.se/libcurl/c/libcurl-env.html)

```bash
SSLKEYLOGFILE=/tmp/sslkeylog \
  curl -k --resolve www.a.test:443:127.0.0.1 \
  https://www.a.test/
```

请求结束后，回到第一个终端按 `Ctrl+C` 停止抓包。在 Wireshark 打开 `/tmp/a.pcap`，到 **Preferences → Protocols → TLS → (Pre)-Master-Secret log filename** 选择 `/tmp/sslkeylog`，就可以解密这次连接的请求和响应。 [Wireshark 的 TLS 配置说明](https://wiki.wireshark.org/TLS#preference-settings)

## 客户端不方便抓时，怎么在服务端抓包

现场问题往往很难用 curl 复现。比如请求来自客户的手机 App，客户端既不方便抓包，也很难导出 `SSLKEYLOGFILE`。这时就在使用 TLS 的 Nginx 上抓 443 流量，同时在服务端记录会话密钥，等问题再次出现。对于已结束且双方都未记录密钥的连接，事后开启采集无法补齐旧 pcap 的密钥。

### 以前的做法是在服务端注册 keylog 回调 {#server-keylog-callback}

以前的做法是在 Nginx 里定制一个按域名导出 keylog 的功能。哪个域名需要抓 HTTPS 包，就给哪个域名开启 keylog 导出。

具体做法是在该域名的 `SSL_CTX` 上注册 OpenSSL 回调。OpenSSL 在生成会话密钥时把格式化的 keylog 记录作为 `line` 传给回调，Nginx 将它写入文件，每条记录占一行。下面用 `/tmp/ssldebug` 作为示例输出路径。 [Nginx 回调注册示例](#server-keylog-callback) · [OpenSSL 回调 API](https://docs.openssl.org/1.1.1/man3/SSL_CTX_set_keylog_callback/)

```c
/* 在 Nginx 初始化该域名的 SSL_CTX 时注册回调。 */
SSL_CTX_set_keylog_callback(conf->ssl.ctx, ngx_http_ssl_keylog_callback);

static void
ngx_http_ssl_keylog_callback(const SSL *ssl, const char *line)
{
    /* 将 line 写入 /tmp/ssldebug，并在行尾追加换行。 */
}
```

1. 开启目标域名的 keylog 导出功能，等配置生效，将会话密钥导出到 `/tmp/ssldebug`。
2. 另开一个终端，用 `tcpdump` 抓 443 端口，保存到 `/tmp/a.pcap`，等待目标 HTTPS 连接。
3. 用 Wireshark 打开 `/tmp/a.pcap`，在 TLS 设置里选择 `/tmp/ssldebug`，解密对应连接。
4. 排查结束后关闭该域名的 keylog 导出功能，确认配置恢复。

### 现在可以用 eCapture 临时跟踪 OpenSSL

eCapture 是一个开源的 eBPF 排障工具。它可以给正在运行的 Nginx 临时挂探针，用 **uprobe 和 uretprobe** 观察用户态 OpenSSL 函数的入口和返回。比如 `SSL_read` 成功返回时，Nginx 收到的数据已经解密。Nginx 调用 `SSL_write` 时，传进去的是准备加密的数据。eCapture 可以在这些位置观察明文，也可以从 OpenSSL 的会话状态中采集 TLS 会话密钥。 [eCapture OpenSSL 模块](https://github.com/gojue/ecapture#openssl-module)

本文使用 Linux x86-64 的 eCapture v1.5.0。从 GitHub 直接下载预编译包，解压后将可执行文件放到 `/tmp/ecapture-v1.5.0` 即可运行，无需编译。

```bash
curl -fL -o /tmp/ecapture-v1.5.0-linux-amd64.tar.gz \
  https://github.com/gojue/ecapture/releases/download/v1.5.0/ecapture-v1.5.0-linux-amd64.tar.gz
tar --no-same-owner -xzf /tmp/ecapture-v1.5.0-linux-amd64.tar.gz -C /tmp
install -m 0755 /tmp/ecapture-v1.5.0-linux-amd64/ecapture /tmp/ecapture-v1.5.0
/tmp/ecapture-v1.5.0 --version
```

#### 保存 session.keys，配合 tcpdump 解密

需要在 Wireshark 里结合握手、重传和时序分析时，先开一个终端，用 `tcpdump` 保存原始数据包。

```bash
tcpdump -i any port 443 -w /tmp/a.pcap
```

另开一个终端，用 eCapture 的 `keylog` 模式将会话密钥保存到 `/tmp/session.keys`。`--libssl` 填 Nginx 实际加载的库，本机是 `/usr/lib64/libssl.so.1.0.2k`，可以从 `/proc/<PID>/maps` 确认。使用同一份库的 worker 都在探针的挂载范围内。静态链接 OpenSSL 时，可以指定保留相关符号的 Nginx 可执行文件。

```bash
sudo /tmp/ecapture-v1.5.0 tls -m keylog \
  --libssl /usr/lib64/libssl.so.1.0.2k \
  --keylogfile "/tmp/session.keys"
```

两个终端都启动后，再发起 HTTPS 请求或等待目标连接。抓完按 `Ctrl+C` 停止采集。在 Wireshark 打开 `/tmp/a.pcap`，在 **Preferences → Protocols → TLS → (Pre)-Master-Secret log filename** 选择 `/tmp/session.keys`，即可解密对应连接。实际排查时，将 pcap 和 keylog 保存在只有排查人员能读的目录。 [Wireshark 的 TLS 配置说明](https://wiki.wireshark.org/TLS#preference-settings)

#### 直接在终端看明文

只想确认 Nginx 收到了什么、回了什么，可以用 `text` 模式直接看明文。

```bash
sudo /tmp/ecapture-v1.5.0 tls -m text \
  --libssl /usr/lib64/libssl.so.1.0.2k
```

另开终端发起 HTTPS 请求，再回到 eCapture 看输出。下面是本机访问 `www.a.com` 时的实测输出节选。

```text
2026-12-18T16:01:10+08:00 ??? PID:28442, Comm:nginx, Src:127.0.0.1:37732, Dest:127.0.0.1:443,
GET / HTTP/1.1
Host: www.a.com
Accept: */*
User-Agent: curl/7.29.0

2026-12-18T16:01:10+08:00 ??? PID:28442, Comm:nginx, Src:127.0.0.1:37732, Dest:127.0.0.1:443,
HTTP/1.1 200 OK
Content-Length: 2
Connection: keep-alive
Content-Type: application/octet-stream
Date: Fri, 18 Dec 2026 08:01:09 GMT
Server: openresty/1.19.3.1

ok
```

两条事件来自同一个 Nginx worker（`PID:28442`），对应同一条连到本地 443 端口的连接。第一条是 Nginx 解密后读到的 `GET /` 请求，包含 `Host` 和 `User-Agent`。第二条是 Nginx 加密前写出的响应，可以直接看到 `200 OK`、响应头和正文 `ok`。看完按 `Ctrl+C` 停止采集。
