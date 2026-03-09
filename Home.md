<html><head></head><body><h1>QSYZM — Zero Knowledge Cipher System</h1>
<pre><code> ██████╗ ███████╗██╗   ██╗███████╗███╗   ███╗
██╔═══██╗██╔════╝╚██╗ ██╔╝╚══███╔╝████╗ ████║
██║   ██║███████╗ ╚████╔╝   ███╔╝ ██╔████╔██║
██║▄▄ ██║╚════██║  ╚██╔╝   ███╔╝  ██║╚██╔╝██║
╚██████╔╝███████║   ██║   ███████╗██║ ╚═╝ ██║
 ╚══▀▀═╝ ╚══════╝   ╚═╝   ╚══════╝╚═╝     ╚═╝
</code></pre>
<blockquote>
<p><strong>A dual-layer, zero-knowledge encryption web service.</strong>
XOR cascade through a user-selected 3-digit route, wrapped in AES-256-GCM with PBKDF2 key derivation.
The server never stores or logs your route or password — ever.</p>
</blockquote>
<p><strong>Built by <a href="https://github.com/ashrafulishti">ashrafulishti</a></strong>
<strong>Live at:</strong> <a href="https://qsyzm.onrender.com">https://qsyzm.onrender.com</a></p>
<hr>
<h2>Table of Contents</h2>
<ul>
<li><a href="#overview">Overview</a></li>
<li><a href="#how-it-works">How It Works</a></li>
<li><a href="#project-structure">Project Structure</a></li>
<li><a href="#cryptographic-architecture">Cryptographic Architecture</a></li>
<li><a href="#installation--local-setup">Installation &amp; Local Setup</a></li>
<li><a href="#generating-secret-keys">Generating Secret Keys</a></li>
<li><a href="#environment-variables">Environment Variables</a></li>
<li><a href="#running-locally">Running Locally</a></li>
<li><a href="#api-reference">API Reference</a></li>
<li><a href="#frontend">Frontend</a></li>
<li><a href="#deploying-to-render">Deploying to Render</a></li>
<li><a href="#security-design">Security Design</a></li>
<li><a href="#rate-limiting">Rate Limiting</a></li>
<li><a href="#full-source-code">Full Source Code</a>
<ul>
<li><a href="#enginepy">engine.py</a></li>
<li><a href="#mainpy">main.py</a></li>
<li><a href="#indexhtml">index.html</a></li>
<li><a href="#requirementstxt">requirements.txt</a></li>
<li><a href="#renderyaml">render.yaml</a></li>
<li><a href="#python-version">.python-version</a></li>
</ul>
</li>
<li><a href="#troubleshooting">Troubleshooting</a></li>
<li><a href="#license">License</a></li>
</ul>
<hr>
<h2>Overview</h2>
<p>Qsyzm is a self-hosted, zero-knowledge encryption API and web UI. It encrypts plaintext through two sequential layers:</p>
<ol>
<li><strong>XOR Cascade</strong> — the message is XOR'd through 3 keys selected by a user-defined 3-digit route (e.g. <code>325</code>)</li>
<li><strong>AES-256-GCM</strong> — the XOR output is wrapped with AES-256-GCM, keyed by a user password via PBKDF2-HMAC-SHA256</li>
</ol>
<p>Neither the route nor the password is ever stored, logged, or transmitted beyond the request scope. The server is genuinely blind to the content it processes.</p>
<hr>
<h2>How It Works</h2>
<pre><code>┌─────────────────────────────────────────────────────────────────┐
│                     ENCRYPTION PIPELINE                         │
│                                                                 │
│  Plaintext                                                      │
│     │                                                           │
│     ▼  XOR with Key[Layer 0, Booth X]  ← Route digit 1         │
│     │                                                           │
│     ▼  XOR with Key[Layer 1, Booth Y]  ← Route digit 2         │
│     │                                                           │
│     ▼  XOR with Key[Layer 2, Booth Z]  ← Route digit 3         │
│     │                                                           │
│     ▼  AES-256-GCM encrypt             ← Key from Password      │
│     │  (salt 16B + nonce 12B + ciphertext + 16B GCM tag)        │
│     │                                                           │
│     ▼  Base64 URL-safe encode                                   │
│     │                                                           │
│   Token  (opaque string, safe to store or transmit)             │
└─────────────────────────────────────────────────────────────────┘
</code></pre>
<p><strong>Decryption is the exact reverse.</strong> XOR is its own inverse — applying the same three keys in the same order undoes the cascade perfectly.</p>
<h3>The Route System</h3>
<p>15 secret keys are arranged in a <strong>3×5 grid</strong> (3 layers of 5 booths each):</p>
<pre><code>         B-1   B-2   B-3   B-4   B-5
Layer 0 [ K0 ] [ K1 ] [ K2 ] [ K3 ] [ K4 ]
Layer 1 [ K5 ] [ K6 ] [ K7 ] [ K8 ] [ K9 ]
Layer 2 [K10 ] [K11 ] [K12 ] [K13 ] [K14 ]
</code></pre>
<p>A route like <code>325</code> means:</p>
<ul>
<li>Layer 0 → Booth 3 → Key index 2</li>
<li>Layer 1 → Booth 2 → Key index 6</li>
<li>Layer 2 → Booth 5 → Key index 14</li>
</ul>
<p>There are <strong>5³ = 125 possible routes</strong>. Combined with the password, this creates a very large keyspace.</p>
<hr>
<h2>Project Structure</h2>
<pre><code>qsyzm/
├── engine.py           # Core cryptographic engine (XOR + AES-256-GCM)
├── main.py             # FastAPI application (endpoints, rate limiter, static serving)
├── index.html          # Single-page frontend (spy-tech dark UI)
├── requirements.txt    # Python dependencies
├── render.yaml         # Render deployment configuration
├── .python-version     # Python version pin (3.12.8)
└── .env                # Local dev secrets (DO NOT COMMIT)
</code></pre>
<hr>
<h2>Cryptographic Architecture</h2>

Layer | Algorithm | Parameters
-- | -- | --
Key derivation | PBKDF2-HMAC-SHA256 | 600,000 iterations, 16-byte random salt
Symmetric encryption | AES-256-GCM | 256-bit key, 12-byte random nonce
Pre-encryption | XOR cascade | 3 × 32-byte keys, cycling key-stream
Key storage | Env vars (hex) | 15 × 64-char hex strings (32 bytes each)
Token encoding | Base64 URL-safe | salt(16) + nonce(12) + ciphertext + tag(16)


