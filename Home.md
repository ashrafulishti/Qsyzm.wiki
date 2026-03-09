<html><head></head><body><h1>QSYZM — Zero Knowledge Cipher System</h1>
<hr>
<h2>Table of Contents</h2>
<ol>
<li><a href="#what-is-this">What Is This?</a></li>
<li><a href="#feature-overview">Feature Overview</a></li>
<li><a href="#project-file-structure">Project File Structure</a></li>
<li><a href="#how-it-works--technical-deep-dive">How It Works — Technical Deep Dive</a></li>
<li><a href="#environment-variables">Environment Variables</a></li>
<li><a href="#generating-secret-keys">Generating Secret Keys</a></li>
<li><a href="#running-locally">Running Locally</a></li>
<li><a href="#hosting-on-render">Hosting on Render</a></li>
<li><a href="#api-reference">API Reference</a></li>
<li><a href="#frontend-ui">Frontend UI</a></li>
<li><a href="#security-design">Security Design</a></li>
<li><a href="#rate-limiting">Rate Limiting</a></li>
<li><a href="#troubleshooting">Troubleshooting</a></li>
</ol>
<hr>
<h2>What Is This?</h2>
<p>QSYZM is a self-hosted, zero-knowledge encryption web service. It takes a plaintext message and encrypts it through two independent layers — a 3-key XOR cascade (controlled by a user-selected route) followed by AES-256-GCM (controlled by a user-supplied password). The result is a portable base64 token that can only be decrypted by someone who knows both the exact route and the exact password.</p>
<p>The server is genuinely blind. It never stores, logs, or echoes the route or password at any point. It only ever sees the final encrypted token.</p>
<p>It is designed to be hosted for free using:</p>
<ul>
<li><strong>Render</strong> — for the Python web server</li>
<li><strong>GitHub</strong> — for the source repository</li>
</ul>
<p>but you can run it locally or on any platform that supports Python.</p>
<blockquote>
<p><strong>Live demo:</strong> <a href="https://qsyzm.onrender.com">https://qsyzm.onrender.com</a></p>
<p>⚠️ The live demo is running with <strong>15 identical test keys</strong> (all set to the same value) for demonstration purposes only. This significantly weakens the XOR layer. In a real deployment, all 15 keys must be unique cryptographically random values — generated with <code>python engine.py generate-keys</code>.</p>
</blockquote>
<hr>
<h2>Feature Overview</h2>
<h3>Dual-Layer Encryption</h3>
<ul>
<li><strong>Layer 1 — XOR Cascade:</strong> The message is XOR'd sequentially through 3 keys selected by the user's route. The route is a 3-digit code (e.g. <code>325</code>) where each digit (1–5) picks one booth from each of the 3 key layers.</li>
<li><strong>Layer 2 — AES-256-GCM:</strong> The XOR output is encrypted with AES-256-GCM. The key is derived from the user's password using PBKDF2-HMAC-SHA256 at 600,000 iterations with a fresh random salt on every call.</li>
<li>Both layers must be reversed with the correct inputs to recover plaintext. Knowing the password alone is not enough — the route is also required, and vice versa.</li>
</ul>
<h3>Zero-Knowledge Design</h3>
<ul>
<li>The route is never stored, never logged, and never attached to any session or database record.</li>
<li>The password is consumed by PBKDF2 immediately and never assigned to any variable that persists beyond the request.</li>
<li>A successful decryption leaves no trace of what was decrypted or who did it (beyond the IP in the rate-limit counter).</li>
</ul>
<h3>Route System</h3>
<ul>
<li>15 secret keys are organized in a 3×5 grid: 3 layers of 5 booths each.</li>
<li>The user selects one booth per layer by clicking the grid in the UI, forming a 3-digit route.</li>
<li>There are 5³ = 125 possible routes. Combined with the password, the keyspace is very large.</li>
</ul>
<h3>Web UI</h3>
<ul>
<li>Single-page dark interface with a spy-tech aesthetic — animated scanline overlay, scrolling grid background, glitch logo effect.</li>
<li>Interactive 3×5 route grid with per-layer accent colors (cyan / green / amber).</li>
<li>Encrypt and Decrypt buttons are disabled until all three inputs (message, password, and route) are complete.</li>
<li>One-click copy for output tokens and decrypted messages.</li>
<li>Color-coded output panel: cyan for success, red for auth failure, amber for rate-limit lockout.</li>
</ul>
<h3>API</h3>
<ul>
<li>Two JSON endpoints: <code>POST /encrypt</code> and <code>POST /decrypt</code>.</li>
<li>Input validation via Pydantic — routes that don't match <code>^[1-5]{3}$</code> are rejected before the engine is touched.</li>
<li>Proper HTTP status codes: <code>200</code>, <code>400</code>, <code>429</code>, <code>500</code>.</li>
</ul>
<hr>
<h2>Project File Structure</h2>
<pre><code>qsyzm/
│
├── engine.py           # Core crypto engine (XOR cascade + AES-256-GCM)
├── main.py             # FastAPI app (endpoints, rate limiter, static serving)
├── index.html          # Single-page frontend (self-contained, no build step)
├── requirements.txt    # Python dependencies
├── render.yaml         # Render deployment config
└── .python-version     # Python version pin (3.12.8)
</code></pre>
<blockquote>
<p><code>index.html</code> must be in the <strong>same directory as <code>main.py</code></strong>. FastAPI serves it directly via <code>FileResponse</code> at the root URL <code>/</code>. There is no <code>templates/</code> folder — the entire UI is one self-contained file with embedded CSS and JavaScript.</p>
</blockquote>
<hr>
<h2>How It Works — Technical Deep Dive</h2>
<h3>The Key Grid</h3>
<p>At startup, <code>QsyzmEngine</code> loads 15 secret keys from environment variables — one per booth in the 3×5 grid. Each key is 32 bytes, stored as a 64-character hex string. The keys live only in process memory and are never written to disk or logged.</p>
<pre><code>         B-1   B-2   B-3   B-4   B-5
Layer 0 [ K0 ] [ K1 ] [ K2 ] [ K3 ] [ K4 ]
Layer 1 [ K5 ] [ K6 ] [ K7 ] [ K8 ] [ K9 ]
Layer 2 [K10 ] [K11 ] [K12 ] [K13 ] [K14 ]
</code></pre>
<p>A route of <code>325</code> maps to: Layer 0 → Booth 3 → K2, Layer 1 → Booth 2 → K6, Layer 2 → Booth 5 → K14.</p>
<h3>Encryption Pipeline</h3>
<ol>
<li>The plaintext string is UTF-8 encoded to bytes.</li>
<li>It is XOR'd with the first route-selected key (cycling the key if the message is longer than 32 bytes).</li>
<li>The result is XOR'd with the second route-selected key.</li>
<li>The result is XOR'd with the third route-selected key.</li>
<li>A random 16-byte PBKDF2 salt and a random 12-byte AES nonce are generated fresh for every encryption call.</li>
<li>The password is run through PBKDF2-HMAC-SHA256 (600,000 iterations) with the salt to produce a 256-bit AES key.</li>
<li>AES-256-GCM encrypts the XOR output, appending a 16-byte authentication tag.</li>
<li>The final blob — <code>salt (16B) + nonce (12B) + ciphertext + tag (16B)</code> — is base64 URL-safe encoded into the token string.</li>
</ol>
<h3>Decryption Pipeline</h3>
<p>Exact reverse. The AES-GCM layer authenticates the ciphertext before the XOR is reversed — if the password is wrong or the token has been tampered with, a cryptographic exception is raised immediately and no XOR work is attempted.</p>
<h3>Fail-Fast Startup</h3>
<p>If any of the 15 environment variables is missing or contains a non-hex character, <code>QsyzmEngine.__init__</code> raises <code>EnvironmentError</code>. The <code>lifespan</code> handler catches it, logs a <code>CRITICAL</code> message with the exact variable name, and calls <code>SystemExit(1)</code>. The server never accepts a single request with incomplete keys.</p>
<hr>
<h2>Environment Variables</h2>
<p>All 15 keys must be set before the app will start. There are no defaults and no fallbacks.</p>

