## Title
Open Redirect - HackerOne Live Hacking Events (`hackevents.pwnedbox.site`)

## Description
**Affected URL:** https://hackevents.pwnedbox.site/

**Affected Parameter / Field:** `url` (GET query parameter on `/redirect`)  

**Vulnerability Type:** Unvalidated Redirects and Forwards (Open Redirect)

An **Open Redirect** vulnerability exists in the `url` GET parameter on the `/redirect` endpoint of **HackerOne Live Hacking Events** (`https://hackevents.pwnedbox.site/redirect?url=...`). When a user clicks **Register** or **Register now**, the application routes the request through `/redirect?url=https%3A%2F%://hackerone-events.com` and reflects the `url` parameter directly into the `Location` HTTP response header.

Because the server performs no domain validation or allowlist checking on the `url` parameter, an attacker can supply any arbitrary external URL (such as `https://bing.com`), causing the application to redirect victims off-site to an attacker-controlled website.

## Steps to Reproduce
1. Navigate to `https://hackevents.pwnedbox.site/` and click **Register now** (which sends `GET /redirect?url=https%3A%2F%://hackerone-events.com`).
2. Modify the `url` query parameter to `https://bing.com` (or navigate directly to `https://hackevents.pwnedbox.site/redirect?url=https://bing.com`).
3. Observe that the server responds with `HTTP/2 302 Found` and `Location: https://bing.com`, automatically redirecting the browser to `://bing.com`.

## POC (Proof of Concept)
### Payload URL for hackevents.pwnedbox.site
```text
https://hackevents.pwnedbox.site/redirect?url=https://bing.com
```

### HTTP Request
```http
GET /redirect?url=https://bing.com HTTP/2
Host: hackevents.pwnedbox.site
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
curl -i "https://hackevents.pwnedbox.site/redirect?url=https://bing.com"
```

## Impact
An attacker can craft a malicious event registration link using the trusted `https://hackevents.pwnedbox.site/` domain and trick researchers or attendees into clicking it to redirect them seamlessly to an attacker-controlled website. Successful exploitation allows an attacker to:
* Conduct highly convincing **phishing and credential-harvesting attacks** by mimicking a HackerOne event registration or login portal after redirecting the user off-site.
* Distribute malware or redirect victims to malicious landing pages.
* Potentially chain the open redirect with **OAuth / SSO token theft** if external authentication providers rely on `/redirect`.

## Remediation
* **Use Strict Allowlist Validation:** Validate the `url` parameter against an explicit server-side allowlist of approved domains (such as `://hackerone-events.com`) after fully decoding and parsing the URL.
* **Avoid User-Controlled Redirect Targets:** Instead of passing full destination URLs in the `url` query parameter, use fixed route keys (e.g., `/redirect?target=register`) mapped to hardcoded URLs on the backend.
