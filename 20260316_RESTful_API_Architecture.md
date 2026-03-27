type: Atomic_Note
tags: [api-design, rest, http, distributed-systems, web-architecture]
links: ["[[20260316_Languages_and_Web]]", "[[20260316_Query_Params_vs_Request_Body]]", "[[Index_API_Design]]"]

# RESTful APIs (Representational State Transfer)

> Context: What defines a truly RESTful API, beyond just using HTTP and returning JSON?

From the perspective of **Roy Fielding**, who defined the REST architectural style in his famous 2000 PhD dissertation, REST is not a protocol. It is an *architectural style* for distributed hypermedia systems. 

If an API does not adhere to Fielding's constraints, it is just an "HTTP API," not a "REST API."

## The 6 Constraints of REST

To be truly RESTful, a system must adhere to these 6 rules:

1. **Client-Server Architecture:** The UI (client) and data storage (server) must be completely separated. The client knows nothing of the database; the server knows nothing of the UI.
2. **Statelessness:** The server stores *zero* client context between requests. Every single request from the client must contain all the information (e.g., authentication tokens) necessary for the server to understand and process it. 
3. **Cacheability:** Every response from the server must explicitly declare whether it is cacheable or not (usually via `Cache-Control` headers). If cacheable, the client can reuse the data without contacting the server.
4. **Layered System:** The client cannot tell if it is connected directly to the end server, or to an intermediary (like a load balancer, reverse proxy, or CDN). This allows the system to scale massively and add security layers transparently.
5. **Code on Demand (Optional):** The server can temporarily extend the client's functionality by sending executable code (like JavaScript applets).
6. **Uniform Interface (The Defining Feature):** This decouples the architecture. It requires four things:
   - *Identification of resources:* Every distinct entity (a User, an Order) is identified by a unique URI (`/users/123`).
   - *Manipulation through representations:* The client modifies the resource by sending a representation of it (JSON/XML).
   - *Self-descriptive messages:* Each message includes enough metadata to describe how to process it (e.g., `Content-Type: application/json`).
   - *HATEOAS (Hypermedia As The Engine Of Application State):* **This is the most ignored rule of REST.** A true REST API returns links in its responses telling the client what actions it can take next, just like a website contains hyperlinks. The client shouldn't have to hardcode URLs; it should navigate the API dynamically.

## Pragmatic REST: The Richardson Maturity Model

Because true HATEOAS is hard to implement, the industry created the "Richardson Maturity Model" to grade APIs on how RESTful they are:

*   **Level 0 (The Swamp of POX):** Using HTTP purely as a transport layer. Sending POST requests to a single endpoint (`/api`) with XML/JSON describing the action (`{ "action": "getUser", "id": 1 }`). This is essentially RPC/SOAP.
*   **Level 1 (Resources):** Breaking the API down into distinct URIs (nouns). You send requests to `/users/1` or `/orders/5`. (But maybe you still use POST for everything).
*   **Level 2 (HTTP Verbs):** Using the correct HTTP methods. 
    *   `GET` (Read - Idempotent, Safe)
    *   `POST` (Create - Non-Idempotent)
    *   `PUT` (Update entire resource - Idempotent)
    *   `PATCH` (Partial update - Non-Idempotent)
    *   `DELETE` (Remove - Idempotent)
    *   *You also use proper HTTP Status Codes (200 OK, 201 Created, 404 Not Found, 422 Unprocessable Entity).*
*   **Level 3 (Hypermedia Controls / HATEOAS):** The Holy Grail. The response includes `_links` allowing the client to discover state transitions dynamically.

### Example of Level 3 REST (HATEOAS)

Request: `GET /accounts/123`
Response:
```json
{
  "account": {
    "accountNumber": 123,
    "balance": { "currency": "USD", "value": 100.00 }
  },
  "links": [
    { "rel": "self", "href": "/accounts/123" },
    { "rel": "deposit", "href": "/accounts/123/deposit" },
    { "rel": "withdraw", "href": "/accounts/123/withdraw" }
  ]
}
```
If the balance drops to $0, the server simply omits the `withdraw` link in the response, and the client inherently knows the withdrawal action is no longer permitted, without needing to code complex business logic on the frontend.