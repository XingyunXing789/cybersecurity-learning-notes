# ctf.show Web #001 — Base64 Hidden Password

| | |
|---|---|
| **Platform** | [ctf.show](https://ctf.show) — Web Application Security & Defense course, Chapter 1 |
| **Difficulty** | Very easy (beginner entry challenge, 100 pts) |
| **Category** | Web / front-end source code inspection |
| **Skills practiced** | Browser DevTools, Base64 decoding |
| **Solved date** | 2026-12-17 |

## TL;DR

The challenge gives a login page with the username pre-filled but no password. Opening the page source
with DevTools and searching for `password` reveals the verification logic inside a `<script>` tag —
the correct password is stored Base64-encoded. Decoding it yields the flag directly:
`CTF{easy_base64}`.

## Reconnaissance

**1. Finding the challenge.** On the ctf.show challenge list, under the *Web Application Security
& Defense* course, Chapter 1, the first challenge is *Base64 Hidden Password* — 100 points,
flagged as suitable for complete beginners.

![Challenge list on ctf.show](images/01-challenge-list.png)

The challenge description states the flag format is fixed as `CTF{xxxxxx}`.

![Challenge modal](images/02-challenge-modal.png)

**2. Launching the instance.** Clicking *Launch Target Environment* spawns a temporary container
and gives an instance URL such as
`https://8f95ff62-6144-4bc9-ac07-add1b677f4c4.challenge.ctf.show/`, valid for a limited time
(countdown shown in the modal).

![Instance URL in the challenge modal](images/03-instance-link.png)

**3. Browser certificate warning.** Opening the URL shows a "Your connection isn't private"
warning (`NET::ERR_CERT_AUTHORITY_INVALID`). This is expected: the challenge container uses a
self-signed certificate that the browser does not trust. Since this is a deliberate training
target we own, it is safe here to click **Advanced → Proceed to … (unsafe)**.

> In real life, never bypass this warning on a site you don't know — that is exactly the
> scenario the warning exists for.

![Certificate warning](images/04-cert-warning.png)

![Proceed to the site (unsafe)](images/05-proceed-unsafe.png)

**4. The login page.** We arrive at a minimal login page titled *CTFshow Admin Login*: the
username field is pre-filled with `admin`, the password field is empty, and a green **Login**
button waits for us. No password is given anywhere on the page — so the task is clear:
**find the hidden password**.

![CTFshow Admin Login page](images/06-login-page.png)

## Solution

**Step 1 — Open DevTools.** Since we only have one page and the password must live somewhere
client-side, the first reflex should be: *inspect the page source*. On Windows: press `F12`
(or right-click → Inspect) to open the browser's developer tools.

![Opening DevTools with F12](images/07-devtools-search.png)

**Step 2 — Search the DOM.** In the Elements panel, press `Ctrl+F` to open the search bar and
search for `password` (you can also search for `base64`, since the challenge name told us the
key info). Searching is far faster than reading the whole HTML tree by eye.

![Searching for "password" in the Elements panel](images/08-search-password.png)

The search returns **several matches** — and this is the trap of this challenge (see
"Pitfalls" below). Stepping through them one by one:

- Matches in the `<input>` element: `id="password"`, `name="password"`,
  `placeholder="Enter password"` — just the form field, not the answer.
- Matches inside a `<script>` tag near the bottom of the page — **this is the interesting one**:

```js
const correctPassword = "Q1RGe2Vhc3lfYmFzZTY0fQ==";
// ...
if (btoa(enteredPassword) === correctPassword) { /* login success */ }
```

![The verification script containing the Base64 value](images/09-script-base64.png)

The page verifies the password purely client-side: it takes what you type, Base64-encodes it
with `btoa()`, and compares the result against `correctPassword`. So the value stored in
`correctPassword` is the password itself, Base64-encoded.

**Step 3 — Decode it.** Feeding the string `Q1RGe2Vhc3lfYmFzZTY0fQ==` into any Base64 decode
tool (e.g. a free online Base64 decoder / the command line) gives:

```text
CTF{easy_base64}
```

The "password" *is* the flag.

![Decoding the Base64 value](images/10-base64-decode.png)

**Step 4 — Submit.** Paste the flag into the answer field on the challenge page and click
Submit. (Careful: no leading/trailing spaces — a stray space or garbled character makes the
submission fail even though the flag is right.)

![Submitting the flag](images/11-submit-flag.png)

Solved. ✔

![Challenge solved](images/12-solved.png)

## Pitfalls I fell into

Documented so other beginners don't repeat them (I certainly did):

1. **I decoded the first Base64-looking string I saw.** The page contains *multiple*
   Base64-looking strings. Several of them are inline icon/image data (image data URIs in the
   DOM, inside `<div>` structures). Decoding those just produces image junk — no flag, no info.
2. **Check *where* a string lives before decoding it.** Look at the surrounding structure:
   a base64 blob inside an icon `<div>` is decoration; a string assigned to a variable named
   `correctPassword` inside `<script>` is the real deal. Context beats content.
3. **Tip for similar challenges:** for client-side challenges like this, the flag is very often
   hidden inside a `<script>` block — make that a priority target when scanning source code.

## Lessons learned

- **F12 / view-source is the first reflex** for any "find the hidden X on this page" challenge.
- **Ctrl+F in the Elements panel** beats manual reading of HTML.
- **Base64 is everywhere in web pages** — icon data, image URIs, and occasionally secrets.
  Recognizing what *kind* of Base64 you found matters more than decoding it.
- **Client-side password checks are not security** — anything the browser can verify locally
  can be read locally. Real authentication must happen server-side. (A good reminder for when
  I eventually write my own login forms.)
- `btoa()` / `atob()` are the JavaScript Base64 encode/decode functions — now I know what they
  look like in source code.

## References

- [Base64 — Wikipedia](https://en.wikipedia.org/wiki/Base64)
- [ctf.show](https://ctf.show)
