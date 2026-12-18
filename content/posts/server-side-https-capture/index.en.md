+++
title = "How to Capture HTTPS Traffic on the Server with eCapture"
date = "2026-12-18"
slug = "server-side-https-capture"
translationKey = "server-side-https-capture"
description = "Capture and decrypt HTTPS traffic at Nginx with curl SSLKEYLOGFILE, OpenSSL keylog callbacks, and eCapture keylog or plaintext tracing."
tags = ["Nginx", "HTTPS", "TLS", "eCapture", "Troubleshooting"]
draft = false
+++

This article uses Nginx terminating TLS as an example to explain how to capture HTTPS traffic on the server, obtain session secrets, and inspect plaintext. The same troubleshooting workflow applies to other services that terminate TLS; the method for collecting secrets depends on their TLS implementation.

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

Production issues are often difficult to reproduce with curl. For example, a request may come from a customer's mobile app, where neither capturing packets nor exporting `SSLKEYLOGFILE` is convenient. In that case, capture port 443 traffic on the Nginx instance terminating TLS and record session secrets on the server while waiting for the problem to recur. If a connection has already ended and neither endpoint recorded its secrets, starting collection afterward cannot recover the missing secrets for an old pcap.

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

### Use eCapture to trace OpenSSL temporarily

eCapture is an open-source eBPF troubleshooting tool. It can temporarily attach probes to a running Nginx instance, using **uprobes and uretprobes** to observe entry to and return from OpenSSL functions in user space. For example, when `SSL_read` returns successfully, the data received by Nginx has already been decrypted. When Nginx calls `SSL_write`, the argument contains data that is about to be encrypted. eCapture can observe plaintext at these points and can also collect TLS session secrets from OpenSSL's session state. [eCapture OpenSSL module](https://github.com/gojue/ecapture#openssl-module)

This article uses eCapture v1.5.0 for Linux x86-64. Download the prebuilt archive directly from GitHub, extract it, and install the executable at `/tmp/ecapture-v1.5.0`. No compilation is needed.

```bash
curl -fL -o /tmp/ecapture-v1.5.0-linux-amd64.tar.gz \
  https://github.com/gojue/ecapture/releases/download/v1.5.0/ecapture-v1.5.0-linux-amd64.tar.gz
tar --no-same-owner -xzf /tmp/ecapture-v1.5.0-linux-amd64.tar.gz -C /tmp
install -m 0755 /tmp/ecapture-v1.5.0-linux-amd64/ecapture /tmp/ecapture-v1.5.0
/tmp/ecapture-v1.5.0 --version
```

#### Save session.keys and decrypt a tcpdump capture

When you need to analyze handshakes, retransmissions, and timing together in Wireshark, first open a terminal and save the original packets with `tcpdump`.

```bash
tcpdump -i any port 443 -w /tmp/a.pcap
```

In another terminal, use eCapture's `keylog` mode to save session secrets to `/tmp/session.keys`. Set `--libssl` to the library actually loaded by Nginx. On this machine, it is `/usr/lib64/libssl.so.1.0.2k`; you can confirm the path in `/proc/<PID>/maps`. Workers using that same library are within the scope of the attached probes. If OpenSSL is statically linked, you can specify the Nginx executable, provided it retains the relevant symbols.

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
