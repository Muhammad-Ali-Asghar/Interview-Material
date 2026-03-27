type: Atomic_Note
tags: [http, caching, rfc, cache-invalidation, api-design]
links: ["[[20260316_Caching_Non_Idempotent_Requests]]", "[[20260316_RESTful_API_Architecture]]", "[[Index_HTTP_Protocol]]"]

# HTTP Cache Invalidation for Collections

> Context: If I send a `POST /users` request to create a new user, how does an HTTP Cache (CDN/Varnish) know to invalidate the cache for the collection `GET /users`?

From the perspective of **Roy Fielding** and the HTTP caching specification (RFC 7234, Section 4.4), your intuition is exactly correct for the *exact matched URI*, but there is a nuance when dealing with collections versus individual resources.

## 1. The Primary URI Invalidation Rule

The HTTP caching specification dictates a very strict rule for non-safe methods (`POST`, `PUT`, `DELETE`, `PATCH`):

> "A cache MUST invalidate the effective Request URI as well as the URI(s) in the Location and Content-Location response header fields."

If you send a `POST /users` request (to create a new user), the cache sees a non-safe method hitting the URI `/users`. It immediately assumes that whatever data it was holding for `GET /users` is now stale, and it **automatically evicts (invalidates) the cache for the exact URI `/users`**.

This works perfectly for collections. The list of users was modified, so the cache for the list of users is cleared.

## 2. The Nuance: Location Headers

What about the newly created user itself? 
If the server responds to the `POST /users` with a `201 Created` status, the server *should* include a `Location` header in the response, pointing to the new resource (e.g., `Location: /users/123`).

Because the RFC mandates invalidating the URI in the `Location` header as well, the cache will proactively ensure that any garbage data or 404s previously cached for `GET /users/123` are also cleared out, making room for the new data.

## 3. The Limitation: Cross-URI Invalidation

Where HTTP edge caching falls apart is **Cross-URI Invalidation**.

Suppose you send a `PATCH /users/123` to update a specific user's name. 
- The cache sees a non-safe method hitting `/users/123`.
- The cache successfully invalidates `GET /users/123`.

**However, the cache DOES NOT invalidate `GET /users` (the collection list).** 
To the dumb HTTP proxy, `/users/123` and `/users` are completely unrelated strings of text. The cache has no concept of relational databases or nested resources. 

Consequently, the user's new name will appear if you fetch their specific profile (`/users/123`), but the old, stale name will still appear in the main list (`/users`) until the collection's `max-age` naturally expires.

### How to Fix Cross-URI Stale Data

To fix this, backend architectures use two advanced strategies:

1. **Surrogate Keys / Cache Tags (The Modern CDN Fix):**
   Services like Fastly and Cloudflare allow you to tag responses. 
   When your backend serves `GET /users`, it adds a header: `Cache-Tag: users-collection`.
   When your backend serves `GET /users/123`, it adds a header: `Cache-Tag: user-123, users-collection`.
   When you `PATCH /users/123`, your backend fires an API call to the CDN: *"Purge everything tagged `users-collection`."* The CDN instantly clears both URLs.

2. **Varying by ETag (The Client Fix):**
   If the list is small, the backend can calculate a hash of the *entire* users table and serve it as the `ETag`. When a single user is patched, the hash changes, and the client's next conditional `GET` will fetch the fresh list.