type: Atomic_Note
tags: [security, browsers, cors, http, architecture]
links: ["[[20260316_Browser_Engines_and_Rendering]]", "[[20260316_XSS_vs_CSRF_Token_Storage]]", "[[Index_Web_Security]]"]

# CORS (Cross-Origin Resource Sharing)

> Context: What is CORS, why does it exist, and why does it cause so many errors during frontend development?

From the perspective of browser security architects (and the W3C spec), CORS is entirely misunderstood by most developers. Developers view CORS as a frustrating error that blocks their React app from talking to their API. 

In reality, **CORS is not a block; CORS is the relaxation of an absolute block.**

To understand CORS, you must first understand the iron-clad rule it relaxes: the **Same-Origin Policy (SOP)**.

## 1. The Same-Origin Policy (The Absolute Block)

In the early days of the web, browser creators realized a terrifying security flaw: If you log into `bank.com`, your browser stores a session cookie. If you open a new tab and visit `evil.com`, JavaScript on `evil.com` could run `fetch('https://bank.com/account')`. 
Because your browser automatically attaches cookies to requests, `bank.com` would return your private financial data to the malicious script on `evil.com`.

To fix this, browsers invented the **Same-Origin Policy (SOP)**. 
SOP states: *JavaScript running on Domain A is absolutely forbidden from reading data fetched from Domain B.* 

Under SOP, if your React app on `http://localhost:3000` tries to fetch data from your API on `http://localhost:8080`, the browser executes the request, the server returns the data, but the browser engine steps in and **blocks your JavaScript from seeing the response**.

## 2. Enter CORS (The Relaxation)

As the web evolved into Single Page Applications (SPAs) and microservices, having the frontend on a different domain than the backend became standard architecture. Developers *needed* a way to tell the browser: *"Hey, it's okay, `api.com` actually wants to share its data with `frontend.com`."*

This mechanism is **CORS** (Cross-Origin Resource Sharing). It is a standardized set of HTTP headers that a server sends to explicitly bypass the Same-Origin Policy.

### How CORS Works (The Preflight Request)

When your React app (`frontend.com`) tries to make a complex request (like a `POST`, `PUT`, or sending custom headers like `Authorization: Bearer xyz`) to `api.com`, the browser executes a safety check before sending the real data.

1. **The Preflight (OPTIONS):** The browser automatically sends a silent, empty HTTP `OPTIONS` request to `api.com`. 
   It asks: *"I am frontend.com. Are you willing to accept a POST request with an Authorization header from me?"*
2. **The Server's Reply:** The backend server (`api.com`) must respond to that `OPTIONS` request with specific CORS headers:
   - `Access-Control-Allow-Origin: https://frontend.com`
   - `Access-Control-Allow-Methods: POST, GET, OPTIONS`
   - `Access-Control-Allow-Headers: Authorization, Content-Type`
3. **The Real Request:** The browser reads those headers. If `frontend.com` is in the allowed list, the browser says, *"Safety check passed!"* and proceeds to send the actual `POST` request.

## 3. Why Developers Hate It (The "CORS Error")

When you see a "CORS Error" in your Chrome Developer Console, it almost always means one of two things:

1. **Your backend is missing the CORS middleware.** If you build a Node.js or Spring Boot API and forget to explicitly enable CORS, the server will not return the `Access-Control-Allow-Origin` header during the Preflight. The browser panics and blocks your JavaScript from seeing the response to protect you.
2. **You are using `*` with Credentials.** The easiest way to "fix" CORS is to configure your backend to send `Access-Control-Allow-Origin: *` (allow anyone). However, for security reasons, the browser spec states that if you are trying to send cookies or authentication credentials, the server is absolutely forbidden from using a wildcard `*`. The server must explicitly spell out the exact origin (e.g., `https://frontend.com`).

### Crucial Security Note
CORS is enforced **entirely by the web browser** (Chrome, Firefox, Safari). 
If you write a Python script, or use Postman, or curl from the terminal to hit an API, you will never, ever get a CORS error. Why? Because Postman and curl do not enforce the Same-Origin Policy. They are not browsers running untrusted third-party JavaScript.