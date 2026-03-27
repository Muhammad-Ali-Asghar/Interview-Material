type: Atomic_Note
tags: [security, authentication, jwt, oauth, sessions]
links: ["[[20260316_Languages_and_Web]]", "[[20260316_RESTful_API_Architecture]]", "[[Index_Security_And_Identity]]"]

# Authentication Mechanisms (Basic, Cookie, Token, JWT, OAuth)

> Context: A deep dive into the mechanics and trade-offs of modern web authentication architectures.

From the perspective of **Aaron Parecki** (author of *OAuth 2.0 Simplified*) and modern Identity & Access Management (IAM) architects, authentication isn't just about verifying a user's password. It's about how the system reliably "remembers" that verification across millions of subsequent HTTP requests. 

Because HTTP is inherently stateless, we must attach proof of identity to every single request. Here are the five ways we do that.

## 1. Basic Authentication (The Primitive Baseline)
The oldest and simplest mechanism built directly into the HTTP protocol.
- **How it works:** The client takes the username and password, joins them with a colon (`admin:password123`), encodes that string into Base64 (`YWRtaW46cGFzc3dvcmQxMjM=`), and sends it in the header: 
  `Authorization: Basic YWRtaW46cGFzc3dvcmQxMjM=`
- **The Backend:** The server decodes it, queries the database, hashes the password, and checks if it matches. It does this CPU-intensive operation *on every single request*.
- **Trade-offs:** It requires zero setup or session management. However, it is insanely insecure unless sent over HTTPS (Base64 is an encoding, not encryption). You cannot easily "log a user out" without changing their password.

## 2. Cookie-Based Authentication (Stateful / Session)
The traditional model that powered the web for two decades. 
- **How it works:** 
  1. User submits login form. Server verifies credentials.
  2. Server generates a random string (Session ID) and saves it in the database/Redis (`Session ID: xyz123 -> User 5`).
  3. Server replies with an HTTP header: `Set-Cookie: session_id=xyz123; HttpOnly; Secure`.
  4. The browser automatically stores this cookie and attaches it to every future request to that domain.
- **Trade-offs:** Extremely secure against XSS (Cross-Site Scripting) if marked `HttpOnly` (JavaScript cannot read it). The server has total control: to log someone out, just delete the session from Redis. 
- **The Flaw:** It is vulnerable to CSRF (Cross-Site Request Forgery) attacks. Furthermore, it is "Stateful". If you have 5 backend servers, they all must share the same Redis database to look up the Session ID, which becomes a massive scaling bottleneck.

## 3. Token Authentication (Opaque Tokens)
Designed for APIs and mobile apps where automatic browser Cookies don't work well.
- **How it works:** User logs in. Server generates a random, cryptographically secure string (e.g., `sk_live_12345`) and saves it to the database. The server sends it to the client in the JSON response. The client (mobile app or React) stores it and manually attaches it to future requests: `Authorization: Bearer sk_live_12345`.
- **Trade-offs:** Immune to CSRF (because the browser isn't attaching it automatically). However, just like Cookies, the server must still do a database/Redis lookup on *every single request* to see who owns `sk_live_12345`. 

## 4. JWT (JSON Web Tokens - Stateless Auth)
JWTs were invented to solve the database-lookup bottleneck of Opaque Tokens and Cookies.
- **How it works:** When the user logs in, the server generates a JSON object containing the user's ID and an expiration time: `{"user_id": 5, "exp": 170000000}`. 
  The server then **cryptographically signs** this JSON using a secret key (HMAC) or private key (RSA) and sends it to the client.
  When the client sends the JWT back (`Authorization: Bearer eyJhb...`), the backend server simply runs the cryptographic math to verify the signature. **No database lookup is required.**
- **The Trade-offs:** It scales infinitely because the backend is completely stateless. 
- **The Fatal Flaw:** **You cannot revoke a JWT.** Because the server doesn't check a database, if a hacker steals a JWT, they have full access until the `exp` timestamp expires. To fix this, developers build "Blacklists" in Redis to check if a JWT was revoked—which completely defeats the entire purpose of using a stateless JWT in the first place.

## 5. OAuth 2.0 (Delegated Authorization)
OAuth is fundamentally different from the four methods above. It is *not* an authentication protocol (though OpenID Connect is built on top of it). It is an **Authorization Delegation Framework**.
- **The Problem:** You want to print photos using a 3rd party app (Snapfish), but your photos are on Google Drive. In 2005, you had to give Snapfish your Google password. This is a disaster.
- **How it works (Authorization Code Flow):** 
  1. Snapfish redirects you to Google. 
  2. Google asks: *"Do you want to let Snapfish read your photos?"*
  3. You say "Yes". Google redirects you back to Snapfish with a temporary "Authorization Code".
  4. Snapfish's backend server trades that Code with Google's backend server for an **Access Token**.
  5. Snapfish uses that Access Token (which is usually a JWT or an Opaque Token) to fetch your photos. Snapfish never saw your Google password.
- **Trade-offs:** It is highly secure, enables Single Sign-On (SSO), and allows granular permissions (Scopes). It is also incredibly complex to implement correctly (requiring understanding of PKCE, Refresh Tokens, and implicit flow deprecations).