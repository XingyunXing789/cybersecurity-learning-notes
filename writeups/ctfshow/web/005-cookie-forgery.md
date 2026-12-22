# ctf.show Web #005 — Cookie Forgery: Trusting the Client With Your Role

> **TL;DR**: The application stores the user's role directly in an unsigned cookie (`role=guest`).
> Log in as `guest/guest`, change that single cookie value to `admin`, refresh, and the flag appears.
> Three equivalent routes are shown: DevTools Application tab, Console one-liner, and Burp Suite.

| Item | Detail |
|---|---|
| Platform | ctf.show — Web Application Security & Protection, Chapter 1 |
| Challenge | Cookie Forgery (Cookie Injection) |
| Vulnerability | Client-side trust of an unsigned authorization cookie (Broken Access Control / CWE-639) |
| Flag | `CTF{cookie_injection_is_fun}` |
| Difficulty | Beginner |

---

## 1. What This Challenge Actually Tests

**HTTPS = HTTP + TLS encryption.** In HTTP, cookies travel as plain text headers on every request.
A safe design keeps the identity/role on the **server** inside a session object (`$_SESSION['role']`),
and puts only an opaque session ID (`PHPSESSID`) in the browser.

This challenge takes the lazy route: after login the server sends `role=guest` in the cookie and
later decides what to show based on **whatever the client sends back**, with no signature or
server-side verification. Because the browser is fully under the user's control, editing that
value is equivalent to editing your own identity.

```text
Safe design:    Cookie: PHPSESSID=<opaque id>   ->  server looks up role in session store
This challenge: Cookie: PHPSESSID=<id>; role=guest  ->  server trusts role directly
Exploit:        Cookie: PHPSESSID=<id>; role=admin  ->  admin view + flag
```

The golden rule here: **never store trust decisions (role, is_admin, balance) in an unsigned cookie.**

---

## 2. Start the Lab and Inspect the Page

Click the challenge card to open the instance dialog, then start the container and open the
target URL. If the platform redirects you to HTTPS and you hit the browser certificate warning
("Your connection isn't private") or a redirect loop, remove the `s` from `https://` so the
address becomes `http://` — the lab note says the range defaults to HTTPS and switching back to
HTTP avoids the issue.

![Figure 1](images/005-01.png)
![Figure 2](images/005-02.png)
![Figure 3](images/005-03.png)

You land on a simple `CTFshow Admin Login` form with Username and Password fields.

![Figure 4](images/005-04.png)

---

## 3. Log In as guest to Receive the Cookie

**This step is mandatory for all three methods.** The server only issues the `role=guest` cookie
after a successful login. Enter `guest` / `guest` and click **Login**.

You should see `Login successful, welcome guest user`.

![Figure 5](images/005-05.png)
![Figure 6](images/005-06.png)

Now the response Set-Cookie has planted two cookies in your browser:
`PHPSESSID=...` (the real session ID) and `role=guest` (the editable trust decision).

---

## 4. Method 1 — Edit the Cookie in DevTools (Best for Learning)

This is the most visual route: you literally see the `role` field and change it yourself.

1. Press `F12` and switch to the **Application** tab (in some Chromium builds it is called **Storage**).
2. In the left sidebar expand **Cookies** and click the current target URL.
3. Find the row named `role`, double-click its value, replace `guest` with `admin`, and press Enter.
4. Press `F5` to reload the page.

![Figure 7](images/005-07.png)
![Figure 8](images/005-08.png)

Result: `You are logged in as an admin user! Flag: CTF{cookie_injection_is_fun}`.

> **Do not touch `PHPSESSID`.** It is only the session identifier; changing it can invalidate your
> session or send you back to the login page. Only `role` needs to become `admin`.

---

## 5. Method 2 — Console One-Liner (Fastest)

After a successful `guest/guest` login, open `F12` → **Console** and run:

```js
document.cookie="role=admin"
```

Press Enter, then `F5` to refresh. The flag appears.

![Figure 9](images/005-09.png)

Why this works: `document.cookie` is writable for cookies scoped to the current page (assuming
`HttpOnly` is not set — here it is not). The browser sends the updated value on the next request.

---

## 6. Method 3 — Burp Suite Proxy / Repeater (Best for Building Packet Skills)

