# ctf.show Web #003 — Base64 Multi-Layer Nested Decoding (Brute-Force Padding)

| | |
|---|---|
| **Platform** | [ctf.show](https://ctf.show) — Web Application Security & Defense course, Chapter 1 |
| **Difficulty** | Easy–medium for a beginner (100 pts) |
| **Category** | Web / client-side JavaScript reverse engineering, Base64, brute force |
| **Skills practiced** | DevTools Elements & Network, reading a JS validation chain, Base64 `btoa`/`atob`, reversing salt + truncation + reversal, 3-character brute force, cleaning up leftover proxy/extension state |
| **Solved date** | 2026-12-22 |
| **Flag** | `CTF{base64_brute_force_success}` |

## TL;DR

The login page hides its password check in an inline `<script>`. The check applies five Base64
operations to the input, mixing in fixed salt strings, a reversal, and two truncations that discard
leading characters. Because those truncations destroy data, the transformation is not injective:
many plaintexts produce the same final string, so a small brute force over the discarded 3 Base64
characters is part of the intended solution. Reversing the chain recovers `7A7316` as the primary
password. Logging in also requires `User-Agent: ctf-show-brower` (the same deliberately misspelled
value as #002), so the leftover header rule from the previous challenge must be turned back on
*after* first cleaning the environment to see a normal request.

## Prerequisites, Permissions and Risk Notes

This challenge uses a browser, DevTools, and a header-modification extension. Read this before
following along.

- **ctf.show instance** — a temporary, intentionally-vulnerable training container with a random
  subdomain and a countdown timer. It needs only an internet connection and a browser. No personal
  account data is read or uploaded by you; the only request body sent is a username and password
  typed into the lab form. The instance is destroyed when the timer expires, so always replace the
  domain in saved notes with the current one from the challenge modal.
- **Browser DevTools** — built into the browser, no extra permission. With "Keep log" enabled,
  Network retains requests across reloads; that history can contain cookies and tokens from other
  tabs in the same tab/session, so clear the log or use a dedicated profile when you are done.
- **HTTPS certificate warning** — ctf.show lab instances use self-signed certificates. Clicking
  "Continue to ... (unsafe)" bypasses certificate validation **for that site only**. It is fine in
  an isolated lab, but never train yourself to click through certificate warnings on banking, mail,
  or production systems: that is exactly how a real man-in-the-middle attack would look. There is
  no guarantee that every warning you see is benign; verify the host and why it appeared.
- **Modify Headers extension** (or Burp Suite) — requires broad "read and change all your data on
  all websites" permission. It can alter requests to any site, not just the lab. Use a dedicated
  browser profile or VM; turn the global switch OFF and delete or scope the rule when finished.
  Install only from the official store after checking the developer name, version, and permission
  scope. Rollback: switch OFF, delete the rule, or remove the extension from the extensions page.
- **Brute-force script** — the 3-character search below runs locally in a browser console or Python
  interpreter against a string you already have. It does not scan, flood, or connect to any external
  host. If you adapt it to send requests, do so only against your own authorized lab instance and
  keep the request rate low.
- No step here gives absolute safety. Stay inside authorized CTF labs, keep lab credentials separate
  from real accounts, and revert browser/proxy state before browsing normally.

## Step 1 — Start the instance and handle the certificate warning

Open the challenge **Base64 Multi-Layer Nested Decoding** from the ctf.show Web course, then click
**Start environment** in the modal.

![Figure 1](images/003-01.png)

The modal shows an instance URL such as
`https://9bd90564-6c27-4513-9811-244b7f1b87c3.challenge.ctf.show/`. Copy it.

![Figure 2](images/003-02.png)

Opening the HTTPS instance may show `NET::ERR_CERT_AUTHORITY_INVALID`. In this lab context, use the
**Continue to <host> (unsafe)** link to proceed.

![Figure 3](images/003-03.png)

## Step 2 — The hidden trap: clean up the previous challenge's environment first

If you followed #002 right before this, press F12 → **Network** → check **Keep log** → select **Doc**
→ click the document request → **Headers** → **Request Headers**. You may see:

```text
User-Agent: ctf-show-brower
```

![Figure 4](images/003-04.png)

That is not this challenge's doing. In #002 we enabled a **Modify Headers** rule with a blank
domain pattern, so it rewrote the `User-Agent` on *every* site. Before starting a new challenge,
clean the slate:

1. Click the **Modify Headers** icon and switch the master toggle from **ON** to **OFF**, or disable
   / delete the `User-Agent → ctf-show-brower` rule.
2. If Burp Suite is running, confirm **Intercept is off**.
3. Reload the page, then verify in DevTools that `User-Agent` is back to a normal
   `Mozilla/5.0 ...` / `Edge/...` value.

Only after that verification should you begin solving. (Ironically, this challenge *also* needs
`ctf-show-brower` at login — but we will re-enable it deliberately, for this instance only, in
Step 6. Cleaning first ensures you know exactly which rule is active and why.)

## Step 3 — Read the JavaScript in Elements

Open F12 → **Elements**, expand the `<script>` block at the bottom of `<body>`, and look for the
`submit` listener and `validatePassword`.

![Figure 5](images/003-05.png)

![Figure 6](images/003-06.png)

The essential logic is:

```js
const correctPassword = "SXpVRlF4TTFVelJtdFNSazB3VTJ4U1UwNXFSWGRVVlZrOWNWYzU=";

document.getElementById("loginForm").addEventListener("submit", function (event) {
  function validatePassword(input) {
    let encoded = btoa(input);
    encoded = btoa(encoded + 'xH7jK').slice(3);
    encoded = btoa(encoded.split('').reverse().join(''));
    encoded = btoa('aB3' + encoded + 'qW9').substr(2);
    return btoa(encoded) === correctPassword;
  }
  // ... compare, then show the result
});
```

Plain-language translation of the pieces:

| Code | Meaning |
|---|---|
| `const correctPassword = "..."` | A fixed target string stored in the page — **not** the password to type in |
| `function validatePassword(input)` | A checking function; `input` is what you type |
| `btoa(x)` | Encode `x` as Base64 (add one "layer") |
| `atob(x)` | Decode Base64 (remove one "layer") |
| `+ 'xH7jK'`, `'aB3' + ... + 'qW9'` | Fixed salt strings added by the author |
| `.slice(3)` / `.substr(2)` | Throw away the first 3 / 2 characters of the encoded result |
| `.split('').reverse().join('')` | Reverse the character order |
| `===` | Strict equality; only an exact match passes |

> Note on the target string: make sure you copy `SXpVRlF4TTFVelJtdFNSazB3VTJ4U1UwNXFSWGRVVlZrOWNWYzU=`
> from your own page. A truncated or mistyped constant will make every reverse step fail.

## Step 4 — Reverse the five layers

`btoa` and `atob` are inverse operations. To undo the chain, walk from the final string backwards:
decode where it encoded, reverse where it reversed, remove salt where it added salt, and **restore
the sliced prefix where it cut characters off**.

Forward chain, using the recovered plaintext `7A7316`:

```text
Plaintext:              7A7316
(1) btoa(plain)         -> N0E3MzE2
(2) btoa((1)+'xH7jK')   -> FM016RTJ4SDdqSw==   (after .slice(3))
(3) btoa(reverse((2)))  -> PT13U3FkRFM0SlRSNjEwTUY=
(4) btoa('aB3'+(3)+'qW9')-> IzUFQxM1UzRmtSRk0wU2xSU05qRXdUVVk9cVc5  (after .substr(2))
(5) btoa((4))           -> SXpVRlF4TTFVelJtdFNSazB3VTJ4U1UwNXFSWGRVVlZrOWNWYzU=
```

Reverse chain:

1. **Undo (5):** `atob(correctPassword)` → `IzUFQxM1UzRmtSRk0wU2xSU05qRXdUVVk9cVc5` (= (4)).
2. **Undo (4):** the forward step prefixed `'aB3'` before encoding, whose Base64 starts with `YUIz`,
   then dropped the first 2 characters (`YU`). Restore `YU` and decode:
   `atob("YU" + (4))` → `aB3PT13U3FkRFM0SlRSNjEwTUY=qW9`. Strip the 3-character salt at each end
   → (3) = `PT13U3FkRFM0SlRSNjEwTUY=`.
3. **Undo (3):** decode then reverse: `atob((3))` then reverse the characters → (2) =
   `FM016RTJ4SDdqSw==`.
4. **Undo (2):** the forward step dropped the first **3** Base64 characters of
   `btoa((1) + 'xH7jK')`. Unlike step 4, that prefix depends on the unknown (1), so there is no
   fixed `YU` to restore. This is the brute-force part: try all 64³ ≈ 262,144 combinations of 3
   Base64 characters, prepend each to (2), `atob` it, and keep candidates that end with the salt
   `xH7jK`. The portion before that salt is (1).
5. **Undo (1):** `atob("N0E3MzE2")` → `7A7316`.

A local Python check for step 4 (no network access):

```python
import base64, string
alphabet = string.ascii_uppercase + string.ascii_lowercase + string.digits + '+/'
s2 = 'FM016RTJ4SDdqSw=='
for a in alphabet:
    for b in alphabet:
        for c in alphabet:
            try:
                decoded = base64.b64decode(a + b + c + s2).decode('ascii')
            except Exception:
                continue
            if decoded.endswith('xH7jK'):
                s1 = decoded[:-5]
                try:
                    print(s1, base64.b64decode(s1).decode('ascii'))
                except Exception:
                    pass
```

Among the printable hits, `N0E3MzE2` → `7A7316` is the clean primary plaintext; other ASCII
strings such as `017316` also satisfy the chain.

### Why more than one password works

`slice(3)` and `substr(2)` permanently discard encoded characters. Once information is thrown away,
the function is no longer one-to-one, so different inputs can collide onto the same
`correctPassword`. I verified that both `7A7316` and `017316` produce the exact same final string
and both pass the front-end check. `7A7316` is the one reconstructed directly from the chain, so
that is the one to use; `017316` is a neat illustration of the lossy-truncation flaw — and the
reason the challenge is named *brute_force*.

## Step 5 — Why I did not just bypass the JavaScript

Two ideas I tried before committing to the reverse solution:

- **Overwrite `validatePassword` in the console.** It is declared inside the `submit` listener's
  closure, so it is not reachable from the global scope.
- **POST directly to `check.php`.** That returned 404; the flag is not issued by that endpoint on
  its own.

This is a beginner's judgement, not a proof that no other route exists — if you find a cleaner
bypass, I would love to hear about it. For now, recovering the real password through the normal
login flow is the reliable path.

## Step 6 — Re-enable the User-Agent and log in

Even with the right password, the server rejects the login unless `User-Agent` is exactly
`ctf-show-brower` (misspelled on purpose — no `s`).

![Figure 7](images/003-07.png)

Now that Step 2 has given us a clean baseline, deliberately add the rule for **this** challenge:

- **Modify Headers:** add `User-Agent` = `ctf-show-brower`, Type = `Request`,
  Action = `Modify (set)`, Status = `Active`, master switch **ON**. If you keep the domain/URL
  pattern blank, remember to switch it OFF right after finishing this challenge.

![Figure 8](images/003-08.png)

![Figure 9](images/003-09.png)

- **Or Burp Suite:** intercept the login POST and replace the whole `User-Agent` line with
  `User-Agent: ctf-show-brower`, then Forward (see #002 for the full walkthrough).

Refresh the page, enter `admin` / `7A7316`, and submit. The verification page returns
`Login successful! Flag: CTF{base64_brute_force_success}`.

![Figure 10](images/003-10.png)

Submit the flag on the challenge modal and get **Correct**.

![Figure 11](images/003-11.png)

## Pitfalls I fell into

1. **Leftover extension state from #002.** The blank-pattern `User-Agent` rule made every new
   challenge look like it already had a custom header. Always inspect a clean request before
   concluding anything about the current challenge.
2. **Copying the wrong constant.** There are long Base64 strings in the page; one mistyped
   character breaks the whole reverse chain. Verify the constant against your own DevTools output.
3. **Forgetting the order of operations.** Reversing requires "decode → reverse" for the reversal
   step, and "restore prefix → decode → strip salt" for the salt-and-truncate steps. Doing them in
   forward order yields garbage.
4. **Expecting a unique password.** Because two steps truncate, the check accepts multiple
   plaintexts. That is a property of this challenge's construction, not a bug in your decoder.
5. **Thinking the password alone is enough.** The server-side UA check is separate from the
   client-side password check.

## Lessons learned

- Client-side validation is never a security boundary: the algorithm, salts, and target value are
  all delivered to the browser.
- Base64 is an encoding, not encryption. Stacking it five times with salts and truncation adds
  manual work, not real confidentiality.
- Truncating encoded output destroys information and turns a check into a many-to-one function;
  brute-forcing the missing prefix is often feasible because Base64 has only 64 possible characters
  per position.
- Environment hygiene matters in CTF practice. Proxy interceptors and header extensions persist
  across tabs and challenges — label, scope, and disable them when you switch targets.

## References

- [ctf.show](https://ctf.show) — Web Application Security & Defense course, Chapter 1
- [MDN — `btoa()`](https://developer.mozilla.org/en-US/docs/Web/API/btoa)
- [MDN — `atob()`](https://developer.mozilla.org/en-US/docs/Web/API/atob)
- [Previous writeup: #002 HTTP Header Injection](002-http-header-injection.md)
