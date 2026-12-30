# Security & Request Pipeline (OWASP ASVS Compliance)

The **SaaS Ticketing & Event Management platform** implements security controls aligned with **OWASP ASVS (Application Security Verification Standard) Level 2**.

## Security Flow Architecture

```mermaid
sequenceDiagram
    autonumber
    actor User as User / Browser
    participant Proxy as Hardened Reverse Proxy
    participant FilterChain as Spring Security Filter Chain
    participant AuthFilter as AuthenticationFilter
    participant Controller as REST Controller
    participant LockAPI as Web Locks API (Browser)

    Note over User, Proxy: 1. Request Ingestion & Network Hardening
    User->>Proxy: HTTPS Request (HttpOnly session cookie, custom CSRF header)
    Proxy->>Proxy: Enforce Security Headers (HSTS, CSP, X-Frame-Options)
    Proxy->>Proxy: Apply Rate Limiting on Auth Endpoints

    Note over Proxy, FilterChain: 2. Filter Chain Processing
    Proxy->>FilterChain: Forward to backend service (non-root container)
    FilterChain->>AuthFilter: Intercept request

    AuthFilter->>AuthFilter: Verify access token cookie & signature
    AuthFilter->>AuthFilter: Populate SecurityContext (Roles & Permissions)

    FilterChain->>Controller: Route to Controller (@PreAuthorize RBAC)
    Controller-->>User: 200 OK / 201 Created (JSON Response)

    Note over User, LockAPI: 3. Session & Token Refresh Lifecycle
    alt Access Token Expired (401 Response)
        User->>LockAPI: navigator.locks.request(...)
        Note over LockAPI: Serializes refresh across tabs (prevents race conditions)
        LockAPI->>Proxy: POST /api/v1/auth/refresh (with HttpOnly refresh cookie)
        Proxy->>Controller: Rotate Refresh Token & Issue new access cookie
        Controller-->>User: Set-Cookie: rotated HttpOnly access/refresh cookies
    end

    Note over User, Controller: 4. Step-up Authentication (Re-auth)
    alt Sensitive Action (Change Email / Terminate All Sessions)
        User->>Controller: Re-verify current password
        Controller->>Controller: Confirm credentials before executing state modification
    end
```

## Security Controls Summary

| Security Control | Implementation Detail | ASVS Objective |
|---|---|---|
| **Token Storage** | `HttpOnly`, `SameSite=Strict`, `Secure` access/refresh cookies | Mitigation of XSS token exfiltration |
| **CSRF Defense** | Custom request header check + `SameSite=Strict` cookies | Defense-in-depth against cross-site forged requests |
| **MFA Verification** | Time-limited OTP delivered via email | Credential compromise mitigation |
| **Token Leakage Defense** | URL fragment token delivery for reset and activation flows | Eliminates leakage in server access logs & `Referer` headers |
| **Race-Condition Defense** | `navigator.locks` Web Locks API for token rotation | Eliminates simultaneous refresh collisions across browser tabs |
| **Input Validation** | Strict length and schema bounds on all endpoints and DTOs | Injection & DoS mitigation |
