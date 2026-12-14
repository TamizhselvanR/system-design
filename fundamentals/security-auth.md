# 🔐 Security, Authentication & Web Protection Cheat Sheet

## TL;DR

- **Keycloak/OIDC** flow: redirect → login → authorization code → exchange for access + ID + refresh tokens.
- Backends validate JWTs locally via cached **JWKS** public keys, checking `exp`, `iss` and roles. Use short access tokens (5-15 min) and longer refresh tokens.
- Stateless JWTs can't be revoked early without a blacklist or introspection.
- Store tokens in **`HttpOnly` cookies** (XSS-safe, CSRF-exposed) rather than `localStorage`.
- **CORS** is a browser rule, not a firewall; **CSRF** abuses automatic cookie sending (defend with `SameSite`, CSRF tokens).

**Contents**

- [Keycloak JWT Authentication](#keycloak-jwt-authentication)
- [Token Storage & HttpOnly Cookies](#token-storage--httponly-cookies)
- [🌐 What is CORS (Cross-Origin Resource Sharing)?](#-what-is-cors-cross-origin-resource-sharing)
- [🛡️ What is CSRF (Cross-Site Request Forgery)?](#-what-is-csrf-cross-site-request-forgery)

## Keycloak JWT Authentication

**Core Concept:** An Identity and Access Management (IAM) solution implementing **OAuth 2.0** and **OpenID Connect (OIDC)**. It delegates authentication so your application never handles user credentials.

### Token Anatomy: `xxxxx.yyyyy.zzzzz`

- **Header (`xxxxx`):** Token type (`JWT`) and signing algorithm (e.g., HMAC SHA256 or RSA).
- **Payload (`yyyyy`):** Claims about the user (`sub`, `roles`, `exp`, `iss`). Base64-encoded, **not encrypted**.
- **Signature (`zzzzz`):** Cryptographic hash of `Header + Payload + Secret Key` ensuring tamper resistance.

### 1. Authorization Code Flow (End-to-End)

- **Redirect:** User clicks "Login" and is sent to Keycloak's hosted UI.
- **Authenticate:** User enters credentials directly into Keycloak.
- **Callback:** Keycloak redirects back to the frontend with a single-use **Authorization Code**.
- **Exchange:** Frontend makes a secure backend call to Keycloak to swap the code for tokens.
- **Access Token (JWT):** Used by the frontend to authorize backend API requests.
- **ID Token (JWT):** Contains user profile info (name, email) for the UI.
- **Refresh Token:** Used to silently fetch a new Access Token when the current one expires.

### 2. Backend Token Handling

- **Transmission:** The frontend sends the Access Token in the `Authorization: Bearer <token>` header.
- **Stateless Validation:** The backend validates the token locally without making a network request to Keycloak for every API call.
- **Signature Verification:** The backend fetches Keycloak's public keys via the **JWKS** (JSON Web Key Set) endpoint to mathematically verify the token's cryptographic signature.
- **Claims Checking:** The backend inspects the token payload to verify expiry (`exp`), the issuer (`iss`), and valid roles.

### 3. Senior-Level Architecture Points

- **JWKS Caching:** Backend caches Keycloak's public keys in-memory. Keys are only re-fetched if a token presents an unknown Key ID (`kid`), signaling a key rotation.
- **Token Lifespans:** Access Tokens are kept deliberately short (5-15 mins) to limit security exposure, while Refresh Tokens are kept long (24 hours) for seamless user experience.
- **Decentralized RBAC:** Keycloak injects user roles directly into the Access Token payload. The backend simply reads this payload to authorize actions, keeping logic decentralized.
- **Revocation Trade-offs:** Stateless JWTs cannot be instantly revoked before expiration. Strict revocation requires implementing a **Redis blacklist** or using Keycloak's **Introspection endpoint** (which trades performance for absolute security).
- **Gateway Offloading:** In microservices, validate the JWT once at the API Gateway and forward a trusted `X-User-ID` header instead of re-validating in every service. See [JWT Offloading at the API Gateway](networking.md#jwt-offloading-at-the-api-gateway).

## Token Storage & HttpOnly Cookies

### 1. What `HttpOnly` Actually Does

When a server sets a cookie with the `HttpOnly` flag:

- It tells the browser: *"This cookie belongs strictly to HTTP transport. Do not expose it to the JavaScript engine."*
- If you open your browser console and type `document.cookie`, an `HttpOnly` cookie will **not** show up.
- **The Benefit:** If an attacker successfully injects malicious JavaScript into your app via a **Cross-Site Scripting (XSS)** vulnerability, they cannot steal your session token using `document.cookie` and send it to an external server.

### 2. Are Access Tokens *Always* in `HttpOnly` Cookies?

Not always, though it is the modern **security best practice** for web applications.

Depending on the architecture, developers store access tokens in a few different places:

| **Storage Location** | **JavaScript Accessible?** | **Vulnerable to XSS?** | **Vulnerable to CSRF?** | **Best Used For** |
| --- | --- | --- | --- | --- |
| **`HttpOnly` Cookie** | **No** | **Safe** | **Yes** (unless `SameSite` is set) | Modern web apps (especially Refresh Tokens) |
| **`localStorage` / `sessionStorage`** | **Yes** | **Vulnerable** | **Safe** | Legacy SPAs (discouraged due to XSS risks) |
| **In-Memory (JS Variable)** | **Yes** (during runtime) | **Relatively Safe** (cleared on refresh) | **Safe** | Highly secure SPAs (combined with cookie-backed refresh) |

## 🌐 What is CORS (Cross-Origin Resource Sharing)?

**CORS** is an HTTP-header-based security mechanism enforced by **web browsers** that allows a server to indicate any origins other than its own from which a browser should permit loading resources.

### 1. The Core Misconception: CORS is a Browser Rule, Not a Firewall

The biggest trap engineers fall into is thinking CORS protects your backend server from malicious API requests. **It does not.**

- A malicious script, a tool like Postman, or a Python backend can send a request to your API and fetch data **completely ignoring CORS**, because tools and backend scripts aren't web browsers.
- **What CORS actually protects:** It protects the *user's browser session* from malicious websites (e.g., if you visit `evil.com`, CORS stops `evil.com`'s JavaScript from secretly reading data from `your-bank.com` using your active browser cookies).

### 2. The Same-Origin Policy (SOP)

By default, browsers enforce the **Same-Origin Policy**. A website can only fetch resources from its exact "origin" (Protocol + Domain + Port).

- `[https://app.com](https://app.com)` **can** talk to `[https://app.com/api](https://app.com/api)` ✅
- `[https://evil.com](https://evil.com)` **cannot** talk to `[https://api.myapp.com](https://api.myapp.com)` ❌ (Blocked by browser unless CORS allows it)

### 3. How CORS Works (The Two Types of Requests)

When a frontend app makes a cross-origin request, the browser handles it in one of two ways:

#### A. Simple Requests

Used for basic GET or POST requests with standard headers.

1. The browser sends the request to the server.
2. The server responds with data, plus a header: `Access-Control-Allow-Origin: [https://app.com](https://app.com)`.
3. The browser checks the header. If it matches, it hands the data to the JavaScript. If not, the browser blocks JavaScript from reading the response.

#### B. Preflight Requests (The `OPTIONS` Method)

Used for complex requests (e.g., sending `Content-Type: application/json`, custom auth headers, or `PUT`/`DELETE` methods).

1. **The Check:** Before sending your actual data, the browser automatically fires an HTTP **`OPTIONS`** request to the server asking: *"Hey, I'm from **`app.com`**, can I send a POST request with JSON headers?"*
2. **The Approval:** The server replies with CORS permission headers.
3. **The Execution:** If approved, the browser fires the actual request.

### 4. Key CORS Response Headers

Your backend (or reverse proxy like Nginx/Cloudflare) must return specific headers to satisfy the browser:

- **`Access-Control-Allow-Origin`**: Specifies who can access the resource. Can be a specific domain (`[https://app.com](https://app.com)`) or a wildcard ( for public APIs).
- **`Access-Control-Allow-Methods`**: What HTTP methods are allowed (e.g., `GET, POST, PUT, DELETE`).
- **`Access-Control-Allow-Headers`**: What custom headers the client is allowed to send (e.g., `Authorization`, `X-CSRF-Token`).
- **`Access-Control-Allow-Credentials`**: A boolean (`true`) required if your frontend needs to send cookies or HTTP authentication across origins.

### 5. The Critical Link: CORS & `HttpOnly` Cookies

Connecting this back to our previous discussion on `HttpOnly` cookies: if your frontend (`client.com`) and backend (`api.com`) live on **different subdomains or domains**, and your access/refresh tokens are stored in `HttpOnly` cookies:

1. Your browser **will not** attach the cookies to cross-origin requests unless you explicitly configure your fetch/axios client with `withCredentials: true` (or `credentials: 'include'`).
2. Your backend **must** explicitly respond with:HTTP
   ```txt
   Access-Control-Allow-Credentials: true
   Access-Control-Allow-Origin: https://client.com
   ```

   <p>
   *(⚠️ Strict Rule: If **`Access-Control-Allow-Credentials`** is **`true`**, your **`Access-Control-Allow-Origin`** header cannot be a wildcard **`*`**. It must explicitly name the requesting domain).*
   </p>

   

## 🛡️ What is CSRF (Cross-Site Request Forgery)?

**CSRF** (sometimes pronounced "sea-surf") is an attack vector that forces an authenticated user to execute unwanted, state-changing actions on a web application where they are currently logged in.

While **XSS** steals your identity by running malicious scripts, **CSRF** tricks your browser into acting as *you* without your knowledge.

### 🔄 How a CSRF Attack Works (Step-by-Step)

Imagine you are logged into your bank website (`bank.com`), which uses a standard session cookie to keep you authenticated.

1. **The Trap:** You visit a malicious website (`evil.com`) or click a sketchy link.
2. **The Hidden Request:** Hidden inside `evil.com` is a malicious form or JavaScript snippet designed to send a background `POST` request to `[bank.com/transfer?amount=1000&to=attacker](https://bank.com/transfer?amount=1000&to=attacker)`.
3. **The Browser's Automatic Behavior:** Because your browser has an active session cookie for `bank.com`, **your browser automatically attaches that cookie** to the request heading toward `bank.com`, even though the request originated from `evil.com`.
4. **The Damage:** `bank.com` receives the request, sees a valid session cookie, assumes *you* intentionally clicked a button to transfer money, and executes the transaction.

### 🍪 The Core Culprit: Automatic Cookie Transmission

The vulnerability exists because **browsers automatically send cookies** associated with a domain on *every single request* to that domain, regardless of which website triggered the request.

If your authentication relies entirely on a session cookie, any external site can trigger actions on your behalf by tricking your browser into making requests to your target server.

### 🔒 How to Defend Against CSRF

Modern web frameworks and browsers use a combination of multi-layered defenses to neutralize CSRF:

#### 1. The `SameSite` Cookie Attribute (Modern Browser Defense)

When setting an authentication or session cookie, developers configure the `SameSite` flag:

- **`SameSite=Strict`:** The browser will **never** send the cookie on cross-site requests. If a user clicks a link from `google.com` or `evil.com` to your app, the cookie is withheld. (Best for highly sensitive apps, but breaks convenience like logging in via external redirects).
- **`SameSite=Lax` (Industry Default):** The browser allows the cookie to be sent only on safe, top-level navigation requests (like clicking a standard link), but blocks it on cross-site sub-requests (like invisible `fetch`, `POST`, or `iframe` requests from `evil.com`).

#### 2. Synchronizer Token Pattern (Anti-CSRF Tokens)

This is the classic backend defense used by frameworks like Ruby on Rails.

- When a user loads a page, the server generates a cryptographically secure, random **Anti-CSRF Token** and embeds it inside the HTML form or meta tags.
- When the user submits a state-changing request (`POST`, `PUT`, `DELETE`), the browser must send this token back.
- **Why it stops CSRF:** An external malicious site (`evil.com`) can force your browser to send cookies, but **it cannot read or guess the secret CSRF token** embedded in your app's DOM due to the Same-Origin Policy. The server checks the token, sees it's missing or invalid, and rejects the request.

#### 3. Custom Request Headers (for APIs)

If you are building an API consumed by a Single Page Application (SPA) using JavaScript frameworks (React, Vue) instead of traditional HTML forms, traditional CSRF tokens are often replaced by requiring a **custom header** (e.g., `X-Requested-With: XMLHttpRequest` or a custom auth header). Malicious third-party sites cannot inject custom headers across origins without triggering a CORS preflight check.

## Related

- [REST API design](api-design.md)
- [TLS, gRPC & JWT at the gateway](networking.md)
