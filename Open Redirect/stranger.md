## Title
Path-Based Open Redirect - HackerOne (`stranger.pwnedbox.site`)

## Description
**Affected URL:** https://stranger.pwnedbox.site/

**Affected Parameter / Field:** URL Request Path (`GET /<PATH>`)  

**Vulnerability Type:** Unvalidated Redirects and Forwards (Open Redirect)

A **Path-Based Open Redirect** vulnerability exists in the request path handling on `https://stranger.pwnedbox.site/`. When processing non-standard request paths, the application reflects the raw request URI path directly into the `Location` HTTP response header without proper normalization or host validation.

While the server blocks standard protocol-relative paths starting with `//` (such as `//://bing.com`), an attacker can bypass this check by inserting a backslash (`//\://bing.com`). Because the backend treats the path as local while modern browsers normalize `\` to `/`, the browser interprets `//\://bing.com` as `https://://bing.com` and redirects the victim off-site to an attacker-controlled domain.

## Steps to Reproduce
1. Send a `GET` request to `https://stranger.pwnedbox.site/` with the request path set to `//\://bing.com` (or navigate directly to `https://stranger.pwnedbox.site//\://bing.com` in a browser).
2. Observe that the server responds with `HTTP/2 302 Found` and `Location: //\://bing.com`.
3. Observe that the browser normalizes the backslash into a forward slash and automatically redirects to `https://://bing.com`.

## POC (Proof of Concept)
### Payload URL for stranger.pwnedbox.site
```text
https://stranger.pwnedbox.site//\://bing.com
```

### HTTP Request
```http
GET //\://bing.com HTTP/2
Host: stranger.pwnedbox.site
User-Agent: Mozilla/5.0
Accept: text/html,application/xhtml+xml
```

### HTTP Response
```http
HTTP/2 302 Found
Content-Type: text/html; charset=UTF-8
Location: //\://bing.com
```

### cURL Verification
```bash
curl --path-as-is -i "https://stranger.pwnedbox.site//%5C://bing.com"
```

## Impact
An attacker can craft a malicious link using the trusted `https://stranger.pwnedbox.site/` domain and trick users into clicking it to redirect them seamlessly to an attacker-controlled website. Successful exploitation allows an attacker to:
* Conduct highly convincing **phishing and credential-harvesting attacks** by leveraging user trust in the legitimate `stranger[.]pwnedbox.site` domain.
* Distribute malware or redirect victims to malicious landing pages.
* Potentially chain the open redirect with **OAuth token theft** or **SSRF** bypasses if trusted third-party integrations rely on this domain.

## Remediation
* **Normalize Request Paths Before Validation:** Normalize incoming URI paths by converting backslashes (`\`) to forward slashes (`/`) and collapsing duplicate slashes (`//` to `/`) before evaluating routing or redirect logic.
* **Enforce Relative Redirect Paths:** Ensure all path-based redirects strictly target relative paths on `stranger[.]pwnedbox.site` and reject any redirect target containing a scheme, backslash, or external host.
