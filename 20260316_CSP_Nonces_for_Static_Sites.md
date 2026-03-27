type: Atomic_Note
tags: [security, csp, edge-computing, react, static-sites]
links: ["[[20260316_Content_Security_Policy_CSP]]", "[[Index_Web_Security]]"]

# Implementing CSP Nonces on Static Sites

> Context: Given that Nonces must be cryptographically generated dynamically on every single page load, how do you implement a strict CSP on a purely static React site hosted on an S3 bucket with no backend server?

From the perspective of modern frontend security architects, you have highlighted the fundamental flaw of deploying static Single Page Applications (SPAs) directly to a dumb object store like AWS S3 or a barebones CDN. 

If there is no backend server executing code on every page load, you cannot generate a cryptographically secure, random nonce to inject into the `Content-Security-Policy` HTTP header and the `index.html` file. 

If you use a static nonce (e.g., `nonce-12345`), the hacker will simply read it from the source code, inject their malicious script using that exact nonce, and instantly bypass your entire CSP.

Here are the three ways the industry solves this problem for static sites:

## 1. Edge Computing (Cloudflare Workers / AWS Lambda@Edge)
This is the modern, enterprise-grade solution. You keep your static files in an S3 bucket, but you deploy a tiny, ultra-fast serverless function to the Edge of the CDN (running in every data center globally).

When a user requests `index.html`:
1. The Edge Worker intercepts the request.
2. The Worker dynamically generates a secure random string (the nonce).
3. The Worker fetches the raw `index.html` from S3.
4. The Worker uses regex/string-replacement to inject the nonce into both the HTTP Response Headers and the `<script>` tags inside the HTML.
5. The Worker streams the modified file to the user.

This gives you the speed of a static CDN, with the dynamic security capabilities of a backend server.

## 2. Hash-Based CSP (The Static Alternative)
If you cannot run Edge functions, you must abandon Nonces entirely and rely on **Hashes**.

During your CI/CD build process (e.g., Webpack, Vite, Next.js build):
1. A plugin scans your `index.html` for any inline `<script>` tags.
2. It calculates the SHA-256 hash of the exact string contents of those scripts.
3. It outputs a static `_headers` or `.htaccess` file containing a hardcoded CSP with those hashes:
   `Content-Security-Policy: script-src 'sha256-B2yPHKa...'`

**The Drawback:** This is brittle. If your inline script changes by a single space or newline character, the hash changes, and the browser will block the script from executing until the build process updates the CSP header.

## 3. Strict Dynamic (The Google Hack)
Google security engineers invented a CSP directive called `'strict-dynamic'` specifically to make deploying CSPs easier on complex modern apps (like React/Webpack apps) that dynamically load dozens of "chunks" or modules at runtime.

Instead of hashing every single script, or trying to nonce every single dynamic chunk injected by Webpack:
1. You use Edge computing to nonce the *very first* "root" script tag in your `index.html`.
2. You add `'strict-dynamic'` to the CSP header.
3. This tells the browser: *"If a script was loaded using a valid nonce, then any subsequent scripts that the trusted script creates programmatically (via `document.createElement('script')`) are also inherently trusted."*

This allows Webpack to dynamically load your React chunks safely without needing to update the CSP whitelist for every single file.