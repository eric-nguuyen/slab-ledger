# Setup handoff: how Slab Ledger is built, hosted and connected to the cloud

This document is for building a new app (the PSA slab cert scanner) **the same way Slab Ledger is built**. It covers the setup only, not Slab Ledger's features: hosting, the Firebase cloud backend, where data is saved, sign-in, offline use, updates and the working routine.

Give this file to Claude at the start of the new project. Claude can also copy it into the new repo as the first draft of that repo's `CLAUDE.md`.

---

## 1. The setup at a glance

| Piece | What Slab Ledger uses | Cost |
|---|---|---|
| App code | One file, `index.html` (HTML, CSS and JavaScript together). No build step, no frameworks, no `package.json`. | Free |
| Hosting | GitHub Pages, from a **public** GitHub repo, `main` branch, root folder | Free |
| Installing on the phone | Safari → Share → **Add to Home Screen**. Opens full screen like a native app. | Free |
| Sign-in | Firebase Authentication, **email + password** | Free |
| Cloud database | Firebase **Cloud Firestore**, live sync and offline support | Free (Spark plan) |
| Photos | Stored *inside* Firestore as small compressed images, because Firebase Storage needs the paid plan | Free |
| Libraries | Loaded from CDNs with exact versions (gstatic for Firebase, unpkg for the barcode reader) | Free |
| Updates | The app checks its own version on open and reloads itself when a newer one is live | Free |

**Rule that applies to everything:** Eric does not want anything that costs money. Stay on the free **Spark** plan, never put a card on file, and never suggest the paid (Blaze) plan. If a feature would need the paid plan, find a free workaround (like photos in Firestore below) or say it can't be done for free.

---

## 2. Hosting: GitHub Pages

**How it's set up**
1. A **public** GitHub repo (free GitHub Pages needs a public repo). Slab Ledger's is `eric-nguuyen/slab-ledger`.
2. Repo **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, Folder = `/ (root)`.
3. The site is then live at `https://<github-username>.github.io/<repo-name>/`, e.g. `https://eric-nguuyen.github.io/slab-ledger/`.

**How it behaves**
- A push to `main` goes live in about a minute.
- GitHub Pages lets phones keep a cached copy for about **10 minutes**. That's why the app has its own update check (section 7).
- Because the repo is public, never commit real secrets (passwords, private keys, paid-API keys). The Firebase web config **is fine to commit**: it's designed to be public, and the security rules (section 4) are what protect the data.

**Files in the repo root**
- `index.html`: the whole app.
- `icon.png`: home-screen icon, **180×180 PNG**.
- `CLAUDE.md`: project notes Claude reads at the start of every session (section 9).

---

## 3. Making it a home-screen app on iPhone

These tags in `<head>` make "Add to Home Screen" open the app full screen with its own icon and name:

```html
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="App Name">
<meta name="theme-color" content="#c4122f">
<link rel="apple-touch-icon" href="icon.png">
<link rel="icon" href="icon.png">
<title>App Name</title>
```

- `viewport-fit=cover` + `black-translucent` lets the page draw behind the notch and status bar. Then pad the layout with the safe-area insets so nothing sits under them:
  `padding-top: env(safe-area-inset-top)`, `padding-bottom: env(safe-area-inset-bottom)`, and `max(16px, env(safe-area-inset-left/right))` on the sides.
- No service worker and no web manifest are used. The home-screen install plus Firestore's offline cache has been enough.

---

## 4. Firebase: the cloud backend

