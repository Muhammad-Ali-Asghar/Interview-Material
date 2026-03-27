type: Atomic_Note
tags: [http, websockets, tcp, networking, real-time]
links: ["[[20260316_Languages_and_Web]]", "[[20260316_RESTful_API_Architecture]]", "[[Index_HTTP_Protocol]]"]

# WebSockets Architecture and Mechanics

> Context: What are WebSockets, how do they mechanically differ from HTTP, and why were they invented?

From the perspective of network engineers and the IETF (Internet Engineering Task Force), WebSockets were invented to solve the fundamental limitation of the HTTP protocol: **HTTP is strictly unidirectional and half-duplex.**

In HTTP, the client (browser) must initiate every interaction. The server cannot send data to the client unless the client explicitly asks for it first. For real-time applications (chat apps, stock tickers, multiplayer games), this was a fatal flaw.

## 1. The Pre-WebSocket Dark Ages (Polling)
Before WebSockets existed, developers used "Long Polling" to simulate real-time behavior.
- The client sends an HTTP `GET` request: *"Do I have any new messages?"*
- The server doesn't reply immediately. It holds the TCP connection open indefinitely.
- The moment a new message arrives, the server returns the HTTP response and closes the connection.
- The client instantly fires off another `GET` request and waits again.

*The Problem:* HTTP carries massive overhead. Every single request sends hundreds of bytes of Headers (Cookies, User-Agents). Opening and closing TCP connections constantly burns massive amounts of CPU on the server.

## 2. The WebSocket Protocol (Full-Duplex)
WebSockets (`ws://` or `wss://`) solve this by providing a **persistent, full-duplex, bidirectional** communication channel over a single, raw TCP connection. 
- "Full-duplex" means the client and the server can send data to each other at the exact same time independently.
- "Bidirectional" means the server can proactively push data to the client without waiting for a request.

### The Mechanics: The "Protocol Upgrade" Handshake
Because corporate firewalls and load balancers (like Nginx) are only configured to understand HTTP on port 80/443, WebSockets do not invent a new port. They disguise themselves as HTTP traffic to bypass firewalls, and then "upgrade" the connection.

1. **The Request:** The browser sends a perfectly standard HTTP `GET` request to the server, but it includes two special headers:
   ```http
   GET /chat HTTP/1.1
   Host: server.example.com
   Upgrade: websocket
   Connection: Upgrade
   Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
   ```

2. **The Response:** If the server supports WebSockets, it responds with an HTTP `101 Switching Protocols` status code.
   ```http
   HTTP/1.1 101 Switching Protocols
   Upgrade: websocket
   Connection: Upgrade
   Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
   ```

3. **The TCP Takeover:** At this exact millisecond, the HTTP protocol is completely abandoned. The underlying TCP socket is kept open, and both the client and server switch to speaking the binary WebSocket protocol over that exact same wire. 
   There are no more HTTP headers, no more Cookies, and no more URIs. Data is sent back and forth in tiny, ultra-lightweight binary "frames" (often just 2 bytes of overhead per message).

## 3. The Trade-offs of WebSockets

WebSockets are the ultimate tool for real-time data, but they break traditional web architecture in several painful ways:

1. **Statefulness:** HTTP is stateless. A load balancer can route HTTP request #1 to Server A, and request #2 to Server B. WebSockets are highly stateful. If a user connects to Server A, that TCP connection stays locked to Server A for 3 hours. If Server A crashes, the user is disconnected and loses all state.
2. **Horizontal Scaling:** Because connections are locked to specific servers, building a scalable chat app requires a Pub/Sub backplane (like Redis). If User 1 is connected to Server A, and User 2 is connected to Server B, Server A must publish the chat message to Redis, so Server B can read it and push it down User 2's WebSocket.
3. **No Native Multiplexing:** Unlike HTTP/2, standard WebSockets do not have built-in multiplexing. If you want to send "Chat Data" and "Stock Price Data" over the same WebSocket, you have to invent your own custom JSON format to distinguish the message types.