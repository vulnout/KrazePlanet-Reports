## Title
Open Redirect - Semrush (`out.pwnedbox.site`)

## Description
**Affected URL:** https://out.pwnedbox.site/

**Affected Parameter / Field:** `url` (GET query parameter)  

**Vulnerability Type:** Unvalidated Redirects and Forwards (Open Redirect)

An **Open Redirect** vulnerability exists in the `url` GET parameter on `https://out.pwnedbox.site/`. When a user clicks an outbound **Visit Page** button on the keyword rankings table, the application routes the request through `/?url=<DESTINATION_URL>` and issues an `HTTP 302 Found` redirect using the exact value supplied in the `url` parameter.

Because the server performs no validation or allowlist checking on the `url` parameter, an attacker can replace the destination with any arbitrary external domain (such as `https://bing.com`), causing the application to redirect victims off-site to an attacker-controlled website.

## Steps to Reproduce
1. Navigate to `out.pwnedbox.site` and click any **Visit Page** button (which triggers `GET /?url=https%3A%2F%://semrush.com%2Ffeatures%2F`).
2. Modify the `url` query parameter to `https://bing.com` (or navigate directly to `https://out[.]pwnedbox.site/?url=https://bing.com`).
3. Observe that the server responds with `HTTP/2 302 Found` and `Location: https://bing.com`, automatically redirecting the browser to `bing.com`.

## POC (Proof of Concept)
### Payload URL for out.pwnedbox.site
```text
https://out[.]pwnedbox.site/?url=https://bing.com
```

### HTTP Request
```http
GET /?url=https://bing.com HTTP/2
Host: out[.]pwnedbox.site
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
curl -i "https://out[.]pwnedbox.site/?url=https://bing.com"
```

## Impact
An attacker can craft a malicious link using the trusted `https://out[.]pwnedbox.site/` domain and trick users into clicking it to redirect them seamlessly to an attacker-controlled website. Successful exploitation allows an attacker to:
* Conduct highly convincing **phishing and credential-harvesting attacks** by leveraging user trust in the legitimate `out[.]pwnedbox.site` domain.
* Distribute malware or redirect victims to malicious landing pages.
* Potentially chain the open redirect with **OAuth token theft** or **SSRF** bypasses if trusted third-party integrations rely on this domain.

## Remediation
* **Use Strict Allowlist Validation:** Validate the `url` parameter against a strict server-side allowlist of approved domains (e.g., `semrush.com`) after fully decoding and parsing the URL.
* **Avoid User-Controlled Redirect Targets:** Instead of passing raw destination URLs in the `url` query parameter, use indirect reference IDs (e.g., `/?target_id=1`) mapped to hardcoded URLs on the backend.
* **Display an External Redirect Warning:** If dynamic external redirects are required, display an interstitial warning page notifying the user that they are leaving `out[.]pwnedbox.site` before forwarding them.