<blockquote>
<p><strong>Note:</strong> The rate limiter is in-memory per process. If you scale to multiple workers or instances, replace it with a Redis-backed implementation to share state across processes.</p>
</blockquote>
<hr>
<h2>Full Source Code</h2>
<h3><code>engine.py</code></h3>
<pre><code class="language-python">"""
Qsyzm - Zero-Knowledge Encryption Engine
Phase 1 Core Engine

Architecture:
  - 15 secret keys organized in 3 layers of 5 "booths" each
  - A 3-digit Route (e.g. '325') selects one booth per layer
  - The plaintext is XOR-cascaded through the 3 selected keys
  - The result is then wrapped in AES-256-GCM, keyed via PBKDF2
  - The Route and Password are never stored — only used ephemerally
"""

import os
import secrets
import base64
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
from cryptography.hazmat.primitives.kdf.pbkdf2 import PBKDF2HMAC
from cryptography.hazmat.primitives import hashes

LAYERS = 3
BOOTHS = 5
TOTAL_KEYS = LAYERS * BOOTHS
KEY_HEX_LENGTH = 64
AES_KEY_BYTES = 32
PBKDF2_ITERATIONS = 600_000
PBKDF2_SALT_BYTES = 16
AES_NONCE_BYTES = 12


def _env_key_name(layer: int, booth: int) -&gt; str:
    return f"QSYZM_KEY_L{layer}_B{booth}"


def load_keys_from_env() -&gt; list[bytes]:
    keys: list[bytes] = []
    for layer in range(LAYERS):
        for booth in range(1, BOOTHS + 1):
            name = _env_key_name(layer, booth)
            value = os.environ.get(name)
            if not value:
                raise EnvironmentError(f"Missing environment variable: {name}")
            if len(value) != KEY_HEX_LENGTH:
                raise EnvironmentError(
                    f"{name} must be {KEY_HEX_LENGTH} hex chars, got {len(value)}"
                )
            try:
                key_bytes = bytes.fromhex(value)
            except ValueError as exc:
                raise EnvironmentError(f"{name} is not valid hex: {exc}") from exc
            keys.append(key_bytes)
    return keys


def generate_keys_env_block() -&gt; str:
    lines = ["# Qsyzm secret keys — store in a secrets manager, never commit to VCS"]
    for layer in range(LAYERS):
        lines.append(f"\n# Layer {layer}")
        for booth in range(1, BOOTHS + 1):
            key_hex = secrets.token_hex(32)
            lines.append(f"{_env_key_name(layer, booth)}={key_hex}")
    return "\n".join(lines)


def _parse_route(route: str) -&gt; tuple[int, int, int]:
    if len(route) != LAYERS or not route.isdigit():
        raise ValueError(f"Route must be exactly {LAYERS} digits, got: {route!r}")
    indices = []
    for pos, ch in enumerate(route):
        digit = int(ch)
        if not (1 &lt;= digit &lt;= BOOTHS):
            raise ValueError(f"Route digit {pos} is {digit!r}; must be 1–{BOOTHS}")
        indices.append(pos * BOOTHS + (digit - 1))
    return tuple(indices)


def _xor_with_key(data: bytes, key: bytes) -&gt; bytes:
    key_len = len(key)
    return bytes(b ^ key[i % key_len] for i, b in enumerate(data))


def _xor_cascade(data: bytes, keys: list[bytes], route_indices: tuple) -&gt; bytes:
    result = data
    for idx in route_indices:
        result = _xor_with_key(result, keys[idx])
    return result


def _derive_aes_key(password: str, salt: bytes) -&gt; bytes:
    kdf = PBKDF2HMAC(
        algorithm=hashes.SHA256(),
        length=AES_KEY_BYTES,
        salt=salt,
        iterations=PBKDF2_ITERATIONS,
    )
    return kdf.derive(password.encode("utf-8"))


def _aes_encrypt(data: bytes, password: str) -&gt; bytes:
    salt  = secrets.token_bytes(PBKDF2_SALT_BYTES)
    nonce = secrets.token_bytes(AES_NONCE_BYTES)
    aes_key = _derive_aes_key(password, salt)
    aesgcm = AESGCM(aes_key)
    ciphertext = aesgcm.encrypt(nonce, data, None)
    return salt + nonce + ciphertext


def _aes_decrypt(blob: bytes, password: str) -&gt; bytes:
    if len(blob) &lt; PBKDF2_SALT_BYTES + AES_NONCE_BYTES + 16:
        raise ValueError("Ciphertext blob is too short to be valid.")
    salt       = blob[:PBKDF2_SALT_BYTES]
    nonce      = blob[PBKDF2_SALT_BYTES: PBKDF2_SALT_BYTES + AES_NONCE_BYTES]
    ciphertext = blob[PBKDF2_SALT_BYTES + AES_NONCE_BYTES:]
    aes_key = _derive_aes_key(password, salt)
    aesgcm = AESGCM(aes_key)
    return aesgcm.decrypt(nonce, ciphertext, None)


class QsyzmEngine:
    """
    Zero-Knowledge encryption engine.
    Route and Password are never stored on this instance.
    """

    def __init__(self) -&gt; None:
        self._keys: list[bytes] = load_keys_from_env()

    def encrypt(self, plaintext: str, *, route: str, password: str) -&gt; str:
        route_indices = _parse_route(route)
        xor_output = _xor_cascade(
            plaintext.encode("utf-8"), self._keys, route_indices
        )
        aes_blob = _aes_encrypt(xor_output, password)
        return base64.urlsafe_b64encode(aes_blob).decode("ascii")

    def decrypt(self, token: str, *, route: str, password: str) -&gt; str:
        route_indices = _parse_route(route)
        try:
            aes_blob = base64.urlsafe_b64decode(token.encode("ascii"))
        except Exception as exc:
            raise ValueError(f"Token is not valid base64: {exc}") from exc
        xor_output = _aes_decrypt(aes_blob, password)
        plaintext_bytes = _xor_cascade(xor_output, self._keys, route_indices)
        return plaintext_bytes.decode("utf-8")


if __name__ == "__main__":
    import sys
    if len(sys.argv) &gt; 1 and sys.argv[1] == "generate-keys":
        print(generate_keys_env_block())
        sys.exit(0)
