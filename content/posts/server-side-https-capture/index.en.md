+++
title = "How to Capture HTTPS Traffic on the Server with eCapture"
date = "2026-12-18"
slug = "server-side-https-capture"
translationKey = "server-side-https-capture"
description = "Capture and decrypt HTTPS traffic at Nginx with curl SSLKEYLOGFILE, OpenSSL keylog callbacks, and eCapture keylog or plaintext tracing."
tags = ["Nginx", "HTTPS", "TLS", "eCapture", "Troubleshooting"]
draft = false
+++

This article uses an Nginx setup with TLS as an example to explain how to capture HTTPS traffic on the server, obtain session secrets, and inspect plaintext. The same troubleshooting workflow applies to other services that use TLS; the method for collecting secrets depends on their TLS implementation.

Nginx often serves as the first entry point for application traffic. When investigating whether a request arrived, what the client sent, or what the server returned, this is often where we capture packets.

With ordinary HTTP, a packet capture exposes request lines, response headers, and bodies directly. Usually, running `tcpdump` once to collect a pcap containing requests and responses is sufficient.

A single `tcpdump` capture can also record connections and TLS records for HTTPS, but the requests and responses are encrypted. To recover plaintext in Wireshark, we also need the **TLS session secrets** for the connections in that capture. [Wireshark TLS decryption guide](https://wiki.wireshark.org/TLS#tls-decryption)

In 2019, it was still common for the same domain to carry both HTTP and HTTPS traffic, and an HTTP capture could explain many problems. Today, most domains use HTTPS, with TLS protecting traffic against tampering. Most troubleshooting scenarios therefore require capturing HTTPS.

## A simple Nginx configuration for a domain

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

## When curl can reproduce the problem, save a key log on the client

Open a terminal and capture traffic on port 443 to `/tmp/a.pcap`.

```bash
tcpdump -i any port 443 -w /tmp/a.pcap
```

In another terminal, send an HTTPS request with curl and use `SSLKEYLOGFILE` to save the session secrets for this connection to `/tmp/sslkeylog`. The TLS backend used by curl must support this environment variable. [curl SSLKEYLOGFILE documentation](https://curl.se/libcurl/c/libcurl-env.html)

```bash
SSLKEYLOGFILE=/tmp/sslkeylog \
  curl -k --resolve www.a.test:443:127.0.0.1 \
  https://www.a.test/
```

After the request finishes, return to the first terminal and press `Ctrl+C` to stop the capture. Open `/tmp/a.pcap` in Wireshark, go to **Preferences → Protocols → TLS → (Pre)-Master-Secret log filename**, and select `/tmp/sslkeylog`. Wireshark can then decrypt the requests and responses on this connection. [Wireshark TLS preference settings](https://wiki.wireshark.org/TLS#preference-settings)

## Capture on the server when client-side collection is impractical

Production issues are often difficult to reproduce with curl. For example, a request may come from a customer's mobile app, where neither capturing packets nor exporting `SSLKEYLOGFILE` is convenient. In that case, capture port 443 traffic on the Nginx instance using TLS and record session secrets on the server while waiting for the problem to recur. If a connection has already ended and neither endpoint recorded its secrets, starting collection afterward cannot recover the missing secrets for an old pcap.

### The earlier approach: register a keylog callback on the server {#server-keylog-callback}

Previously, we customized Nginx to export key logs per domain. We enabled keylog export for whichever domain needed an HTTPS capture.

The implementation registers an OpenSSL callback on that domain's `SSL_CTX`. When OpenSSL generates session secrets, it passes a formatted keylog record to the callback as `line`. Nginx writes it to a file, one record per line. The following example uses `/tmp/ssldebug` as the output path. [Nginx callback registration example](#server-keylog-callback) · [OpenSSL callback API](https://docs.openssl.org/1.1.1/man3/SSL_CTX_set_keylog_callback/)

```c
/* Register the callback when Nginx initializes this domain's SSL_CTX. */
SSL_CTX_set_keylog_callback(conf->ssl.ctx, ngx_http_ssl_keylog_callback);

static void
ngx_http_ssl_keylog_callback(const SSL *ssl, const char *line)
{
    /* Write line to /tmp/ssldebug and append a newline. */
}
```

1. Enable keylog export for the target domain, wait for the configuration to take effect, and export session secrets to `/tmp/ssldebug`.
2. In another terminal, use `tcpdump` to capture port 443 traffic to `/tmp/a.pcap` and wait for the target HTTPS connection.
3. Open `/tmp/a.pcap` in Wireshark and select `/tmp/ssldebug` in the TLS settings to decrypt the corresponding connections.
4. When troubleshooting is complete, disable the domain's keylog export and confirm that its configuration is restored.

### Export a process’s TLS key log with eBPF

We built an internal HTTPS troubleshooting tool that uses the same eBPF approach as eCapture. Uprobes and uretprobes observe OpenSSL function calls in a running process. They can collect TLS session secrets from OpenSSL session state and write a key log Wireshark can read. They can also observe decrypted data after a successful `SSL_read` and plaintext passed to `SSL_write` before encryption. The examples below use the open-source eCapture tool to demonstrate both modes. [eCapture OpenSSL module](https://github.com/gojue/ecapture#openssl-module)

This article uses eCapture v1.5.0 for Linux x86-64. Download the prebuilt archive directly from GitHub, extract it, and install the executable at `/tmp/ecapture-v1.5.0`. No compilation is needed.

```bash
curl -fL -o /tmp/ecapture-v1.5.0-linux-amd64.tar.gz \
  https://github.com/gojue/ecapture/releases/download/v1.5.0/ecapture-v1.5.0-linux-amd64.tar.gz
tar --no-same-owner -xzf /tmp/ecapture-v1.5.0-linux-amd64.tar.gz -C /tmp
install -m 0755 /tmp/ecapture-v1.5.0-linux-amd64/ecapture /tmp/ecapture-v1.5.0
/tmp/ecapture-v1.5.0 --version
```

First, identify the `libssl` that OpenResty uses. On this host, `ldd` resolves it to `/lib64/libssl.so.10`. Use `readlink -f` to find the real library file behind that symlink.

```bash
ldd /usr/local/openresty/nginx/sbin/nginx | fgrep ssl
readlink -f /lib64/libssl.so.10
```

The output below omits the load address from `ldd`.

```text
libssl.so.10 => /lib64/libssl.so.10
/usr/lib64/libssl.so.1.0.2k
```

That is the path used for `--libssl` below. If the process was launched with a custom library search path, check `/proc/<PID>/maps` for the actual file. For statically linked OpenSSL, use the Nginx executable if it retains the relevant symbols.

#### Save session.keys and decrypt a tcpdump capture

When you need to analyze handshakes, retransmissions, and timing together in Wireshark, first open a terminal and save the original packets with `tcpdump`.

```bash
tcpdump -i any port 443 -w /tmp/a.pcap
```

In another terminal, use eCapture's `keylog` mode to save session secrets to `/tmp/session.keys`.

```bash
sudo /tmp/ecapture-v1.5.0 tls -m keylog \
  --libssl /usr/lib64/libssl.so.1.0.2k \
  --keylogfile "/tmp/session.keys"
```

Once both terminals are collecting, send HTTPS requests or wait for the target connection. Press `Ctrl+C` to stop collection when finished. Open `/tmp/a.pcap` in Wireshark and select `/tmp/session.keys` under **Preferences → Protocols → TLS → (Pre)-Master-Secret log filename** to decrypt the corresponding connections. During an actual investigation, keep the pcap and key log in a directory readable only by the people handling the investigation. [Wireshark TLS preference settings](https://wiki.wireshark.org/TLS#preference-settings)

#### Inspect plaintext directly in the terminal

If you only need to confirm what Nginx received and returned, use `text` mode to inspect plaintext directly.

```bash
sudo /tmp/ecapture-v1.5.0 tls -m text \
  --libssl /usr/lib64/libssl.so.1.0.2k
```

Send an HTTPS request from another terminal, then return to eCapture to inspect the output. The following excerpt was captured locally while accessing `www.a.com`.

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

Both events come from the same Nginx worker, `PID:28442`, and correspond to the same connection to local port 443. The first shows the `GET /` request read by Nginx after decryption, including `Host` and `User-Agent`. The second shows the response written by Nginx before encryption, exposing `200 OK`, the response headers, and the body `ok`. Press `Ctrl+C` to stop collection when finished.

#### eCapture has no SNI filter

Several HTTPS domains often share an IP address, port 443, and the same `libssl` file. When troubleshooting a single domain, we usually start with the SNI in the TLS handshake to narrow down the connections. The `tls` command in eCapture v1.5.0 and v2.12.2 has no option like `--sni www.a.com`. When the probe is attached to a shared library, traffic for several domains can appear in the output. With a pcap and key log, use `tls.handshake.extensions_server_name == "www.a.com"` in Wireshark to locate the connections. [eCapture v2.12.2 TLS options](https://github.com/gojue/ecapture/blob/v2.12.2/cli/cmd/tls.go) · [Wireshark SNI filter field](https://www.wireshark.org/docs/dfref/t/tls.html)
