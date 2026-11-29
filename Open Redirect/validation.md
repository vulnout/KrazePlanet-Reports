## Title
Open Redirect - Acme (`validation.pwnedbox.site`)

## Description
**Affected URL:** https://validation.pwnedbox.site/

**Affected Parameter / Field:** `url` (GET query parameter on `/llink`)  

**Vulnerability Type:** Unvalidated Redirects and Forwards (Open Redirect)

An **Open Redirect** vulnerability exists in the `url` GET parameter on the `/llink` endpoint of **Acme** (`https://validation.pwnedbox.site/llink?url=...`). During the authentication flow, the application forwards users through `/llink?url=/messages` and reflects the `url` query parameter directly into the `Location` HTTP response header.

Because the server performs no validation to ensure that `url` points to a relative internal path on `validation.pwnedbox.site`, an attacker can supply an arbitrary external domain (such as `https://bing.com`), causing the application to redirect victims off-site to an attacker-controlled website.

## Steps to Reproduce
1. Navigate to `https://validation.pwnedbox.site/` and sign in (which triggers `GET /llink?url=/messages`).
2. Modify the `url` query parameter to `https://bing.com` (or navigate directly to `https://validation.pwnedbox.site/llink?url=https://bing.com`).
3. Observe that the server responds with `HTTP/2 302 Found` and `Location: https://bing.com`, automatically redirecting the browser to `://bing.com`.

## POC (Proof of Concept)
### Payload URL for validation.pwnedbox.site
```text
https://validation.pwnedbox.site/llink?url=https://bing.com
```

### HTTP Request
```http
GET /llink?url=https://bing.com HTTP/2
Host: validation[.]pwnedbox.site
User-Agent: Mozilla/5.0
Accept: text/html,application/xhtml+xml
```

### HTTP Response
```http
HTTP/2 302 Found
Content-Type: text/html; charset=UTF-8
Location: https://bing.com
```

### cURL Verification
```bash
curl -i "https://validation.pwnedbox.site/llink?url=https://bing.com"
```

## Impact
An attacker can craft a malicious link using the trusted `https://validation.pwnedbox.site/` domain and trick workspace users into clicking it to redirect them seamlessly to an attacker-controlled website. Successful exploitation allows an attacker to:
* Conduct highly convincing **phishing and credential-harvesting attacks** by mimicking the Acme (`://slack.com`) login prompt after redirecting the user off-site.
* Distribute malware or redirect victims to malicious landing pages.
* Potentially chain the open redirect with **OAuth / SSO token theft** if external identity providers rely on `/llink` for post-login redirection.

## Remediation
* **Enforce Relative Redirect Paths:** Validate that the `url` parameter begins with a single forward slash (`/`) and does not start with `//` or contain a scheme/host, ensuring all redirects on `/llink` remain strictly internal to `validation[.]pwnedbox.site`.
* **Use Strict Allowlist Validation:** Alternatively, map fixed destination keys (e.g., `url=messages`) to hardcoded internal paths on the server.