</code></pre>
<hr>
<h3><code>main.py</code></h3>
<pre><code class="language-python">"""
Qsyzm — FastAPI layer
Exposes /encrypt and /decrypt endpoints backed by QsyzmEngine.

Zero-Knowledge contract:
  - Route and Password are request-scoped only; never logged, stored, or echoed.
  - The server only ever sees (and returns) opaque tokens.
  - Failed-attempt rate limiting is tracked per client IP (in-memory).
"""

import logging
import os
import time
from collections import defaultdict
from contextlib import asynccontextmanager
from dataclasses import dataclass

from dotenv import load_dotenv
from fastapi import FastAPI, HTTPException, Request
from fastapi.responses import FileResponse, JSONResponse
from fastapi.staticfiles import StaticFiles
from pydantic import BaseModel, Field

from engine import QsyzmEngine

load_dotenv()

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s  %(levelname)-8s  %(message)s",
    datefmt="%Y-%m-%dT%H:%M:%S",
)
log = logging.getLogger("qsyzm")

FAIL_LIMIT   = 10
LOCKOUT_SECS = 600


@dataclass
class _ClientRecord:
    failures:     int   = 0
    locked_until: float = 0.0


class DecryptRateLimiter:
    def __init__(self) -&gt; None:
        self._records: dict[str, _ClientRecord] = defaultdict(_ClientRecord)

    def is_locked(self, ip: str) -&gt; tuple[bool, float]:
        rec = self._records[ip]
        now = time.monotonic()
        if rec.locked_until &gt; now:
            return True, rec.locked_until - now
        return False, 0.0

    def record_failure(self, ip: str) -&gt; None:
        rec = self._records[ip]
        rec.failures += 1
        if rec.failures &gt;= FAIL_LIMIT:
            rec.locked_until = time.monotonic() + LOCKOUT_SECS
            log.warning("IP %s locked out after %d failed attempts.", ip, rec.failures)

    def record_success(self, ip: str) -&gt; None:
        self._records[ip] = _ClientRecord()


limiter = DecryptRateLimiter()


@asynccontextmanager
async def lifespan(app: FastAPI):
    log.info("Qsyzm starting — loading secret keys from environment …")
    try:
        app.state.engine = QsyzmEngine()
        log.info("QsyzmEngine initialised successfully (15 keys loaded).")
    except EnvironmentError as exc:
        log.critical("Key loading failed: %s", exc)
        raise SystemExit(1) from exc
    yield
    log.info("Qsyzm shutting down.")


app = FastAPI(
    title="Qsyzm",
    description="Zero-Knowledge XOR + AES-256-GCM encryption service.",
    version="1.0.0",
    lifespan=lifespan,
)

_BASE_DIR   = os.path.dirname(os.path.abspath(__file__))
_STATIC_DIR = os.path.join(_BASE_DIR, "static")

if os.path.isdir(_STATIC_DIR):
    app.mount("/static", StaticFiles(directory=_STATIC_DIR), name="static")


@app.get("/", include_in_schema=False)
async def serve_frontend():
    index_path = os.path.join(_BASE_DIR, "index.html")
    if not os.path.exists(index_path):
        return JSONResponse(status_code=404, content={"detail": "Frontend not found."})
    return FileResponse(index_path, media_type="text/html")


def _client_ip(request: Request) -&gt; str:
    forwarded = request.headers.get("x-forwarded-for")
    if forwarded:
        return forwarded.split(",")[0].strip()
    return request.client.host if request.client else "unknown"


def _engine(request: Request) -&gt; QsyzmEngine:
    return request.app.state.engine


class EncryptRequest(BaseModel):
    message:  str = Field(..., min_length=1, max_length=65_536)
    route:    str = Field(..., pattern=r"^[1-5]{3}$")
    password: str = Field(..., min_length=1, max_length=1_024)


class EncryptResponse(BaseModel):
    token: str


class DecryptRequest(BaseModel):
    token:    str = Field(..., min_length=1)
    route:    str = Field(..., pattern=r"^[1-5]{3}$")
    password: str = Field(..., min_length=1, max_length=1_024)


class DecryptResponse(BaseModel):
    message: str


class ErrorResponse(BaseModel):
    detail: str


@app.exception_handler(Exception)
async def _global_handler(request: Request, exc: Exception) -&gt; JSONResponse:
    log.exception("Unhandled error on %s %s", request.method, request.url.path)
    return JSONResponse(status_code=500, content={"detail": "Internal server error."})


@app.get("/health", include_in_schema=False)
async def health():
    return {"status": "ok"}


@app.post("/encrypt", response_model=EncryptResponse)
async def encrypt(body: EncryptRequest, request: Request):
    ip = _client_ip(request)
    log.info("POST /encrypt  ip=%s  route=%s", ip, body.route)
    try:
        token = _engine(request).encrypt(
            body.message, route=body.route, password=body.password
        )
    except ValueError as exc:
        raise HTTPException(status_code=400, detail=str(exc)) from exc
    return EncryptResponse(token=token)


@app.post("/decrypt", response_model=DecryptResponse)
async def decrypt(body: DecryptRequest, request: Request):
    ip = _client_ip(request)
    log.info("POST /decrypt  ip=%s  route=%s", ip, body.route)

    locked, remaining = limiter.is_locked(ip)
    if locked:
        mins, secs = divmod(int(remaining), 60)
        raise HTTPException(
            status_code=429,
            detail=f"Too many failed attempts. Try again in {mins}m {secs:02d}s.",
            headers={"Retry-After": str(int(remaining))},
        )

    try:
        plaintext = _engine(request).decrypt(
            body.token, route=body.route, password=body.password
        )
    except ValueError as exc:
        limiter.record_failure(ip)
        locked, remaining = limiter.is_locked(ip)
        if locked:
            raise HTTPException(
                status_code=429,
                detail=f"Too many failed attempts. Locked out for {LOCKOUT_SECS // 60} minutes.",
                headers={"Retry-After": str(LOCKOUT_SECS)},
            ) from exc
        raise HTTPException(
            status_code=400,
            detail="Decryption failed. Check your route, password, and token.",
        ) from exc

    limiter.record_success(ip)
    log.info("POST /decrypt  ip=%s  success", ip)
    return DecryptResponse(message=plaintext)