Variable | Required | Format
-- | -- | --
QSYZM_KEY_L0_B1 | ✅ Yes | 64 hex characters (32 bytes)
QSYZM_KEY_L0_B2 | ✅ Yes | 64 hex characters (32 bytes)
QSYZM_KEY_L0_B3 | ✅ Yes | 64 hex characters (32 bytes)
QSYZM_KEY_L0_B4 | ✅ Yes | 64 hex characters (32 bytes)
QSYZM_KEY_L0_B5 | ✅ Yes | 64 hex characters (32 bytes)
QSYZM_KEY_L1_B1 | ✅ Yes | 64 hex characters (32 bytes)
QSYZM_KEY_L1_B2 | ✅ Yes | 64 hex characters (32 bytes)
QSYZM_KEY_L1_B3 | ✅ Yes | 64 hex characters (32 bytes)
QSYZM_KEY_L1_B4 | ✅ Yes | 64 hex characters (32 bytes)
QSYZM_KEY_L1_B5 | ✅ Yes | 64 hex characters (32 bytes)
QSYZM_KEY_L2_B1 | ✅ Yes | 64 hex characters (32 bytes)
QSYZM_KEY_L2_B2 | ✅ Yes | 64 hex characters (32 bytes)
QSYZM_KEY_L2_B3 | ✅ Yes | 64 hex characters (32 bytes)
QSYZM_KEY_L2_B4 | ✅ Yes | 64 hex characters (32 bytes)
QSYZM_KEY_L2_B5 | ✅ Yes | 64 hex characters (32 bytes)


