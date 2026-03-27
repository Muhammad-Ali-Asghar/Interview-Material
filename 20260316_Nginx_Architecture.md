type: Atomic_Note
tags: [nginx, web-server, reverse-proxy, event-driven, architecture, load-balancing]
links: ["[[20260316_Distributed_Systems_and_Architecture]]", "[[20260316_Languages_and_Web]]", "[[Index_Infrastructure]]"]

# Nginx Architecture (Event-Driven Concurrency)

> Context: What is Nginx, how does it work under the hood, and why did it replace Apache as the dominant web server on the internet?

From the perspective of **Igor Sysoev** (the original creator of Nginx), traditional web servers were fundamentally broken when trying to handle the "C10K Problem" (handling 10,000 concurrent network connections). To solve this, he had to completely abandon the traditional "process-per-connection" architecture and build a highly optimized, event-driven state machine.

Today, Nginx acts as the universal "Swiss Army Knife" of web infrastructure: it is simultaneously a Web Server (serving static files), a Reverse Proxy (routing requests to backend services), a Load Balancer, and an HTTP Cache.

Here is the deep dive into its internal architecture.

## 1. The Core Architecture: The Event Loop

Before Nginx, the dominant server was **Apache**. Apache used a multi-threaded (or multi-process) architecture. When a user connected, Apache spawned a brand new OS thread to handle that user. If 10,000 users connected simultaneously, Apache spawned 10,000 threads. The OS physically ran out of RAM (each thread takes ~1MB to 2MB) and CPU cycles (context switching between 10,000 threads is disastrously slow), causing the server to crash.

**Nginx uses an Asynchronous, Event-Driven, Non-Blocking Architecture:**
Instead of spawning a thread per connection, Nginx spawns a very small number of **Worker Processes** (usually exactly matching the number of physical CPU cores, e.g., 4 cores = 4 workers).

Each Worker Process runs a single, lightning-fast **Event Loop** (using advanced OS system calls like `epoll` on Linux or `kqueue` on FreeBSD).
1. The Event Loop listens to thousands of connections simultaneously.
2. If Connection A asks for a database query (which takes 50ms), the Worker *does not wait*. It instantly parks Connection A and moves to process Connection B.
3. When the database finishes, the OS fires an "event" interrupting the Worker. The Worker picks Connection A back up and sends the response.

Because it never blocks, a single Nginx Worker Process can handle tens of thousands of concurrent connections using almost zero RAM.

## 2. Nginx as a Reverse Proxy (Layer 7 Routing)

Modern web apps rarely use Nginx to actually execute backend code (like PHP or Node.js). Instead, Nginx sits at the edge of the network as a **Reverse Proxy**.

1. A client connects to Nginx over the public internet (port 443/HTTPS).
2. Nginx handles the heavy cryptographic math of decrypting the SSL/TLS certificate (TLS Termination).
3. Nginx inspects the HTTP request. Based on the URL (e.g., `/api/v1/*`), it establishes a fast, unencrypted HTTP connection over the local network to your internal Node.js or Java application server.
4. Your application processes the logic and returns it to Nginx. Nginx re-encrypts it and sends it to the user.

*Why do this?* It shields your fragile Node.js/Java application from public internet attacks (like Slowloris DDOS), handles SSL certificates centrally, and buffers slow clients so your application threads aren't tied up waiting for a mobile user on a 3G network to download a 5MB payload.

## 3. Nginx as a Load Balancer

Because Nginx sits in front of your applications, it is the perfect place to distribute traffic. Nginx defines "Upstream Pools".

```nginx
upstream my_backend {
    server backend1.example.com weight=3;
    server backend2.example.com;
    server backend3.example.com backup;
}
```

Nginx can load-balance using several algorithms:
- **Round Robin (Default):** Distributes requests evenly across all servers.
- **Least Connections:** Sends the request to the server with the fewest active connections (great for long-running websocket connections).
- **IP Hash:** Hashes the client's IP address and guarantees they always connect to the exact same backend server (useful for legacy stateful applications).

## 4. Serving Static Files (Zero-Copy / Sendfile)

When serving static assets (HTML, CSS, Images), Nginx is virtually unbeatable. It uses an OS-level feature called `sendfile()`.

Traditionally, to send an image over the network, a server had to:
1. Read the image from the Hard Drive into OS Kernel space.
2. Copy the image from Kernel space into the Web Server's User space (Nginx memory).
3. Copy the image back into Kernel space to be sent out the Network Socket.

By turning on `sendfile on;` in Nginx, Nginx bypasses User space entirely. It tells the Linux kernel: *"Take this file on the hard drive and stream it directly out of the network card."* This is known as **Zero-Copy architecture**, and it allows Nginx to saturate a 10-Gigabit network card while barely using 1% of the CPU.