### 4a. Creating the project (Firebase console, console.firebase.google.com)
1. **Add project**. Give it a name (Slab Ledger's project ID is `slab-ledger`). Google Analytics can be turned off. It starts on the free **Spark** plan; leave it there.
2. **Register a web app**: Project overview → the `</>` (Web) icon → give it a nickname. *Don't* tick Firebase Hosting (GitHub Pages does the hosting). Firebase shows a `firebaseConfig` block; copy it into `index.html`.
3. **Authentication** → Get started → **Sign-in method** → enable **Email/Password** (only the first toggle; "Email link" stays off).
4. **Authentication → Settings → Authorized domains** → **Add domain** → `eric-nguuyen.github.io`. Without this, sign-in from the live site is refused. (`localhost` is there by default.)
5. **Firestore Database** → Create database → **production mode** → choose a location close to you (it can't be changed later) → Enable.
6. **Firestore → Rules**: replace the rules with the block below and **Publish**.

### 4b. Security rules (set in the console, not stored in the repo)

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

This one rule is the whole security model: **a signed-in user can read and write only what's under their own `users/{their uid}/` folder**, and nothing else. Anyone with the link can make an account (Eric shares the link with friends), and each account sees only its own data.

### 4c. Loading Firebase in the page

Firebase **10.12.2 "compat"** builds, loaded with plain `<script>` tags. The compat builds work without a bundler or ES modules, so the app stays one file:

```html
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-auth-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore-compat.js"></script>
<script>
const firebaseConfig = {           // paste the block from step 2 (this is safe to be public)
  apiKey: "…",
  authDomain: "<project-id>.firebaseapp.com",
  projectId: "<project-id>",
  storageBucket: "<project-id>.firebasestorage.app",
  messagingSenderId: "…",
  appId: "…"
};
firebase.initializeApp(firebaseConfig);
const auth = firebase.auth();
const fs   = firebase.firestore();
fs.enablePersistence({ synchronizeTabs: true }).catch(() => {});   // offline cache, see 4e
</script>
```

Always pin exact versions in CDN URLs. Never use "latest".

### 4d. Where the data is saved (Firestore layout)

Everything for a user lives under their own folder, `users/{uid}/…`:

```
users/{uid}/
  purchases/{autoId}        one document per logged item
  photos/{purchaseId}       one compressed photo per item (only when there is one)
  payouts/{YYYY-MM-DD}      one document per day, keyed by the date
  meta/cash                 single settings-style documents live under "meta"
  meta/settings
```

The patterns behind this, worth copying:
- **Per-user folder**: every path starts with `users/{uid}`, which is what makes the one security rule work.
- **Collections of records** use auto IDs (`collection.doc()` / `.add()`).
- **One document per day** uses the date string as its ID (`2026-12-04`), so it's easy to read or overwrite a day directly.
- **Single documents** (settings, a running balance) go under `meta/{name}`.
- **Money is stored as whole cents** (integers), never decimals. Format only when displaying.
- **Times**: `ts` = milliseconds timestamp (`Date.now()`), plus `day` = the *local* date as `YYYY-MM-DD`, used for all per-day grouping (avoids time-zone surprises).
- **Optional fields are left out** when empty, rather than stored as null.

### 4e. How the app talks to Firestore (live sync + offline)

- **Live listeners**: when a user signs in, the app opens `onSnapshot` listeners on their collections. Any change, from this phone or another device, comes in instantly and the screen redraws. There is no "refresh" button and no manual sync.
- **Offline**: `enablePersistence` keeps a copy on the phone. Writes made with no signal are saved locally right away and sent to the cloud when the connection returns. Slab Ledger shows a small status line from the snapshot metadata: `hasPendingWrites` → "Saving…", `fromCache` → "Offline · saved on phone", otherwise "Synced".
- **Optimistic updates**: the app updates its own copy and redraws immediately, then writes to Firestore in the background. Failed writes show a short message saying what to do.
- **Batched writes** (`fs.batch()`) are used when several documents must change together (e.g. a record and its photo), and for bulk deletes (at most 500 operations per batch; Slab Ledger uses chunks of 200).
- **On sign-out**, every listener is unsubscribed and in-memory data is cleared before showing the sign-in screen.

### 4f. Photos without the paid plan

Firebase Storage needs the paid plan, so photos go in Firestore instead:
- On the phone, the photo is drawn onto a `<canvas>`, resized to **max 1000px on the long side**, and saved as a **JPEG data URL**. The quality steps down until it's about **100–150 KB**. (Firestore's hard limit is 1 MB per document.)
- Each photo is its **own document** (`photos/{recordId}` = `{data, bytes, ts}`), separate from the record. Lists stay fast because photos load **only when that record is opened**.
- The record keeps small `photo: true, photoBytes, photoTs` fields so the app can total storage use without downloading photos.
- The app shows usage against the free **1 GB**, has "Clear all photos" (with an on-page confirmation), and an optional auto-clear after 7/14/30 days.

### 4g. Free-tier limits to stay inside (Spark plan, Firestore)
- **1 GB** stored in total.
- **50,000 document reads/day**, **20,000 writes/day**, **20,000 deletes/day** (reset daily).
- A live listener costs one read per document when it first loads, then one read per changed document. Keep listeners to what's on screen and load heavy things (photos) on demand.
- Email/password Authentication is free.

---

## 5. Sign-in (Firebase Authentication)

- **Email + password only.** Google sign-in was tried and avoided: its pop-up/redirect flow is unreliable inside iPhone home-screen apps.
- The sign-in screen has: **Sign in**, a toggle to **Create account**, **Forgot password** (sends a reset email with `sendPasswordResetEmail`), and **Sign out** elsewhere in the app.
- Everything hangs off one listener:

```js
auth.onAuthStateChanged(user => {
  // 1. stop any old Firestore listeners, clear in-memory data
  if (!user) { /* show sign-in screen */ return; }
  // 2. show the app, then start listeners on users/{user.uid}/...
  const base = fs.collection("users").doc(user.uid);
  // e.g. base.collection("scans").orderBy("ts","desc").onSnapshot(...)
});
```

- Firebase keeps the user signed in on the phone between launches, so they sign in once.
- Error codes are turned into plain sentences that say what to do next, for example:
  - `invalid-credential` / `wrong-password` / `user-not-found` → "Email or password is wrong. Check both, or create an account if you're new."
  - `email-already-in-use` → "An account already exists for that email. Tap Sign in instead."
  - `weak-password` → "Use a password with at least 6 characters."
  - `operation-not-allowed` → Email/Password isn't enabled in the console (step 4a-3).
  - `network-request-failed` → "No connection. Check your signal and try again."
  - `too-many-requests` → "Too many tries. Wait a minute, then try again."

---

## 6. What's saved on the phone only (not in the cloud)

- **localStorage**: small display preferences that should survive closing the app (e.g. a collapsed panel stays collapsed).
- **sessionStorage**: things that should reset when the app is fully closed (e.g. last open tab, a one-time update flag).
- Every read and write is wrapped in `try/catch`, since storage can be blocked, and the app works without it.
- Real data never goes in browser storage; it goes in Firestore.

**Backups:** History has **Export CSV** and **Import CSV**. Export uses the iPhone share sheet (`navigator.share` with a CSV file, falling back to a download), so the file can go to Files, Mail, etc.

---

## 7. Automatic updates (getting phones onto the newest version)

Home-screen apps and GitHub Pages caching mean a phone can keep running an old copy. The fix:

```js
const APP_VERSION = "1.0";               // bump on every change you ship
document.getElementById("verLabel").textContent = "App version " + APP_VERSION;

function busy() { /* true if a scanner, sheet or form with unsaved text is open */ }

async function checkForUpdate() {
  try {
    const r = await fetch(location.pathname + "?check=" + Date.now(), { cache: "no-store" });
    if (!r.ok) return;
    const m = (await r.text()).match(/const APP_VERSION="([^"]+)"/);
    if (!m || m[1] === APP_VERSION) return;
    if (busy()) return;                                   // never interrupt the user
    const key = "updTried:" + m[1];                       // only try once per version, avoids reload loops
    try { if (sessionStorage.getItem(key)) return; sessionStorage.setItem(key, "1"); } catch (_) {}
    location.replace(location.pathname + "?v=" + encodeURIComponent(m[1]));
  } catch (_) {}
}
checkForUpdate();
document.addEventListener("visibilitychange", () => { if (!document.hidden) checkForUpdate(); });
```

- It runs on open and every time the app comes back to the foreground.
- It fetches the live page with the cache bypassed, reads its version, and reloads only if it's different **and** nothing is in progress.
- The version is shown at the bottom of a settings-type screen, so Eric can confirm which version he's on.
- Write the declaration exactly as `const APP_VERSION="x.y"` (no spaces) so the regex matches.

---

## 8. Look and feel conventions (shared across Eric's apps)

- Phone-first, one column, max width ~560px, system fonts, safe-area insets respected.
- Colors are CSS variables on `:root`, with a dark-mode set under `@media (prefers-color-scheme: dark)`.
- No `alert()` / `confirm()` / `prompt()`. Confirmations and errors are built into the page; quick actions show a toast with **Undo** (5 seconds).
- Copy is short and plain. Error messages say what to do next.

---

## 9. The working routine with Claude

**`CLAUDE.md` in the repo root** holds the project notes: what the app is, live URL, hosting, Firebase project, data layout, feature rules and decisions, conventions, and how to ship. Claude reads it at the start of every session, so it never has to rediscover how things work. Keep it updated when decisions change.

**Shipping a change:**
1. Edit `index.html`.
2. Bump `APP_VERSION`.
3. Check the JavaScript parses: pull out the last `<script>` block and run `node --check` on it.
4. Test it in a headless browser (Playwright) at iPhone size. Firebase can't be reached from Claude's cloud sandbox, so tests use a small **fake `firebase` object** injected before the page loads (in-memory auth that signs in a test user, plus collections with `onSnapshot`/`set`/`delete`). Then take screenshots and check the math.
5. Commit and push to `main`. It's live in about a minute.
6. Tell Eric the new version number to look for in the app.

**How Eric likes to work:**
- He tests on his iPhone from the home-screen app and reports what he sees.
- For bigger features: a short plan first, then he says "execute". Small changes: just ship them.
- Explain things plainly, without jargon. Ask when a request is genuinely unclear.

---

## 10. Checklist for the scanner app

1. Create a **public** GitHub repo (e.g. `psa-scanner`) with `index.html`, a 180×180 `icon.png` and a `CLAUDE.md`.
2. Turn on GitHub Pages (`main`, root).
3. Decide on Firebase (see below), then follow 4a: web app, Email/Password on, add `eric-nguuyen.github.io` to Authorized domains, create Firestore, publish the rules.
4. Paste the `firebaseConfig`, add the iPhone meta tags, the sign-in screen, `onAuthStateChanged`, `enablePersistence` and the update check.
5. Keep all data under `users/{uid}/…`.
6. Install from Safari → Share → Add to Home Screen, sign in, confirm the version label.

**Decision: a new Firebase project or reuse `slab-ledger`?**
- **New project (default):** fully separate. Its own free quotas, its own accounts; nothing in Slab Ledger can be affected.
- **Reuse `slab-ledger`:** same email/password accounts in both apps, and the scanner could read or write Slab Ledger's data (e.g. send a scanned cert straight into the ledger). It shares the free quotas, and the new app's data should go under its own sub-folder, e.g. `users/{uid}/scans/…`, so it never touches Slab Ledger's collections. The existing rule already covers it, and `eric-nguuyen.github.io` is already an authorized domain.

Pick "reuse" only if the two apps should share accounts or data. Otherwise start a new project.

**Barcode library already proven on PSA slabs** (in case the scanner wants the same one): `@zxing/library@0.21.3` UMD from unpkg, `https://unpkg.com/@zxing/library@0.21.3/umd/index.min.js`, with the camera opened through `navigator.mediaDevices.getUserMedia`.