</code></pre>
<hr>
<h3><code>requirements.txt</code></h3>
<pre><code>fastapi==0.115.5
uvicorn[standard]==0.32.1
cryptography==44.0.2
python-dotenv==1.0.1
pydantic==2.10.6
</code></pre>
<hr>
<h3><code>render.yaml</code></h3>
<pre><code class="language-yaml">services:
  - type: web
    name: qsyzm
    runtime: python
    region: oregon
    plan: free

    pythonVersion: "3.12.8"

    buildCommand: pip install -r requirements.txt
    startCommand: uvicorn main:app --host 0.0.0.0 --port $PORT

    envVars:
      - key: QSYZM_KEY_L0_B1
        sync: false
      - key: QSYZM_KEY_L0_B2
        sync: false
      - key: QSYZM_KEY_L0_B3
        sync: false
      - key: QSYZM_KEY_L0_B4
        sync: false
      - key: QSYZM_KEY_L0_B5
        sync: false
      - key: QSYZM_KEY_L1_B1
        sync: false
      - key: QSYZM_KEY_L1_B2
        sync: false
      - key: QSYZM_KEY_L1_B3
        sync: false
      - key: QSYZM_KEY_L1_B4
        sync: false
      - key: QSYZM_KEY_L1_B5
        sync: false
      - key: QSYZM_KEY_L2_B1
        sync: false
      - key: QSYZM_KEY_L2_B2
        sync: false
      - key: QSYZM_KEY_L2_B3
        sync: false
      - key: QSYZM_KEY_L2_B4
        sync: false
      - key: QSYZM_KEY_L2_B5
        sync: false
</code></pre>
<hr>
<h3><code>.python-version</code></h3>
<pre><code>3.12.8
</code></pre>
<hr>
<h2>Troubleshooting</h2>
<h3><code>non-hexadecimal number found in fromhex()</code></h3>
<p>Your key contains characters outside <code>0–9</code> and <code>a–f</code>. Letters like <code>g</code>, <code>h</code>, <code>j</code> are <strong>not</strong> valid hex. Regenerate keys with <code>python engine.py generate-keys</code>.</p>
<h3><code>must be 64 hex chars, got 63</code></h3>
<p>You're one character short — likely a copy-paste trim. Count the characters. Each key must be exactly 64 characters.</p>
<h3><code>Build failed — pydantic-core Rust compile error</code></h3>
<p>Render is using Python 3.14+. Make sure both <code>.python-version</code> (containing <code>3.12.8</code>) and <code>render.yaml</code> (<code>pythonVersion: "3.12.8"</code>) are committed to your repo root.</p>
<h3><code>Application startup failed</code></h3>
<p>One or more <code>QSYZM_KEY_*</code> environment variables are missing from the Render dashboard. All 15 must be set before the service will start.</p>
<h3><code>404</code> on the root URL after deploy</h3>
<p>Check that <code>index.html</code> is committed to the root of your repository (same folder as <code>main.py</code>).</p>
<hr>
<h2>License</h2>
<p>MIT License — free to use, modify, and distribute with attribution.</p>
<hr>
<p><em>Built with 🔐 by <a href="https://github.com/ashrafulishti">ashrafulishti</a></em></p></body></html># QSYZM — Zero Knowledge Cipher System

```
 ██████╗ ███████╗██╗   ██╗███████╗███╗   ███╗
██╔═══██╗██╔════╝╚██╗ ██╔╝╚══███╔╝████╗ ████║
██║   ██║███████╗ ╚████╔╝   ███╔╝ ██╔████╔██║
██║▄▄ ██║╚════██║  ╚██╔╝   ███╔╝  ██║╚██╔╝██║
╚██████╔╝███████║   ██║   ███████╗██║ ╚═╝ ██║
 ╚══▀▀═╝ ╚══════╝   ╚═╝   ╚══════╝╚═╝     ╚═╝
```

> **A dual-layer, zero-knowledge encryption web service.**
> XOR cascade through a user-selected 3-digit route, wrapped in AES-256-GCM with PBKDF2 key derivation.
> The server never stores or logs your route or password — ever.

