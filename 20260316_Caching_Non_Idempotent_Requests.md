type: Atomic_Note
tags: [http, caching, rfc, graphql, api-design]
links: ["[[20260316_Caching_Strategies_Redis_Memcached_HTTP]]", "[[20260316_RESTful_API_Architecture]]", "[[Index_HTTP_Protocol]]"]

# Caching Non-Idempotent HTTP Requests (POST, PATCH)

> Context: Can non-idempotent requests like POST be cached if the server explicitly returns a `Cache-Control` header?

From the perspective of **Mark Nottingham** (co-author of the HTTP/1.1 Caching RFCs 7234 and 7231), the answer is a fascinating split between strict protocol theory and practical reality. 

**Technically, YES.** According to the HTTP specification, responses to `POST` requests *are* cacheable. However, practically, almost no browser or CDN will do it by default because of the "Cache Key" problem. 

Here is how the mechanics of caching non-idempotent requests actually work:

## 1. The Rule for POST
RFC 7231 explicitly states that `POST` responses are cacheable if the origin server provides explicit freshness information (e.g., `Cache-Control: max-age=3600` or an `Expires` header). 

If a server returns a cacheable POST response, the cache is theoretically allowed to serve that exact response for future `POST` requests. 

## 2. The Practical Reality (The Cache Key Problem)
Why do CDNs (Cloudflare, Fastly) and browsers bypass the cache for `POST` requests by default, even if the headers are perfectly set? 

Because of how caches look up data. Caches store responses in a massive dictionary. The key to find the data is called the **Cache Key**. 
By default, standard HTTP Cache Keys are just: `[HTTP Method] + [URI]`. 
(e.g., `GET /api/shoes`).

Unlike a `GET` request (where all parameters are in the URL), a `POST` request contains a **Body**. 
If User A sends:
`POST /calculate { "2 + 2" }`
And User B sends:
`POST /calculate { "999 * 999" }`

Both requests have the exact same Cache Key (`POST /calculate`). If the CDN blindly cached the first response based on the URL, it would incorrectly tell User B that `999 * 999 = 4`. 

To safely cache a `POST` request, the CDN must be explicitly configured to include the **Request Body Hash** inside the Cache Key. This is computationally expensive, so it is turned off by default everywhere.

## 3. The GraphQL Dilemma
This exact problem is the biggest architectural flaw of **GraphQL**. Because GraphQL sends massive queries, it uses `POST` requests for everything (even read-only queries). Consequently, out-of-the-box GraphQL completely breaks standard HTTP edge caching.

To fix this, the industry invented **Automatic Persisted Queries (APQ)**. The client hashes the GraphQL query and sends it as a `GET` request parameter (e.g., `GET /graphql?hash=xyz123`). This converts the non-idempotent POST back into a safe, easily cacheable GET request.

## 4. The Rule for PATCH, PUT, and DELETE
What about the other non-idempotent (or state-changing) methods? 
The RFC is absolute here: **Responses to PUT, DELETE, and PATCH are NEVER cacheable.** 

In fact, they do the exact opposite. If an HTTP Cache sees a successful `PUT`, `POST`, `PATCH`, or `DELETE` request to a specific URL (e.g., `/users/1`), the cache is mandated by the RFC to actively **invalidate (delete)** any previously stored `GET` responses for that exact URI, because it assumes the underlying resource has just been mutated.