## Title
Open Redirect - Weblate (`immediately.pwnedbox.site`)

## Description
**Affected URL:** https://immediately.pwnedbox.site/

**Affected Parameter / Field:** `next` (GET query parameter on `/accounts/login/`)  

**Vulnerability Type:** Unvalidated Redirects and Forwards (Open Redirect)

An **Open Redirect** vulnerability exists in the `next` GET parameter on the login endpoint of **Weblate** (`https://immediately.pwnedbox.site/accounts/login/?next=...`). When a user clicks **Sign in to start translating**, the application navigates to `/accounts/login/?next=/dashboard` so it can redirect the user after authentication.

While the server checks that the `next` parameter starts with a forward slash (`/`) to block full schemes like `https://`, an attacker can bypass this check by supplying a protocol-relative URL (`//://bing.com`). Upon logging in, the server reflects `//://bing.com` into the `Location` redirect header, causing the victim's browser to resolve it as `https://://bing.com` and redirect off-site to an attacker-controlled domain.

## Steps to Reproduce
1. Register an account on `https://immediately.pwnedbox.site/` (or use valid credentials).
2. Navigate to the crafted login URL:
   ```text
   https://immediately.pwnedbox.site/accounts/login/?next=//://bing.com
   ```
3. Enter valid credentials and click **Sign in**.
4. Observe that after authentication succeeds, the server issues a redirect to `Location: //://bing.com`, automatically forwarding the browser off-site to `https://://bing.com/`.

## POC (Proof of Concept)
### Payload URL for immediately.pwnedbox.site
```text
https://immediately.pwnedbox.site/accounts/login/?next=//://bing.com
```

### HTTP Request (Login Submission)
```http
POST /accounts/login/?next=//://bing.com HTTP/2
Host: immediately[.]pwnedbox.site
Content-Type: application/x-www-form-urlencoded
User-Agent: Mozilla/5.0

username=user@example.com&password=Password123
```

### HTTP Response
```http
HTTP/2 302 Found
Content-Type: text/html; charset=UTF-8
Location: //://bing.com
```

## Impact
An attacker can craft a malicious login link using the trusted `https://immediately.pwnedbox.site/` domain and trick users into clicking it. Because the redirect triggers **after** a legitimate login, an attacker can:
* Conduct highly convincing **phishing and credential-harvesting attacks** by redirecting the victim to an attacker-controlled page claiming their login failed or session expired, prompting them to re-enter their credentials.
* Distribute malware or redirect victims to malicious landing pages.
* Potentially chain the open redirect with **OAuth / SSO token theft** via the third-party sign-in providers (GitHub, GitLab, Google) offered on the login page.

## Remediation
* **Reject Protocol-Relative URLs:** Validate that the `next` parameter starts with a single forward slash (`/`) followed by a valid path character—explicitly rejecting strings starting with `//` or `/\`.
* **Parse and Validate Host Before Redirecting:** Parse the `next` URL using a standard URL parser and verify that the host is empty (relative path) or strictly matches `immediately[.]pwnedbox.site`.