<p>Only failed <code>/decrypt</code> calls count toward the limit. Successful decryptions, all <code>/encrypt</code> calls, and UI page loads are never counted.</p>
<blockquote>
<p><strong>Note:</strong> The rate limiter is in-memory per process. If you scale to multiple workers or instances, replace it with a Redis-backed store so the counter is shared across all processes.</p>
</blockquote>
<hr>
<h2>Troubleshooting</h2>
<h3><code>non-hexadecimal number found in fromhex()</code></h3>
<p>One of your key values contains a character that is not valid hex. Only <code>0–9</code> and <code>a–f</code> are valid. Letters like <code>g</code>, <code>h</code>, <code>i</code>, <code>j</code> are not hex characters. Regenerate all keys with <code>python engine.py generate-keys</code> and replace the affected variable.</p>
<h3><code>must be 64 hex chars, got 63</code> (or any number other than 64)</h3>
<p>You are one character short. This usually happens when copy-pasting trims a trailing character. Each key must be exactly 64 characters. Regenerating is safer than trying to fix by hand.</p>
<h3>App fails to start — <code>CRITICAL Key loading failed</code></h3>
<p>At least one of the 15 <code>QSYZM_KEY_*</code> environment variables is missing from your Render dashboard. The log line will name the exact variable. All 15 must be present and valid before the service will accept any connections.</p>
<h3><code>404</code> on the root URL after deploy</h3>
<p><code>index.html</code> is not in the repository root alongside <code>main.py</code>. Make sure it is committed and pushed to GitHub.</p>
<h3>Build failed — Rust/Cargo compile error on first deploy</h3>
<p>Render picked up Python 3.14+ by default. Make sure both <code>.python-version</code> (containing <code>3.12.8</code>) and <code>render.yaml</code> (<code>pythonVersion: "3.12.8"</code>) are committed to your repo root. Both files are required — the env var alone is not sufficient.</p>
<h3>Decryption returns 400 even with the correct route and password</h3>
<p>The route or password does not exactly match what was used during encryption. Both are case-sensitive and whitespace-sensitive. There is no recovery mechanism — if the route or password is lost, the token cannot be decrypted by anyone.</p>
<h3>App on Render takes 30 seconds to respond</h3>
<p>Expected behaviour on the free tier. Render spins down inactive services after 15 minutes. The first request after inactivity wakes the instance. Upgrade to a paid tier to keep it always-on.</p>
<hr>
<p><em>QSYZM — built by <a href="https://github.com/ashrafulishti">ashrafulishti</a></em></p></body></html># QSYZM — Zero Knowledge Cipher System

---

## Table of Contents

