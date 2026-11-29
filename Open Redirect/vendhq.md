## Title
Path-Based Open Redirect - Vend (`vendhq.pwnedbox.site`)

## Description
**Affected URL:** https://vendhq.pwnedbox.site/

**Affected Parameter / Field:** URL Request Path (`GET /<PATH>`)  

**Vulnerability Type:** Unvalidated Redirects and Forwards (Open Redirect)

A **Path-Based Open Redirect** vulnerability exists in the request path handling on **Vend** (`https://vendhq.pwnedbox.site/`). When processing incoming requests, the application reflects the raw request URI path directly into the `Location` HTTP response header without proper path normalization or domain validation.

By supplying multiple leading forward slashes followed by an external domain (`///://bing.com`) in the request path, an attacker causes the server to respond with `HTTP/2 302 Found` and `Location: ///://bing.com`, which browsers resolve as a protocol-relative external URL (`https://://bing.com`) and redirect the victim off-site to an attacker-controlled domain.

## Steps to Reproduce
1. Send a `GET` request to `https://vendhq.pwnedbox.site/` with the request path set to `///://bing.com` (or navigate directly to `https://vendhq.pwnedbox.site///://bing.com` in a browser).
2. Observe that the server responds with `HTTP/2 302 Found` and `Location: ///://bing.com`.
3. Observe that the browser resolves the protocol-relative path and automatically redirects off-site to `https://://bing.com`.

## POC (Proof of Concept)
### Payload URL for vendhq.pwnedbox.site
```text
https://vendhq.pwnedbox.site///://bing.com
```

### HTTP Request
```http
GET ///://bing.com HTTP/2
Host: vendhq.pwnedbox.site
User-Agent: Mozilla/5.0
Accept: text/html,application/xhtml+xml
```

### HTTP Response
```http
HTTP/2 302 Found
Content-Type: text/html; charset=UTF-8
Location: ///://bing.com
```

### cURL Verification
```bash
curl --path-as-is -i "https://vendhq.pwnedbox.site///://bing.com"
```

## Impact
An attacker can craft a malicious link using the trusted `https://vendhq.pwnedbox.site/` domain and trick users or retail store staff into clicking it to redirect them seamlessly to an attacker-controlled website. Successful exploitation allows an attacker to:
* Conduct highly convincing **phishing and credential-harvesting attacks** by mimicking the Vend login screen after redirecting the victim off-site.
* Distribute malware or redirect victims to fraudulent point-of-sale or payment pages.
* Potentially chain the open redirect with **OAuth token theft** or **SSRF** bypasses if trusted third-party integrations rely on this domain.

## Remediation
* **Normalize Request Paths Before Routing:** Normalize incoming URI paths to collapse multiple leading slashes (`///` to `/`) and convert backslashes (`\`) before evaluating routing or redirect logic.
* **Enforce Relative Redirect Paths:** Ensure all path-based redirects strictly target relative paths on `vendhq.pwnedbox.site` and reject any redirect target containing multiple leading slashes, a scheme, or an external host.
