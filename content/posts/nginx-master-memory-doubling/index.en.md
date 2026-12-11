+++
title = "Fixing Doubled Memory Usage in the nginx Master Process"
description = "Investigating doubled nginx memory usage after reload, reproducing it with many server blocks, and returning unused allocator memory with malloc_trim or jemalloc purge."
date = "2023-07-31"
lastmod = "2026-12-11"
slug = "nginx-master-memory-doubling"
translationKey = "nginx-master-memory-doubling"
tags = ["Nginx", "glibc", "jemalloc", "Troubleshooting"]
draft = false
+++

## 1. The problem

One day, we noticed a problem in production:

The nginx processes on one machine used twice as much memory as those on other machines. Reloading nginx did not bring memory usage back down.

The affected machine:

![nginx master and worker processes on the machine with doubled memory usage](/posts/nginx-master-memory-doubling/images/1.jpg)

A healthy machine:

![nginx master and worker processes on a healthy machine](/posts/nginx-master-memory-doubling/images/2.jpg)

## 2. Analysis

1. On startup or reload, worker processes are forked from the master process. I therefore expected the new workers' initial memory footprint to be similar to the master's.

2. During a reload, the master first parses the new configuration into a fresh structure, then frees the structure for the old configuration. Both structures temporarily coexist, approximately doubling configuration memory before only the new one remains. I initially suspected that the old structure had not been freed and that a memory leak was responsible for the doubled usage.

3. I repeatedly reloaded nginx on the affected machine. Memory usage remained at twice the normal level instead of continuing to grow. This argued against the hypothesis in step 2: if every reload leaked configuration memory, repeated reloads would keep increasing memory usage rather than leave it at a stable doubled level.

4. This nginx build used glibc's `malloc` and `free`. Calling `free` returns an allocation to glibc, but glibc does not necessarily return that memory to the operating system. I therefore suspected that adding `malloc_trim(0)` could help return unused memory to the operating system.

## 3. Reproduction

### 3.1 Preparation

Set up a simple local nginx instance with many `server {}` blocks. A larger number of servers makes the problem easier to reproduce.

The `nginx.conf` configuration is:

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

The `server` directory contains configuration files with many `server {}` blocks, for example:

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
#### Many server{} blocks with different server_name values
```

### 3.2 Test

Start nginx and inspect its initial memory usage:

![Initial nginx memory usage after startup](/posts/nginx-master-memory-doubling/images/3.jpg)

Reload nginx and inspect memory usage again. It has doubled:

![Comparison of nginx memory usage before and after reload](/posts/nginx-master-memory-doubling/images/4.jpg)

## 4. The fix

In `src/os/unix/ngx_process_cycle.c`, add `malloc_trim(0)` after parsing the new configuration and freeing the old configuration structure, then rebuild nginx. After starting nginx again and reloading it, memory usage no longer doubled.

![Adding malloc_trim(0) to the nginx master's reload path](/posts/nginx-master-memory-doubling/images/5.jpg)

Some nginx builds replace glibc's allocator with jemalloc and may encounter a similar problem. For that allocator, the corresponding approach uses `mallctl` instead of `malloc_trim` and adds three jemalloc headers. The code difference shown in the original article is:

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

This article was originally published in the [CTYun Developer Community](https://www.ctyun.cn/developer/article/444952717525061) on 2023-07-31. Its title and formatting were adjusted when migrating it to this personal blog.
