type: Atomic_Note
tags: [web-development, api-design, http, rest]
links: ["[[20260316_Languages_and_Web]]", "[[Index_API_Design]]"]

# Query Parameters vs Request Body

> Context: Why use query parameters in GET requests instead of sending a POST request with a body?

From Roy Fielding's perspective on REST and the semantic constraints of the HTTP protocol, query parameters and the request body serve fundamentally different architectural purposes. 

Using a POST body to send parameters when retrieving data violates the core semantics of the web. Here is why query parameters are the correct architectural choice for reading data:

## 1. Idempotency and Safety
- **GET (Query Params):** Declares that the operation is **safe** (it does not modify the server state) and **idempotent** (doing it 1 time or 100 times has the exact same effect).
- **POST (Body):** Implies that you are creating a new resource or executing an operation that changes the state. If you refresh a POST request, the browser warns you ("Confirm Form Resubmission") because it fears duplicating a state-changing action (like a credit card charge).

## 2. Caching
- **Query Params:** CDNs, proxies (like Varnish), and browsers can natively cache GET requests because the URL entirely defines the resource requested (`/users?status=active`).
- **Body:** POST requests are not cached by default. The caching infrastructure cannot inspect the body to determine if the result can be reused. If you use POST to fetch data, you completely break HTTP caching.

## 3. Shareability and Bookmarking
- **Query Params:** You can copy-paste `https://api.example.com/shoes?color=red&size=10` and send it to a colleague, or bookmark it. The parameters are part of the Universal Resource Locator (URL).
- **Body:** You cannot bookmark or share a POST body.

## 4. Visibility and Logging
- **Query Params:** Standard server access logs (like Nginx or Apache) record the full URL. If a user complains about an error on `/search?q=shoes`, you can instantly see it in the logs.
- **Body:** POST bodies are rarely logged by default because they can be massive, contain sensitive PII, or require parsing. Debugging read operations becomes significantly harder.

## When to actually use a POST body for a "read" query:
There is one exception: If your query parameters are so massive that they exceed the URL length limit (usually ~2000 characters), or if the search parameters contain highly sensitive data (like a plaintext social security number) that absolutely cannot appear in access logs, you might use a POST request (often mapped to an endpoint like `/search`) to pass the complex query in the body. (GraphQL also uses POST for all queries for this reason).