1. [[What Is This?](https://github.com/ashrafulishti/Qsyzm/wiki/Home/_edit#what-is-this)](#what-is-this)
2. [[Feature Overview](https://github.com/ashrafulishti/Qsyzm/wiki/Home/_edit#feature-overview)](#feature-overview)
3. [[Project File Structure](https://github.com/ashrafulishti/Qsyzm/wiki/Home/_edit#project-file-structure)](#project-file-structure)
4. [[How It Works — Technical Deep Dive](https://github.com/ashrafulishti/Qsyzm/wiki/Home/_edit#how-it-works--technical-deep-dive)](#how-it-works--technical-deep-dive)
5. [[Environment Variables](https://github.com/ashrafulishti/Qsyzm/wiki/Home/_edit#environment-variables)](#environment-variables)
6. [[Generating Secret Keys](https://github.com/ashrafulishti/Qsyzm/wiki/Home/_edit#generating-secret-keys)](#generating-secret-keys)
7. [[Running Locally](https://github.com/ashrafulishti/Qsyzm/wiki/Home/_edit#running-locally)](#running-locally)
8. [[Hosting on Render](https://github.com/ashrafulishti/Qsyzm/wiki/Home/_edit#hosting-on-render)](#hosting-on-render)
9. [[API Reference](https://github.com/ashrafulishti/Qsyzm/wiki/Home/_edit#api-reference)](#api-reference)
10. [[Frontend UI](https://github.com/ashrafulishti/Qsyzm/wiki/Home/_edit#frontend-ui)](#frontend-ui)
11. [[Security Design](https://github.com/ashrafulishti/Qsyzm/wiki/Home/_edit#security-design)](#security-design)
12. [[Rate Limiting](https://github.com/ashrafulishti/Qsyzm/wiki/Home/_edit#rate-limiting)](#rate-limiting)
13. [[Troubleshooting](https://github.com/ashrafulishti/Qsyzm/wiki/Home/_edit#troubleshooting)](#troubleshooting)

---

## What Is This?

QSYZM is a self-hosted, zero-knowledge encryption web service. It takes a plaintext message and encrypts it through two independent layers — a 3-key XOR cascade (controlled by a user-selected route) followed by AES-256-GCM (controlled by a user-supplied password). The result is a portable base64 token that can only be decrypted by someone who knows both the exact route and the exact password.

The server is genuinely blind. It never stores, logs, or echoes the route or password at any point. It only ever sees the final encrypted token.

It is designed to be hosted for free using:
- **Render** — for the Python web server
- **GitHub** — for the source repository

but you can run it locally or on any platform that supports Python.

> **Live demo:** [https://qsyzm.onrender.com/](https://qsyzm.onrender.com)
>
> ⚠️ The live demo is running with **15 identical test keys** (all set to the same value) for demonstration purposes only. This significantly weakens the XOR layer. In a real deployment, all 15 keys must be unique cryptographically random values — generated with `python engine.py generate-keys`.

---

## Feature Overview

### Dual-Layer Encryption
- **Layer 1 — XOR Cascade:** The message is XOR'd sequentially through 3 keys selected by the user's route. The route is a 3-digit code (e.g. `325`) where each digit (1–5) picks one booth from each of the 3 key layers.
- **Layer 2 — AES-256-GCM:** The XOR output is encrypted with AES-256-GCM. The key is derived from the user's password using PBKDF2-HMAC-SHA256 at 600,000 iterations with a fresh random salt on every call.
- Both layers must be reversed with the correct inputs to recover plaintext. Knowing the password alone is not enough — the route is also required, and vice versa.

### Zero-Knowledge Design
- The route is never stored, never logged, and never attached to any session or database record.
- The password is consumed by PBKDF2 immediately and never assigned to any variable that persists beyond the request.
- A successful decryption leaves no trace of what was decrypted or who did it (beyond the IP in the rate-limit counter).

### Route System
- 15 secret keys are organized in a 3×5 grid: 3 layers of 5 booths each.
- The user selects one booth per layer by clicking the grid in the UI, forming a 3-digit route.
- There are 5³ = 125 possible routes. Combined with the password, the keyspace is very large.

### Web UI
- Single-page dark interface with a spy-tech aesthetic — animated scanline overlay, scrolling grid background, glitch logo effect.
- Interactive 3×5 route grid with per-layer accent colors (cyan / green / amber).
- Encrypt and Decrypt buttons are disabled until all three inputs (message, password, and route) are complete.
- One-click copy for output tokens and decrypted messages.
- Color-coded output panel: cyan for success, red for auth failure, amber for rate-limit lockout.

### API
- Two JSON endpoints: `POST /encrypt` and `POST /decrypt`.
- Input validation via Pydantic — routes that don't match `^[1-5]{3}$` are rejected before the engine is touched.
- Proper HTTP status codes: `200`, `400`, `429`, `500`.

---

## Project File Structure

```
qsyzm/
│
├── engine.py           # Core crypto engine (XOR cascade + AES-256-GCM)
├── main.py             # FastAPI app (endpoints, rate limiter, static serving)
├── index.html          # Single-page frontend (self-contained, no build step)
├── requirements.txt    # Python dependencies
├── render.yaml         # Render deployment config
└── .python-version     # Python version pin (3.12.8)
```

> `index.html` must be in the **same directory as `main.py`**. FastAPI serves it directly via `FileResponse` at the root URL `/`. There is no `templates/` folder — the entire UI is one self-contained file with embedded CSS and JavaScript.

---

## How It Works — Technical Deep Dive

### The Key Grid

At startup, `QsyzmEngine` loads 15 secret keys from environment variables — one per booth in the 3×5 grid. Each key is 32 bytes, stored as a 64-character hex string. The keys live only in process memory and are never written to disk or logged.

```
         B-1   B-2   B-3   B-4   B-5
Layer 0 [ K0 ] [ K1 ] [ K2 ] [ K3 ] [ K4 ]
Layer 1 [ K5 ] [ K6 ] [ K7 ] [ K8 ] [ K9 ]
Layer 2 [K10 ] [K11 ] [K12 ] [K13 ] [K14 ]
```

A route of `325` maps to: Layer 0 → Booth 3 → K2, Layer 1 → Booth 2 → K6, Layer 2 → Booth 5 → K14.

### Encryption Pipeline

1. The plaintext string is UTF-8 encoded to bytes.
2. It is XOR'd with the first route-selected key (cycling the key if the message is longer than 32 bytes).
3. The result is XOR'd with the second route-selected key.
4. The result is XOR'd with the third route-selected key.
5. A random 16-byte PBKDF2 salt and a random 12-byte AES nonce are generated fresh for every encryption call.
6. The password is run through PBKDF2-HMAC-SHA256 (600,000 iterations) with the salt to produce a 256-bit AES key.
7. AES-256-GCM encrypts the XOR output, appending a 16-byte authentication tag.
8. The final blob — `salt (16B) + nonce (12B) + ciphertext + tag (16B)` — is base64 URL-safe encoded into the token string.

### Decryption Pipeline

Exact reverse. The AES-GCM layer authenticates the ciphertext before the XOR is reversed — if the password is wrong or the token has been tampered with, a cryptographic exception is raised immediately and no XOR work is attempted.

### Fail-Fast Startup

If any of the 15 environment variables is missing or contains a non-hex character, `QsyzmEngine.__init__` raises `EnvironmentError`. The `lifespan` handler catches it, logs a `CRITICAL` message with the exact variable name, and calls `SystemExit(1)`. The server never accepts a single request with incomplete keys.

---

## Environment Variables

All 15 keys must be set before the app will start. There are no defaults and no fallbacks.

| Variable | Required | Format |
|---|---|---|
| `QSYZM_KEY_L0_B1` | ✅ Yes | 64 hex characters (32 bytes) |
| `QSYZM_KEY_L0_B2` | ✅ Yes | 64 hex characters (32 bytes) |
| `QSYZM_KEY_L0_B3` | ✅ Yes | 64 hex characters (32 bytes) |
| `QSYZM_KEY_L0_B4` | ✅ Yes | 64 hex characters (32 bytes) |
| `QSYZM_KEY_L0_B5` | ✅ Yes | 64 hex characters (32 bytes) |
| `QSYZM_KEY_L1_B1` | ✅ Yes | 64 hex characters (32 bytes) |
| `QSYZM_KEY_L1_B2` | ✅ Yes | 64 hex characters (32 bytes) |
| `QSYZM_KEY_L1_B3` | ✅ Yes | 64 hex characters (32 bytes) |
| `QSYZM_KEY_L1_B4` | ✅ Yes | 64 hex characters (32 bytes) |
| `QSYZM_KEY_L1_B5` | ✅ Yes | 64 hex characters (32 bytes) |
| `QSYZM_KEY_L2_B1` | ✅ Yes | 64 hex characters (32 bytes) |
| `QSYZM_KEY_L2_B2` | ✅ Yes | 64 hex characters (32 bytes) |
| `QSYZM_KEY_L2_B3` | ✅ Yes | 64 hex characters (32 bytes) |
| `QSYZM_KEY_L2_B4` | ✅ Yes | 64 hex characters (32 bytes) |
| `QSYZM_KEY_L2_B5` | ✅ Yes | 64 hex characters (32 bytes) |

**Key format rules — all three must be true or startup fails:**
- Exactly 64 characters long
- Only characters `0–9` and `a–f` (lowercase hex)
- No spaces, no quotes, no `0x` prefix, no newlines

Create a `.env` file for local development and add it to `.gitignore`. On Render, paste each value directly into the Environment tab.

---

## Generating Secret Keys

Run this once in your project folder:

```bash
python engine.py generate-keys
```

This outputs all 15 keys in `KEY=value` format. Copy the value **after the `=` sign only** into each environment variable field. Do not include the variable name or the `=` character.

> ⚠️ Do this **once only**. If you regenerate keys, every token ever encrypted with the old keys becomes permanently unrecoverable. Store the output in a secrets manager or your hosting platform's secure environment variable store — never in your Git repository.

---

## Running Locally

### Prerequisites
- Python 3.12+
- pip

### Steps

**1. Clone the repository**
```bash
git clone https://github.com/ashrafulishti/Qsyzm.git
cd Qsyzm
```

**2. Install dependencies**
```bash
pip install -r requirements.txt
```

**3. Generate keys and create a `.env` file**
```bash
python engine.py generate-keys > .env
```

**4. Start the server**
```bash
uvicorn main:app --reload --port 8000
```

**5. Open in browser**

- UI → `http://localhost:8000`
- Interactive API docs → `http://localhost:8000/docs`

---

## Hosting on Render

### Steps

**1. Push all files to GitHub**

Make sure your repository contains:
- `engine.py`
- `main.py`
- `index.html`
- `requirements.txt`
- `render.yaml`
- `.python-version`

Do **not** commit `.env` or any file containing your actual key values.

**2. Create a Render account and connect your repo**

Go to [[render.com](https://render.com/)](https://render.com) → New → Web Service → connect your GitHub repository. Render will auto-detect `render.yaml` and fill in the build and start commands automatically.

**3. Add all 15 keys in the Environment tab**

Dashboard → Your Service → Environment → Add Environment Variable.

Add each key one by one. Paste only the 64-character hex value — no variable name, no `=`, no surrounding quotes.

**4. Deploy**

Click Manual Deploy → Deploy latest commit. If any key is missing or malformed, the deploy will fail with a `CRITICAL` log line telling you exactly which variable is the problem.

Your service will be live at `https://your-service-name.onrender.com`.

> **Note:** On Render's free tier the service sleeps after 15 minutes of inactivity. The first request after sleep takes ~30 seconds to respond while the instance wakes up. This is normal.

---

## API Reference

### `POST /encrypt`

Encrypts a plaintext message and returns a base64 token.

**Request body (JSON):**

| Field | Type | Rules |
|---|---|---|
| `message` | string | 1–65,536 characters |
| `route` | string | Exactly 3 digits, each between `1` and `5` (e.g. `"325"`) |
| `password` | string | 1–1,024 characters |

**Responses:**

| Code | Meaning |
|---|---|
| `200` | Success — body contains `{ "token": "..." }` |
| `400` | Invalid route format or malformed request body |
| `500` | Unexpected server error |

---

### `POST /decrypt`

Decrypts a token back to the original plaintext.

**Request body (JSON):**

| Field | Type | Rules |
|---|---|---|
| `token` | string | Base64 string returned by `/encrypt` |
| `route` | string | Must exactly match the route used during encryption |
| `password` | string | Must exactly match the password used during encryption |

**Responses:**

| Code | Meaning |
|---|---|
| `200` | Success — body contains `{ "message": "..." }` |
| `400` | Wrong route, wrong password, tampered token, or malformed request |
| `429` | Too many failed attempts — client IP is temporarily locked out |
| `500` | Unexpected server error |

---

### `GET /health`

Returns `{ "status": "ok" }`. Used by Render's uptime health check probe.

---

### `GET /`

Serves `index.html` — the single-page frontend UI.

---

## Frontend UI

The entire frontend is one self-contained `index.html` file. No framework, no build step, no external dependencies except Google Fonts.

### Route Grid

The 3×5 grid of buttons is the core interaction. Each row is a layer (Layer 0, Layer 1, Layer 2). The user must click exactly one button per row. The active route updates live at the top of the grid as a 3-digit code and shows `ROUTE LOCKED` when all three layers are selected.

Each layer row has a distinct accent color so selections are visually unambiguous:
- Layer 0 — cyan
- Layer 1 — green
- Layer 2 — amber

### Output Area

The output panel appears after any operation. It is color-coded by result:
- **Cyan border** — successful encryption or decryption
- **Red border** — wrong route, wrong password, or corrupted token
- **Amber border** — rate-limit lockout (too many failed decrypt attempts)

Successful outputs include a **copy** button that copies the token or plaintext to the clipboard and briefly shows **copied** as confirmation.

---

## Security Design

| Property | How it's enforced |
|---|---|
| Route never stored | Used only inside the engine method call, never assigned to the instance or any log line |
| Password never stored | Consumed by PBKDF2 immediately; never appears in any log, session, or response |
| Keys in memory only | Loaded from env vars at startup; never written to disk or logged |
| AES-GCM authentication | Any bit-flip in the token or wrong password raises a cryptographic exception — no silent bad output |
| Vague error messages | Auth failures return `"Decryption failed. Check your route, password, and token."` — no hint about which factor was wrong, which prevents oracle attacks |
| Fail-fast startup | Missing or malformed keys cause `SystemExit(1)` before any request is accepted |
| Rate limiting on failures only | Only failed decryption attempts count — legitimate users cannot be DoS'd by an attacker triggering the limit on their own IP |
| Reverse-proxy IP resolution | Client IP is read from `X-Forwarded-For` so the rate limiter works correctly behind Render's reverse proxy |

### What the server does NOT know

- The plaintext content of any message
- Which route a user selected for any operation
- What any user's password is
- Whether two tokens were encrypted with the same route or password

### What the server DOES know

- The 15 XOR keys (loaded from env — these are the server-side shared secret)
- The encrypted tokens it returns to clients
- Client IP addresses (held in memory only, used only for rate limiting)

---

## Rate Limiting

Failed decryption attempts are tracked per client IP address, held entirely in memory.

| Parameter | Value |
|---|---|
| Maximum consecutive failures before lockout | 10 |
| Lockout duration | 10 minutes |
| Reset condition | A successful decryption resets the failure counter to zero |
| HTTP response during lockout | `429 Too Many Requests` with a `Retry-After` header |
| Lockout message | Tells the user exactly how many minutes and seconds remain |

Only failed `/decrypt` calls count toward the limit. Successful decryptions, all `/encrypt` calls, and UI page loads are never counted.

> **Note:** The rate limiter is in-memory per process. If you scale to multiple workers or instances, replace it with a Redis-backed store so the counter is shared across all processes.

---

## Troubleshooting

### `non-hexadecimal number found in fromhex()`
One of your key values contains a character that is not valid hex. Only `0–9` and `a–f` are valid. Letters like `g`, `h`, `i`, `j` are not hex characters. Regenerate all keys with `python engine.py generate-keys` and replace the affected variable.

### `must be 64 hex chars, got 63` (or any number other than 64)
You are one character short. This usually happens when copy-pasting trims a trailing character. Each key must be exactly 64 characters. Regenerating is safer than trying to fix by hand.

### App fails to start — `CRITICAL Key loading failed`
At least one of the 15 `QSYZM_KEY_*` environment variables is missing from your Render dashboard. The log line will name the exact variable. All 15 must be present and valid before the service will accept any connections.

### `404` on the root URL after deploy
`index.html` is not in the repository root alongside `main.py`. Make sure it is committed and pushed to GitHub.

### Build failed — Rust/Cargo compile error on first deploy
Render picked up Python 3.14+ by default. Make sure both `.python-version` (containing `3.12.8`) and `render.yaml` (`pythonVersion: "3.12.8"`) are committed to your repo root. Both files are required — the env var alone is not sufficient.

### Decryption returns 400 even with the correct route and password
The route or password does not exactly match what was used during encryption. Both are case-sensitive and whitespace-sensitive. There is no recovery mechanism — if the route or password is lost, the token cannot be decrypted by anyone.

### App on Render takes 30 seconds to respond
Expected behaviour on the free tier. Render spins down inactive services after 15 minutes. The first request after inactivity wakes the instance. Upgrade to a paid tier to keep it always-on.

---

*QSYZM — built by [[ashrafulishti](https://github.com/ashrafulishti)](https://github.com/ashrafulishti)*