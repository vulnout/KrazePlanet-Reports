## Title
Open Redirect - Zaption (`zaption.pwnedbox.site`)

## Description
**Affected URL:** https://zaption.pwnedbox.site/

**Affected Parameter / Field:** `returnTo` (GET query parameter on `/logout`)  

**Vulnerability Type:** Unvalidated Redirects and Forwards (Open Redirect)

An **Open Redirect** vulnerability exists in the `returnTo` GET parameter on **Zaption** (`https://zaption.pwnedbox.site/logout?returnTo=...`). When an authenticated user clicks **Sign out**, the application sends a request to `/logout?returnTo=/` and reflects the `returnTo` parameter value directly into the `Location` HTTP response header.

Because the server performs no validation to ensure that `returnTo` points to a relative internal path on `zaption.pwnedbox.site`, an attacker can supply an arbitrary external URL (such as `https://bing.com`), causing the application to log the user out and redirect them off-site to an attacker-controlled domain.

## Steps to Reproduce
1. Log in to `https://zaption.pwnedbox.site/` and click **Sign out** in the profile dropdown menu (which sends `GET /logout?returnTo=/`).
2. Modify the `returnTo` query parameter to `https://bing.com` (or navigate directly to `https://zaption.pwnedbox.site/logout?returnTo=https://bing.com`).
3. Observe that the server responds with `HTTP/2 302 Found` and `Location: https://bing.com`, automatically redirecting the browser to `://bing.com`.

## POC (Proof of Concept)
### Payload URL for zaption.pwnedbox.site
```text
https://zaption.pwnedbox.site/logout?returnTo=https://bing.com
```

### HTTP Request
```http
GET /logout?returnTo=https://bing.com HTTP/2
Host: zaption.pwnedbox.site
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
curl -i "https://zaption.pwnedbox.site/logout?returnTo=https://bing.com"
```

## Impact
An attacker can craft a malicious logout link using the trusted `https://zaption.pwnedbox.site/` domain and trick students or instructors into clicking it to terminate their session and redirect them seamlessly to an attacker-controlled website. Successful exploitation allows an attacker to:
* Conduct highly convincing **phishing and credential-harvesting attacks** immediately after logging the victim out (when users naturally expect a login screen).
* Distribute malware or redirect victims to malicious landing pages.
* Potentially chain the open redirect with **OAuth / SSO token theft** if external identity providers rely on this logout flow.

## Remediation
* **Enforce Relative Redirect Paths:** Validate that the `returnTo` parameter begins with a single forward slash (`/`) and does not start with `//` or contain a scheme/host, ensuring all post-logout redirects remain strictly within `zaption[.]pwnedbox.site`.
* **Use Strict Allowlist Validation:** Alternatively, map fixed destination keys (e.g., `returnTo=home`) to hardcoded internal paths on the server.
