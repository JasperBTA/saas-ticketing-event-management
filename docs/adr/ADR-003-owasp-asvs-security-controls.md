# ADR-003: OWASP ASVS Compliance & Session Security Lifecycle

## Status
Accepted

## Context
Ticketing systems are frequent targets of credential stuffing, session hijacking, automated scalping, and CSRF exploits. The system required defense-in-depth aligned with the **OWASP Application Security Verification Standard (ASVS) Level 2**.

Key vulnerabilities addressed:
1. Token theft via Cross-Site Scripting (XSS) if tokens are stored in `localStorage`.
2. Cross-Site Request Forgery (CSRF) on state-modifying endpoints when using cookies.
3. Token leakage in reverse proxy and CDN access logs via query parameters.
4. Race condition loops when multiple browser tabs simultaneously trigger refresh token rotation, causing unintended session revocation.

## Decision
We implemented a multi-layered security lifecycle across Spring Security, the reverse proxy, and client coordination:

1. **HttpOnly Cookie Architecture:**
   - HttpOnly access/refresh cookies are issued exclusively with `HttpOnly`, `SameSite=Strict`, and `Secure` attributes. Client-side JavaScript cannot read raw session tokens.
2. **Defense-in-Depth CSRF Defense:**
   - In addition to `SameSite=Strict`, all state-changing requests require a custom request header, which cannot be sent by cross-origin HTML `<form>` submissions without explicit CORS pre-flight consent.
3. **Sensitive Token Handling via URL Fragments:**
   - Password reset and account activation links use URL fragment token delivery rather than query parameters.
   - Browsers do not transmit URL fragments to servers in HTTP request lines or `Referer` headers, eliminating token leakage in web server access logs.
4. **Web Locks API Refresh Serialization:**
   - When access tokens expire, concurrent requests across multiple browser tabs are synchronized using the browser Web Locks API (`navigator.locks`).
   - Exactly one tab performs the refresh mutation; subsequent tabs reuse the newly issued session cookie, eliminating refresh-token race conditions.
5. **Step-Up Authentication (Re-authentication):**
   - High-privilege actions (changing account email, remote session termination) require explicitly re-submitting the current password in a dedicated step-up challenge.

## Consequences

### Positive:
- Resilient against automated XSS token harvesting, CSRF, and concurrent tab revocation.
- Strong auditing baseline suitable for commercial SaaS compliance.

### Negative / Trade-offs:
- Requires hardened local and staging development configurations (HTTPS and cookie domain handling).