If you already have Burp Suite Community Edition installed, this route lets you see the raw
`Cookie` header and confirm that the server itself — not just the browser DOM — trusts `role`.

1. Launch Burp → **Temporary project in memory** → **Next** → **Use Burp defaults** → **Start Burp**.
2. Go to **Proxy** and confirm **Intercept is off**, then click **Open browser** to launch Burp's
   bundled Chromium with the proxy configured.
3. In Burp's browser, log in with `guest/guest` while Intercept is still off.
4. Turn **Intercept on**, then reload / submit the login so the `POST /check.php` request is caught.
5. In **Raw** view, locate `Cookie: PHPSESSID=...; role=guest` and change only `guest` to `admin`.
6. Click **Forward** (or right-click → **Send to Repeater**, edit the same header, and click **Send**).

![Figure 10](images/005-10.png)
![Figure 11](images/005-11.png)
![Figure 12](images/005-12.png)
![Figure 13](images/005-13.png)
![Figure 14](images/005-14.png)
![Figure 15](images/005-15.png)

The response contains the admin view and `CTF{cookie_injection_is_fun}`.

![Figure 16](images/005-16.png)

Using Repeater is especially instructive: send once with `role=guest`, then once with `role=admin`,
and compare the two responses side by side. That difference is the entire vulnerability.

---

## 7. Choosing a Method

| Goal | Recommended method |
|---|---|
| Fastest flag | Method 2 (Console one-liner) |
| Understand what a cookie actually is | Method 1 (DevTools Application tab) |
| Practice HTTP interception / packet reading | Method 3 (Burp Proxy + Repeater) |

All three produce the same result because they modify the same input: the `role` cookie value.

---

## 8. Pitfalls and Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| No `role` cookie exists | Skipped the `guest/guest` login | Log in first; the cookie is issued on login |
| Bounced back to login page | Edited or deleted `PHPSESSID` | Leave `PHPSESSID` untouched, change only `role` |
| HTTPS certificate warning / loop | Lab defaults to HTTPS | Delete the `s` in `https://` to use `http://` |
| Console says `role=admin` but nothing changes | Forgot to reload, or wrong domain/path scope | Press `F5`; check the cookie appears under the current host |
| Burp browser cannot reach the target | Intercept left on while navigating | Keep Intercept off during normal browsing; turn it on only to catch the target POST |

---

## 9. Prerequisites, Permissions and Risk Notes

- **Scope**: Only practice this on the `ctf.show` training instance or a system you own / are
  explicitly authorized to test. Modifying cookies on a real website to obtain admin rights is
  unauthorized access and may be illegal.
- **Dependencies**: Any modern browser with DevTools; Burp Suite Community Edition is optional for
  Method 3. No account registration is needed beyond the lab's `guest/guest` credentials.
- **Data touched**: The challenge only reads and writes cookies in your own browser profile and
  sends HTTP requests to the lab host. Nothing on your local disk is modified.
- **Misuse consequences**: Indirect object / role tampering against production services can expose
  other users' data, violate laws, and lead to account or legal consequences. Never test outside
  an authorized lab.
- **Isolation and rollback**: Use a dedicated browser profile or the Burp bundled browser; clear
  the lab site's cookies afterward (DevTools → Application → Cookies → Clear) or simply let the
  ctf.show instance expire. Closing the Burp project discards intercepted traffic.
- **Verification**: Confirm the target domain and that the instance belongs to the authorized lab
  before editing any cookie. There is no absolute safety guarantee — stay within the stated scope.

---

## 10. Security Lesson and Fix

The vulnerable pattern is trusting a client-supplied authorization value:

```php
// Vulnerable
$role = $_COOKIE['role'] ?? 'guest';
if ($role === 'admin') { echo $flag; }

// Safer design
session_start();
// role is set at login from the server-side user record, never read from $_COOKIE
if (($_SESSION['role'] ?? '') === 'admin') { echo $flag; }
```

If role information must ever live in a cookie, it needs an HMAC signature or server-side signature and
expiration verified on every request — but session storage is the cleaner default.

---

## References

- [OWASP: Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)
- [OWASP: Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
- [MDN: Document.cookie](https://developer.mozilla.org/en-US/docs/Web/API/Document/cookie)
- [PortSwigger Web Security Academy: Cookie vulnerabilities](https://portswigger.net/web-security/cookies)
