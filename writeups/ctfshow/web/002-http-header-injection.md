# ctf.show Web #002 — HTTP Header Injection (User-Agent)

| | |
|---|---|
| **Platform** | [ctf.show](https://ctf.show) — Web Application Security & Defense course, Chapter 1 |
| **Difficulty** | Very easy (beginner entry challenge, 100 pts) |
| **Category** | Web / HTTP request header manipulation |
| **Skills practiced** | User-Agent header, Burp Suite, browser header-modification extension, curl, DevTools Network panel |
| **Solved date** | 2026-12-20 |
| **Flag** | `CTF{user_agent_inject_success}` |

## TL;DR

This challenge reuses the login page from #001. The username is `admin` and the password is the
flag from the previous challenge, `CTF{easy_base64}`. But logging in now returns
**Invalid User-Agent** — the server only accepts clients whose `User-Agent` header is exactly
`ctf-show-brower` (note: *brower*, no `s`). The server blindly trusts a client-controlled header.
Change `User-Agent` to that value and the login returns the flag. Three ways to do it: Burp Suite,
a browser extension, or curl.

## Prerequisites, Permissions and Risk Notes

This writeup uses several tools. Read this before following along.

- **ctf.show instance** — a temporary, intentionally-vulnerable training container with a random
  domain and a countdown timer. It needs only an internet connection and a browser; no account
  data is read or uploaded by you. The instance is destroyed when the timer expires and the domain
  changes on restart, so replace the domain in any saved command with the current one.
- **Burp Suite Community Edition** (used here: v2026.12.4) — a local intercepting proxy. It listens
  on `127.0.0.1:8080` and, with its bundled browser, sees the traffic you route through it. It does
  not send your traffic to PortSwigger servers. Keep the "Temporary project in memory" option
  unless you explicitly want to save a project file to disk. Only point it at targets you are
  authorized to test. To roll back: close Burp, which discards the in-memory project; no system
  change remains.
- **Browser header-modification extension** (e.g. Modify Header / HackBar) — these require
  "read and change all your data on all websites" permission. That means the extension *can* see
  and alter your traffic on any site. Use a dedicated browser profile or VM for CTF practice and
  do not keep it enabled while logged into banking or mail. Verify the developer name and
  extension ID on the official store page before installing; remove it from the extensions page
  when finished.
- **curl** — a command-line HTTP client. It sends exactly the request you type. Be aware that
  `-k` (`--insecure`) skips TLS certificate verification, so it is acceptable only against this
  self-signed training target; never use it on real sites. Avoid pasting real credentials into
  shell history.
- **Browser DevTools / Network panel** — read-only inspection of requests your own browser makes.
  Tick **Keep log** so the login request survives the page redirect. No permission or install
  needed.

None of these steps are guaranteed safe in every environment; they are safe here because the
target is a disposable lab you are allowed to test. Check the official documentation of each tool
for its current version and permission scope before use.

## Reconnaissance

**1. Locating the challenge.** On ctf.show, under the *Web Application Security & Defense* course,
Chapter 1, the next challenge after #001 is the HTTP header injection task. Launch the target
environment to get a temporary instance URL.

![Challenge list / entry](images/002-01.png)

![Challenge modal](images/002-02.png)

**2. Opening the instance.** Click the provided link (a browser certificate warning may appear
because the lab uses a self-signed certificate — proceed only for this known target).

![Instance link](images/002-03.png)

![Certificate warning](images/002-04.png)

**3. The login page.** The same *CTFshow Admin Login* page as #001. Enter username `admin` and
password `CTF{easy_base64}` (the flag from the previous challenge — mind the `_` and `{}`), but do
not submit yet.

![Login page](images/002-05.png)

**4. The error that points the way.** Submitting normally returns a clear error page:
**Invalid User-Agent**, with the instruction that the resource must be accessed using the
`ctf-show-brower` browser. This is the whole puzzle: change the `User-Agent` request header.

![Invalid User-Agent error](images/002-06.png)

**Why one header changes the outcome.** `User-Agent` is a request header that identifies the
client. This server's logic trusts that text alone as the access check and does not verify it is
genuine. Because the value is written by the client, we can set it to anything — including the
exact string the server expects.

Three methods follow; use whichever you prefer.

## Method 1 — Burp Suite (most standard)

**1. Start Burp Suite.** Open Burp Suite Community Edition (v2026.12.4 here). Choose
**Temporary project in memory** and click **Next**.

![Burp welcome screen](images/002-30.png)

**2. Load defaults.** Select **Use Burp defaults**, then click **Start Burp** to enter the main
window.

![Use Burp defaults](images/002-31.png)

**3. Find the Intercept tab.** Go to the **Proxy** module (Burp's fixed name for the module that
intercepts browser↔server traffic) and open the **Intercept** tab. The button reads
**Intercept is off**.

![Proxy Intercept tab](images/002-32.png)

**4. Open Burp's browser.** Click the orange **Open browser** button. A new browser window
controlled by Burp opens.

**5. Load the login page.** In that browser, open the current challenge URL (the random domain
changes if the instance restarts — use the address shown on your challenge page).

**6. Fill in the credentials.** Username `admin`, password `CTF{easy_base64}`. Do **not** click
Login yet.

![Login page in Burp browser](images/002-33.png)

**7. Turn on intercept, then submit.** Back in Burp, click **Intercept off** so it becomes
**Intercept on**. Switch to the browser and click the green **Login** — the page will appear to
hang. In Burp, a request appears in the Intercept list. Look for the one with **Method = POST**,
URL containing `/check.php`, and body `username=admin&password=CTF{easy_base64}`. If a different
request (icon, script) is caught, click **Forward** to release it until the POST appears.
**Do not click Drop** — that discards the request and fails the login.

![Intercepted POST /check.php](images/002-34.png)

**8. Edit User-Agent.** Select the POST request and switch the Request view to **Raw** (the raw
text view; less error-prone than Pretty for editing). Find the line starting with `User-Agent:`
— the header name uses a hyphen, not an underscore. Delete everything after the colon and set:

```text
User-Agent: ctf-show-brower
```

The required value is `ctf-show-brower` with no `s` in *brower*.

![Editing User-Agent in Raw view](images/002-35.png)

**9. Forward and read the flag.** Click **Forward**, then change **Intercept on** back to
**Intercept off** so the result page is not caught too. Back in the browser:

```text
Login successful! Flag: CTF{user_agent_inject_success}
```

![Flag via Burp](images/002-36.png)

## Method 2 — Browser extension (most convenient)

If you prefer not to run Burp, a request-header extension such as **Modify Header** or **HackBar**
can do the same job. (See the risk note above about extension permissions.)

**1. Install and open.** Find the extension in your browser's store, install it, and click its
toolbar icon.

![Install / open extension](images/002-07.png)

**2. Add a rule.** Click **Add Rule**.

![Add Rule](images/002-08.png)

**3. Fill the rule fields.**
- **DOMAIN / URL PATTERN** — which sites the rule applies to. The **Current Tab** button fills in
  the current URL. Leaving it blank means "all URLs" (useful if a complex auto-filled regex fails
  to match).
- **Header Name** — `User-Agent` (fixed HTTP field name; spelling and hyphen matter).
- **Header Value** — `ctf-show-brower` (no `s`).

![Rule fields](images/002-09.png)

**4. TYPE = Request.** Choose **Request** (the browser→server direction); you are forging the
client identity. **Response** would change the server→browser direction and has no effect here.

![TYPE Request](images/002-10.png)

**5. ACTION = Modify (set).** Choose **Modify (set)** to replace the whole value. **Append / Add**
would only append text.

![ACTION Modify set](images/002-11.png)

**6. STATUS = Active.** Make sure the rule's switch is on; an inactive rule is saved but does
nothing. Click the **Save Rule** button.

![Save rule](images/002-12.png)

![Rule saved](images/002-13.png)

**7. Re-submit the login.** Refresh the challenge page, enter `admin` / `CTF{easy_base64}` again,
and click Login.

![Re-submit login](images/002-14.png)

![Login attempt](images/002-15.png)

**If the flag does not appear — troubleshooting:**

**a. The rule may not be applied.** The auto-filled **DOMAIN / URL PATTERN** regex can fail to
match the login URL. Edit the rule and clear that field so it matches all URLs, then refresh.

![Clear domain pattern](images/002-16.png)

![After refresh](images/002-17.png)

**b. Confirm the header really changed.** A refresh does not prove the request carried the new
header. Open DevTools (**F12**) and switch to the **Network** panel.

![Network panel](images/002-18.png)

Before submitting, set up capture: turn on the red **Record** button, clear old entries with the
trash icon, and tick **Keep log** — otherwise the login redirect wipes the request you need.

![Record settings](images/002-19.png)

![Record settings continued](images/002-20.png)

![Keep log](images/002-21.png)

Submit the login (account `admin`, password `CTF{easy_base64}`).

![Click Login](images/002-22.png)

The list fills with scripts, images and extension traffic. Filter by **Doc** (Document) — a plain
HTML form submission produces a document request, not Fetch/XHR. If unsure, choose **All** and
search `check.php` in the Filter box; pick the newest `check.php`. Two entries can appear because
each refresh/submit creates a new request.

![Doc requests](images/002-23.png)

![check.php entries](images/002-24.png)

![Newest check.php](images/002-25.png)

Select the request and confirm **Request Method = POST** and **Status Code = 200**.

![General / POST](images/002-26.png)

Then under **Headers → Request Headers**, find `User-Agent: ctf-show-brower`. (`Sec-Ch-Ua` may
still show Edge/Chromium — that is a Client Hints header the server does not check here.)

![Request Headers User-Agent](images/002-27.png)

**c. Check extension permissions.** Under Manifest V3 an extension may only modify HTTPS requests;
if the lab is HTTP the rule will not fire. In `edge://extensions/` → Details, set site access to
"on all sites" and make sure the extension is enabled.

**d. Rule out other extensions.** Other security or ad-block extensions may rewrite headers.
Disable all but the header modifier and retry.

## Method 3 — curl (most direct)

curl sends the request straight from the command line, bypassing the browser entirely.

**1. Open the right terminal.** On Windows use CMD (`Win + R` → `cmd`) or PowerShell
(`Win + X` → Windows PowerShell). **In PowerShell, write `curl.exe`, not `curl`** — `curl` is an
alias for `Invoke-WebRequest` there and has different arguments.

**2. Build the command** (one line; replace the domain with your current instance URL):

```bash
curl.exe -s -X POST "https://fb8ab9fd-58fc-4ac7-a3f8-ac3e60462a9d.challenge.ctf.show/check.php" -d "username=admin&password=CTF{easy_base64}" -H "User-Agent: ctf-show-brower"
```

**3. Run it.** The response prints the flag `CTF{user_agent_inject_success}`.

**If nothing prints — troubleshooting:**

**a. Remove `-s` and add `-v`.** `-s` is silent mode and hides errors; `-v` shows the full
request/response:

```bash
curl.exe -v -X POST "https://fb8ab9fd-58fc-4ac7-a3f8-ac3e60462a9d.challenge.ctf.show/check.php" -d "username=admin&password=CTF{easy_base64}" -H "User-Agent: ctf-show-brower"
```

Look for `HTTP/1.1 200 OK` and the flag, or errors such as `Connection refused` / `Timeout`.

**b. Check the terminal.** In PowerShell, `curl` may be the `Invoke-WebRequest` alias. Run
`curl --version` — if it prints a libcurl version, the environment is correct.

**c. Ignore the self-signed certificate (lab only).** The lab uses a self-signed cert; curl
rejects it by default. If `-v` shows an SSL handshake failure, add `-k` (`--insecure`):

```bash
curl.exe -k -v -X POST "https://fb8ab9fd-58fc-4ac7-a3f8-ac3e60462a9d.challenge.ctf.show/check.php" -d "username=admin&password=CTF{easy_base64}" -H "User-Agent: ctf-show-brower"
```

Use `-k` only for this kind of untrusted lab target, never on real sites. Alternatively, if the
lab supports HTTP, change `https://` to `http://`:

```bash
curl.exe -s -X POST "http://fb8ab9fd-58fc-4ac7-a3f8-ac3e60462a9d.challenge.ctf.show/check.php" -d "username=admin&password=CTF{easy_base64}" -H "User-Agent: ctf-show-brower"
```

A third option is importing the lab's root certificate into Windows' Trusted Root store, but that
is more involved than the two approaches above.

![curl result](images/002-28.png)

![Solved](images/002-29.png)

## Pitfalls I fell into

1. **The extension rule did not match the URL.** The auto-filled DOMAIN regex failed; clearing it
   (match all URLs) fixed it.
2. **Assuming a refresh means the header changed.** Only the Network panel proves what was sent —
   and without **Keep log**, the login redirect erased the very request I needed to inspect.
3. **Spelling.** The value is `ctf-show-brower` (no `s`), and the header name uses a hyphen.
4. **`-s` hid curl's errors.** Removing it and using `-v` exposed the real problem.
5. **Self-signed certificate.** Command-line curl needs `-k` (or `http://`) on this lab; the
   browser only needed a manual "proceed anyway".

## Lessons learned

- A header value the client controls cannot be a security check. Server-side trust of
  `User-Agent` is broken by design.
- Burp, an extension, and curl are three views of the same thing: an HTTP request you can shape.
  Learning all three builds intuition about what the browser hides.
- DevTools Network + **Keep log** is the ground truth for "what did my browser actually send?"
- `brower` is a typo in the challenge, not in my notes — copy it exactly.

## References

- [HTTP User-Agent — MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/User-Agent)
- [Burp Suite Documentation](https://portswigger.net/burp/documentation/desktop)
- [curl documentation](https://curl.se/docs/)
- [ctf.show](https://ctf.show)