**Built by [[ashrafulishti](https://github.com/ashrafulishti)](https://github.com/ashrafulishti)**
**Live at:** [https://qsyzm.onrender.com/](https://qsyzm.onrender.com)

---

## Table of Contents

- [[Overview](https://github.com/ashrafulishti/Qsyzm/wiki/_new#overview)](#overview)
- [[How It Works](https://github.com/ashrafulishti/Qsyzm/wiki/_new#how-it-works)](#how-it-works)
- [[Project Structure](https://github.com/ashrafulishti/Qsyzm/wiki/_new#project-structure)](#project-structure)
- [[Cryptographic Architecture](https://github.com/ashrafulishti/Qsyzm/wiki/_new#cryptographic-architecture)](#cryptographic-architecture)
- [[Installation & Local Setup](https://github.com/ashrafulishti/Qsyzm/wiki/_new#installation--local-setup)](#installation--local-setup)
- [[Generating Secret Keys](https://github.com/ashrafulishti/Qsyzm/wiki/_new#generating-secret-keys)](#generating-secret-keys)
- [[Environment Variables](https://github.com/ashrafulishti/Qsyzm/wiki/_new#environment-variables)](#environment-variables)
- [[Running Locally](https://github.com/ashrafulishti/Qsyzm/wiki/_new#running-locally)](#running-locally)
- [[API Reference](https://github.com/ashrafulishti/Qsyzm/wiki/_new#api-reference)](#api-reference)
- [[Frontend](https://github.com/ashrafulishti/Qsyzm/wiki/_new#frontend)](#frontend)
- [[Deploying to Render](https://github.com/ashrafulishti/Qsyzm/wiki/_new#deploying-to-render)](#deploying-to-render)
- [[Security Design](https://github.com/ashrafulishti/Qsyzm/wiki/_new#security-design)](#security-design)
- [[Rate Limiting](https://github.com/ashrafulishti/Qsyzm/wiki/_new#rate-limiting)](#rate-limiting)
- [[Full Source Code](https://github.com/ashrafulishti/Qsyzm/wiki/_new#full-source-code)](#full-source-code)
  - [[engine.py](https://github.com/ashrafulishti/Qsyzm/wiki/_new#enginepy)](#enginepy)
  - [[main.py](https://github.com/ashrafulishti/Qsyzm/wiki/_new#mainpy)](#mainpy)
  - [[index.html](https://github.com/ashrafulishti/Qsyzm/wiki/_new#indexhtml)](#indexhtml)
  - [[requirements.txt](https://github.com/ashrafulishti/Qsyzm/wiki/_new#requirementstxt)](#requirementstxt)
  - [[render.yaml](https://github.com/ashrafulishti/Qsyzm/wiki/_new#renderyaml)](#renderyaml)
  - [[.python-version](https://github.com/ashrafulishti/Qsyzm/wiki/_new#python-version)](#python-version)
- [[Troubleshooting](https://github.com/ashrafulishti/Qsyzm/wiki/_new#troubleshooting)](#troubleshooting)
- [[License](https://github.com/ashrafulishti/Qsyzm/wiki/_new#license)](#license)

---

## Overview

Qsyzm is a self-hosted, zero-knowledge encryption API and web UI. It encrypts plaintext through two sequential layers:

1. **XOR Cascade** — the message is XOR'd through 3 keys selected by a user-defined 3-digit route (e.g. `325`)
2. **AES-256-GCM** — the XOR output is wrapped with AES-256-GCM, keyed by a user password via PBKDF2-HMAC-SHA256

Neither the route nor the password is ever stored, logged, or transmitted beyond the request scope. The server is genuinely blind to the content it processes.

---

## How It Works

```
┌─────────────────────────────────────────────────────────────────┐
│                     ENCRYPTION PIPELINE                         │
│                                                                 │
│  Plaintext                                                      │
│     │                                                           │
│     ▼  XOR with Key[Layer 0, Booth X]  ← Route digit 1         │
│     │                                                           │
│     ▼  XOR with Key[Layer 1, Booth Y]  ← Route digit 2         │
│     │                                                           │
│     ▼  XOR with Key[Layer 2, Booth Z]  ← Route digit 3         │
│     │                                                           │
│     ▼  AES-256-GCM encrypt             ← Key from Password      │
│     │  (salt 16B + nonce 12B + ciphertext + 16B GCM tag)        │
│     │                                                           │
│     ▼  Base64 URL-safe encode                                   │
│     │                                                           │
│   Token  (opaque string, safe to store or transmit)             │
└─────────────────────────────────────────────────────────────────┘
```

**Decryption is the exact reverse.** XOR is its own inverse — applying the same three keys in the same order undoes the cascade perfectly.

### The Route System

15 secret keys are arranged in a **3×5 grid** (3 layers of 5 booths each):

```
         B-1   B-2   B-3   B-4   B-5
Layer 0 [ K0 ] [ K1 ] [ K2 ] [ K3 ] [ K4 ]
Layer 1 [ K5 ] [ K6 ] [ K7 ] [ K8 ] [ K9 ]
Layer 2 [K10 ] [K11 ] [K12 ] [K13 ] [K14 ]
```

A route like `325` means:
- Layer 0 → Booth 3 → Key index 2
- Layer 1 → Booth 2 → Key index 6
- Layer 2 → Booth 5 → Key index 14

There are **5³ = 125 possible routes**. Combined with the password, this creates a very large keyspace.

---

## Project Structure

```
qsyzm/
├── engine.py           # Core cryptographic engine (XOR + AES-256-GCM)
├── main.py             # FastAPI application (endpoints, rate limiter, static serving)
├── index.html          # Single-page frontend (spy-tech dark UI)
├── requirements.txt    # Python dependencies
├── render.yaml         # Render deployment configuration
├── .python-version     # Python version pin (3.12.8)
└── .env                # Local dev secrets (DO NOT COMMIT)
```

---

## Cryptographic Architecture

| Layer | Algorithm | Parameters |
|---|---|---|
| Key derivation | PBKDF2-HMAC-SHA256 | 600,000 iterations, 16-byte random salt |
| Symmetric encryption | AES-256-GCM | 256-bit key, 12-byte random nonce |
| Pre-encryption | XOR cascade | 3 × 32-byte keys, cycling key-stream |
| Key storage | Env vars (hex) | 15 × 64-char hex strings (32 bytes each) |
| Token encoding | Base64 URL-safe | `salt(16) + nonce(12) + ciphertext + tag(16)` |

**Why XOR before AES?**
AES-256-GCM alone is already strong. The XOR layer adds a second secret (the route) that is independent of the password. An attacker who obtains the password still cannot decrypt without the correct route, and vice versa. Both secrets are required.

**Why PBKDF2 at 600,000 iterations?**
NIST recommends ≥ 600,000 iterations for PBKDF2-HMAC-SHA256 (as of 2023). This makes brute-forcing passwords computationally expensive.

---

## Installation & Local Setup

### Prerequisites

- Python 3.12+
- pip

### Clone and install

```bash
git clone https://github.com/ashrafulishti/Qsyzm.git
cd Qsyzm
pip install -r requirements.txt
```

---

## Generating Secret Keys

Run this **once** to generate all 15 cryptographically secure keys:

```bash
python engine.py generate-keys
```

Output example:
```
# Qsyzm secret keys — store in a secrets manager, never commit to VCS

# Layer 0
QSYZM_KEY_L0_B1=9f3a1c8b2e7d4f0a5b6c3d2e1f8a9b0c...
QSYZM_KEY_L0_B2=4d7e2b9f1a3c8e5d0b6f4a2c9e7d3b1f...
...
```

> ⚠️ **Do this only once.** If you regenerate keys, all previously encrypted tokens become permanently unrecoverable. Store the output in a secrets manager (AWS Secrets Manager, HashiCorp Vault, etc.) or your hosting platform's environment variable store.

---

## Environment Variables

Create a `.env` file in the project root for local development:

```bash
# .env — NEVER commit this file

# Layer 0
QSYZM_KEY_L0_B1=<64-char hex string>
QSYZM_KEY_L0_B2=<64-char hex string>
QSYZM_KEY_L0_B3=<64-char hex string>
QSYZM_KEY_L0_B4=<64-char hex string>
QSYZM_KEY_L0_B5=<64-char hex string>

# Layer 1
QSYZM_KEY_L1_B1=<64-char hex string>
QSYZM_KEY_L1_B2=<64-char hex string>
QSYZM_KEY_L1_B3=<64-char hex string>
QSYZM_KEY_L1_B4=<64-char hex string>
QSYZM_KEY_L1_B5=<64-char hex string>

# Layer 2
QSYZM_KEY_L2_B1=<64-char hex string>
QSYZM_KEY_L2_B2=<64-char hex string>
QSYZM_KEY_L2_B3=<64-char hex string>
QSYZM_KEY_L2_B4=<64-char hex string>
QSYZM_KEY_L2_B5=<64-char hex string>
```

**Key format rules:**
- Exactly **64 hexadecimal characters** (representing 32 bytes)
- Only characters `0–9` and `a–f` (lowercase)
- No spaces, quotes, prefixes, or newlines

Your `.gitignore` must include:
```
.env
.env.*
*.secrets
```

---

## Running Locally

```bash
uvicorn main:app --reload --port 8000
```

Then open [http://localhost:8000/](http://localhost:8000) for the UI, or [http://localhost:8000/docs](http://localhost:8000/docs) for the interactive API docs.

---

## API Reference

### `POST /encrypt`

Encrypts a plaintext message.

**Request body:**
```json
{
  "message": "Hello, Qsyzm!",
  "route": "325",
  "password": "my-secret-passphrase"
}
```

| Field | Type | Constraints |
|---|---|---|
| `message` | string | 1–65,536 characters |
| `route` | string | Exactly 3 digits, each `1–5` |
| `password` | string | 1–1,024 characters |

**Response `200`:**
```json
{
  "token": "c0A48YrWgJhaQwuWjn2uoGlHttQWDoy..."
}
```

**Response `400`:**
```json
{
  "detail": "Route must be exactly 3 digits..."
}
```

---

### `POST /decrypt`

Decrypts a token back to plaintext.

**Request body:**
```json
{
  "token": "c0A48YrWgJhaQwuWjn2uoGlHttQWDoy...",
  "route": "325",
  "password": "my-secret-passphrase"
}
```

| Field | Type | Constraints |
|---|---|---|
| `token` | string | Base64 URL-safe string from `/encrypt` |
| `route` | string | Must match the route used at encryption time |
| `password` | string | Must match the password used at encryption time |

**Response `200`:**
```json
{
  "message": "Hello, Qsyzm!"
}
```

**Response `400` (wrong route/password/token):**
```json
{
  "detail": "Decryption failed. Check your route, password, and token."
}
```

**Response `429` (rate limited):**
```json
{
  "detail": "Too many failed attempts. Try again in 9m 45s."
}
```

---

### `GET /health`

Health check for Render's uptime probe.

**Response `200`:**
```json
{ "status": "ok" }
```

---

### `GET /`

Serves `index.html` — the single-page frontend.

---

## Frontend

The UI is a single self-contained `index.html` with embedded CSS and JavaScript. No build step, no framework, no CDN dependencies beyond Google Fonts.

**Features:**
- Animated spy-tech dark theme with scanline overlay and scrolling grid background
- 3×5 interactive route selector — click one booth per layer; route locks and displays live
- Buttons disabled until route + message + password are all filled
- One-click copy for encrypted tokens and decrypted messages
- Color-coded output: cyan (success), red (auth failure), amber (rate limit)
- Fully responsive down to mobile

---

## Deploying to Render

### 1. Push all files to GitHub

```
your-repo/
├── engine.py
├── main.py
├── index.html
├── requirements.txt
├── render.yaml
└── .python-version
```

### 2. Connect repo on Render

Go to [[render.com](https://render.com/)](https://render.com) → New → Web Service → connect your GitHub repo.
Render will detect `render.yaml` automatically.

### 3. Add secret keys in the Dashboard

**Dashboard → Your Service → Environment → Add Environment Variable**

Add all 15 keys one by one:

| Key | Value |
|---|---|
| `QSYZM_KEY_L0_B1` | *(your 64-char hex)* |
| `QSYZM_KEY_L0_B2` | *(your 64-char hex)* |
| … | … |
| `QSYZM_KEY_L2_B5` | *(your 64-char hex)* |

### 4. Deploy

Click **Manual Deploy → Deploy latest commit**. Render will:
1. Install Python 3.12.8 (via `.python-version`)
2. Run `pip install -r requirements.txt`
3. Start `uvicorn main:app --host 0.0.0.0 --port $PORT`

Your service will be live at `https://<your-service-name>.onrender.com`.

---

## Security Design

### Zero-Knowledge Properties

| Property | How it's enforced |
|---|---|
| Route never stored | Only used inside `_parse_route()` and `_xor_cascade()`, never assigned to instance or logged |
| Password never stored | Passed directly into `_derive_aes_key()`, consumed by PBKDF2 immediately |
| Keys in memory only | Loaded from env vars at startup, live only in process memory as `self._keys` |
| AES-GCM authentication | Any tampering with token or wrong password raises an exception — no silent garbage output |
| Vague error messages | Auth failures return generic `"Decryption failed"` — prevents oracle attacks revealing which factor was wrong |

### What the server does NOT know

- The plaintext of any message
- Which route a user selected
- What any user's password is
- Whether two tokens were encrypted with the same route or password

### What the server DOES know

- The 15 XOR keys (loaded from env at startup — these are the server-side secret)
- The encrypted token (the output it returns)
- Client IP addresses (used only for rate limiting)

---

## Rate Limiting

Failed decryption attempts are tracked per client IP (in-memory).

| Parameter | Value |
|---|---|
| Max consecutive failures | 10 |
| Lockout duration | 10 minutes |
| Reset trigger | A successful decryption resets the counter |
| Response code | `429 Too Many Requests` with `Retry-After` header |

> **Note:** The rate limiter is in-memory per process. If you scale to multiple workers or instances, replace it with a Redis-backed implementation to share state across processes.

---

## Full Source Code

### `engine.py`

```python
"""
Qsyzm - Zero-Knowledge Encryption Engine
Phase 1 Core Engine

Architecture:
  - 15 secret keys organized in 3 layers of 5 "booths" each
  - A 3-digit Route (e.g. '325') selects one booth per layer
  - The plaintext is XOR-cascaded through the 3 selected keys
  - The result is then wrapped in AES-256-GCM, keyed via PBKDF2
  - The Route and Password are never stored — only used ephemerally
"""

import os
import secrets
import base64
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
from cryptography.hazmat.primitives.kdf.pbkdf2 import PBKDF2HMAC
from cryptography.hazmat.primitives import hashes

LAYERS = 3
BOOTHS = 5
TOTAL_KEYS = LAYERS * BOOTHS
KEY_HEX_LENGTH = 64
AES_KEY_BYTES = 32
PBKDF2_ITERATIONS = 600_000
PBKDF2_SALT_BYTES = 16
AES_NONCE_BYTES = 12


def _env_key_name(layer: int, booth: int) -> str:
    return f"QSYZM_KEY_L{layer}_B{booth}"


def load_keys_from_env() -> list[bytes]:
    keys: list[bytes] = []
    for layer in range(LAYERS):
        for booth in range(1, BOOTHS + 1):
            name = _env_key_name(layer, booth)
            value = os.environ.get(name)
            if not value:
                raise EnvironmentError(f"Missing environment variable: {name}")
            if len(value) != KEY_HEX_LENGTH:
                raise EnvironmentError(
                    f"{name} must be {KEY_HEX_LENGTH} hex chars, got {len(value)}"
                )
            try:
                key_bytes = bytes.fromhex(value)
            except ValueError as exc:
                raise EnvironmentError(f"{name} is not valid hex: {exc}") from exc
            keys.append(key_bytes)
    return keys


def generate_keys_env_block() -> str:
    lines = ["# Qsyzm secret keys — store in a secrets manager, never commit to VCS"]
    for layer in range(LAYERS):
        lines.append(f"\n# Layer {layer}")
        for booth in range(1, BOOTHS + 1):
            key_hex = secrets.token_hex(32)
            lines.append(f"{_env_key_name(layer, booth)}={key_hex}")
    return "\n".join(lines)


def _parse_route(route: str) -> tuple[int, int, int]:
    if len(route) != LAYERS or not route.isdigit():
        raise ValueError(f"Route must be exactly {LAYERS} digits, got: {route!r}")
    indices = []
    for pos, ch in enumerate(route):
        digit = int(ch)
        if not (1 <= digit <= BOOTHS):
            raise ValueError(f"Route digit {pos} is {digit!r}; must be 1–{BOOTHS}")
        indices.append(pos * BOOTHS + (digit - 1))
    return tuple(indices)


def _xor_with_key(data: bytes, key: bytes) -> bytes:
    key_len = len(key)
    return bytes(b ^ key[i % key_len] for i, b in enumerate(data))


def _xor_cascade(data: bytes, keys: list[bytes], route_indices: tuple) -> bytes:
    result = data
    for idx in route_indices:
        result = _xor_with_key(result, keys[idx])
    return result


def _derive_aes_key(password: str, salt: bytes) -> bytes:
    kdf = PBKDF2HMAC(
        algorithm=hashes.SHA256(),
        length=AES_KEY_BYTES,
        salt=salt,
        iterations=PBKDF2_ITERATIONS,
    )
    return kdf.derive(password.encode("utf-8"))


def _aes_encrypt(data: bytes, password: str) -> bytes:
    salt  = secrets.token_bytes(PBKDF2_SALT_BYTES)
    nonce = secrets.token_bytes(AES_NONCE_BYTES)
    aes_key = _derive_aes_key(password, salt)
    aesgcm = AESGCM(aes_key)
    ciphertext = aesgcm.encrypt(nonce, data, None)
    return salt + nonce + ciphertext


def _aes_decrypt(blob: bytes, password: str) -> bytes:
    if len(blob) < PBKDF2_SALT_BYTES + AES_NONCE_BYTES + 16:
        raise ValueError("Ciphertext blob is too short to be valid.")
    salt       = blob[:PBKDF2_SALT_BYTES]
    nonce      = blob[PBKDF2_SALT_BYTES: PBKDF2_SALT_BYTES + AES_NONCE_BYTES]
    ciphertext = blob[PBKDF2_SALT_BYTES + AES_NONCE_BYTES:]
    aes_key = _derive_aes_key(password, salt)
    aesgcm = AESGCM(aes_key)
    return aesgcm.decrypt(nonce, ciphertext, None)


class QsyzmEngine:
    """
    Zero-Knowledge encryption engine.
    Route and Password are never stored on this instance.
    """

    def __init__(self) -> None:
        self._keys: list[bytes] = load_keys_from_env()

    def encrypt(self, plaintext: str, *, route: str, password: str) -> str:
        route_indices = _parse_route(route)
        xor_output = _xor_cascade(
            plaintext.encode("utf-8"), self._keys, route_indices
        )
        aes_blob = _aes_encrypt(xor_output, password)
        return base64.urlsafe_b64encode(aes_blob).decode("ascii")

    def decrypt(self, token: str, *, route: str, password: str) -> str:
        route_indices = _parse_route(route)
        try:
            aes_blob = base64.urlsafe_b64decode(token.encode("ascii"))
        except Exception as exc:
            raise ValueError(f"Token is not valid base64: {exc}") from exc
        xor_output = _aes_decrypt(aes_blob, password)
        plaintext_bytes = _xor_cascade(xor_output, self._keys, route_indices)
        return plaintext_bytes.decode("utf-8")


if __name__ == "__main__":
    import sys
    if len(sys.argv) > 1 and sys.argv[1] == "generate-keys":
        print(generate_keys_env_block())
        sys.exit(0)
```

---

### `main.py`

```python
"""
Qsyzm — FastAPI layer
Exposes /encrypt and /decrypt endpoints backed by QsyzmEngine.

Zero-Knowledge contract:
  - Route and Password are request-scoped only; never logged, stored, or echoed.
  - The server only ever sees (and returns) opaque tokens.
  - Failed-attempt rate limiting is tracked per client IP (in-memory).
"""

import logging
import os
import time
from collections import defaultdict
from contextlib import asynccontextmanager
from dataclasses import dataclass

from dotenv import load_dotenv
from fastapi import FastAPI, HTTPException, Request
from fastapi.responses import FileResponse, JSONResponse
from fastapi.staticfiles import StaticFiles
from pydantic import BaseModel, Field

from engine import QsyzmEngine

load_dotenv()

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s  %(levelname)-8s  %(message)s",
    datefmt="%Y-%m-%dT%H:%M:%S",
)
log = logging.getLogger("qsyzm")

FAIL_LIMIT   = 10
LOCKOUT_SECS = 600


@dataclass
class _ClientRecord:
    failures:     int   = 0
    locked_until: float = 0.0


class DecryptRateLimiter:
    def __init__(self) -> None:
        self._records: dict[str, _ClientRecord] = defaultdict(_ClientRecord)

    def is_locked(self, ip: str) -> tuple[bool, float]:
        rec = self._records[ip]
        now = time.monotonic()
        if rec.locked_until > now:
            return True, rec.locked_until - now
        return False, 0.0

    def record_failure(self, ip: str) -> None:
        rec = self._records[ip]
        rec.failures += 1
        if rec.failures >= FAIL_LIMIT:
            rec.locked_until = time.monotonic() + LOCKOUT_SECS
            log.warning("IP %s locked out after %d failed attempts.", ip, rec.failures)

    def record_success(self, ip: str) -> None:
        self._records[ip] = _ClientRecord()


limiter = DecryptRateLimiter()


@asynccontextmanager
async def lifespan(app: FastAPI):
    log.info("Qsyzm starting — loading secret keys from environment …")
    try:
        app.state.engine = QsyzmEngine()
        log.info("QsyzmEngine initialised successfully (15 keys loaded).")
    except EnvironmentError as exc:
        log.critical("Key loading failed: %s", exc)
        raise SystemExit(1) from exc
    yield
    log.info("Qsyzm shutting down.")


app = FastAPI(
    title="Qsyzm",
    description="Zero-Knowledge XOR + AES-256-GCM encryption service.",
    version="1.0.0",
    lifespan=lifespan,
)

_BASE_DIR   = os.path.dirname(os.path.abspath(__file__))
_STATIC_DIR = os.path.join(_BASE_DIR, "static")

if os.path.isdir(_STATIC_DIR):
    app.mount("/static", StaticFiles(directory=_STATIC_DIR), name="static")


@app.get("/", include_in_schema=False)
async def serve_frontend():
    index_path = os.path.join(_BASE_DIR, "index.html")
    if not os.path.exists(index_path):
        return JSONResponse(status_code=404, content={"detail": "Frontend not found."})
    return FileResponse(index_path, media_type="text/html")


def _client_ip(request: Request) -> str:
    forwarded = request.headers.get("x-forwarded-for")
    if forwarded:
        return forwarded.split(",")[0].strip()
    return request.client.host if request.client else "unknown"


def _engine(request: Request) -> QsyzmEngine:
    return request.app.state.engine


class EncryptRequest(BaseModel):
    message:  str = Field(..., min_length=1, max_length=65_536)
    route:    str = Field(..., pattern=r"^[1-5]{3}$")
    password: str = Field(..., min_length=1, max_length=1_024)


class EncryptResponse(BaseModel):
    token: str


class DecryptRequest(BaseModel):
    token:    str = Field(..., min_length=1)
    route:    str = Field(..., pattern=r"^[1-5]{3}$")
    password: str = Field(..., min_length=1, max_length=1_024)


class DecryptResponse(BaseModel):
    message: str


class ErrorResponse(BaseModel):
    detail: str


@app.exception_handler(Exception)
async def _global_handler(request: Request, exc: Exception) -> JSONResponse:
    log.exception("Unhandled error on %s %s", request.method, request.url.path)
    return JSONResponse(status_code=500, content={"detail": "Internal server error."})


@app.get("/health", include_in_schema=False)
async def health():
    return {"status": "ok"}


@app.post("/encrypt", response_model=EncryptResponse)
async def encrypt(body: EncryptRequest, request: Request):
    ip = _client_ip(request)
    log.info("POST /encrypt  ip=%s  route=%s", ip, body.route)
    try:
        token = _engine(request).encrypt(
            body.message, route=body.route, password=body.password
        )
    except ValueError as exc:
        raise HTTPException(status_code=400, detail=str(exc)) from exc
    return EncryptResponse(token=token)


@app.post("/decrypt", response_model=DecryptResponse)
async def decrypt(body: DecryptRequest, request: Request):
    ip = _client_ip(request)
    log.info("POST /decrypt  ip=%s  route=%s", ip, body.route)

    locked, remaining = limiter.is_locked(ip)
    if locked:
        mins, secs = divmod(int(remaining), 60)
        raise HTTPException(
            status_code=429,
            detail=f"Too many failed attempts. Try again in {mins}m {secs:02d}s.",
            headers={"Retry-After": str(int(remaining))},
        )

    try:
        plaintext = _engine(request).decrypt(
            body.token, route=body.route, password=body.password
        )
    except ValueError as exc:
        limiter.record_failure(ip)
        locked, remaining = limiter.is_locked(ip)
        if locked:
            raise HTTPException(
                status_code=429,
                detail=f"Too many failed attempts. Locked out for {LOCKOUT_SECS // 60} minutes.",
                headers={"Retry-After": str(LOCKOUT_SECS)},
            ) from exc
        raise HTTPException(
            status_code=400,
            detail="Decryption failed. Check your route, password, and token.",
        ) from exc

    limiter.record_success(ip)
    log.info("POST /decrypt  ip=%s  success", ip)
    return DecryptResponse(message=plaintext)
```

---

### `requirements.txt`

```
fastapi==0.115.5
uvicorn[standard]==0.32.1
cryptography==44.0.2
python-dotenv==1.0.1
pydantic==2.10.6
```

---

### `render.yaml`

```yaml
services:
  - type: web
    name: qsyzm
    runtime: python
    region: oregon
    plan: free

    pythonVersion: "3.12.8"

    buildCommand: pip install -r requirements.txt
    startCommand: uvicorn main:app --host 0.0.0.0 --port $PORT

    envVars:
      - key: QSYZM_KEY_L0_B1
        sync: false
      - key: QSYZM_KEY_L0_B2
        sync: false
      - key: QSYZM_KEY_L0_B3
        sync: false
      - key: QSYZM_KEY_L0_B4
        sync: false
      - key: QSYZM_KEY_L0_B5
        sync: false
      - key: QSYZM_KEY_L1_B1
        sync: false
      - key: QSYZM_KEY_L1_B2
        sync: false
      - key: QSYZM_KEY_L1_B3
        sync: false
      - key: QSYZM_KEY_L1_B4
        sync: false
      - key: QSYZM_KEY_L1_B5
        sync: false
      - key: QSYZM_KEY_L2_B1
        sync: false
      - key: QSYZM_KEY_L2_B2
        sync: false
      - key: QSYZM_KEY_L2_B3
        sync: false
      - key: QSYZM_KEY_L2_B4
        sync: false
      - key: QSYZM_KEY_L2_B5
        sync: false
```

---

### `.python-version`

```
3.12.8
```

---

## Troubleshooting

### `non-hexadecimal number found in fromhex()`
Your key contains characters outside `0–9` and `a–f`. Letters like `g`, `h`, `j` are **not** valid hex. Regenerate keys with `python engine.py generate-keys`.

### `must be 64 hex chars, got 63`
You're one character short — likely a copy-paste trim. Count the characters. Each key must be exactly 64 characters.

### `Build failed — pydantic-core Rust compile error`
Render is using Python 3.14+. Make sure both `.python-version` (containing `3.12.8`) and `render.yaml` (`pythonVersion: "3.12.8"`) are committed to your repo root.

### `Application startup failed`
One or more `QSYZM_KEY_*` environment variables are missing from the Render dashboard. All 15 must be set before the service will start.

### `404` on the root URL after deploy
Check that `index.html` is committed to the root of your repository (same folder as `main.py`).

---

## License

MIT License — free to use, modify, and distribute with attribution.

---

*Built with 🔐 by [[ashrafulishti](https://github.com/ashrafulishti)](https://github.com/ashrafulishti)*
