# 🚀 JavaScript Coding Interview Problems

> 🔴 Advanced & Tricky Only — Real-World Production Problems
> ⬜ Not Reviewed | ✅ Reviewed

Hands-on, senior-level JavaScript coding problems drawn from real production frontend systems — auth refresh queues, search race conditions, SWR caching, bulk uploaders, offline sync, virtual lists, reactive stores, and WebSockets. For conceptual and modern ECMAScript questions, see [JavaScript.md](JavaScript.md).

---

## Table of Contents

### 🔴 Network, Auth & Async Race Conditions (6)

- [🔴 P1 - Auth token refresh interceptor (single-flight 401 queue)](#-p1-auth-token-refresh-interceptor-single-flight-401-queue)
- [🔴 P2 - Search-as-you-type autocomplete client (debounce + race guard + cache)](#-p2-search-as-you-type-autocomplete-client-debounce--race-guard--cache)
- [🔴 P3 - In-flight request deduplicator and SWR cache (with O(1) LRU)](#-p3-in-flight-request-deduplicator-and-swr-cache-with-o1-lru)
- [🔴 P4 - Bulk file upload manager (concurrency pool + retry + progress)](#-p4-bulk-file-upload-manager-concurrency-pool--retry--progress)
- [🔴 P5 - Resilient `fetch` client (timeout + backoff + circuit breaker)](#-p5-resilient-fetch-client-timeout--backoff--circuit-breaker)
- [🔴 P6 - Offline action queue with ordered sync and coalescing](#-p6-offline-action-queue-with-ordered-sync-and-coalescing)

### 🔴 UI Performance, State & Memory Safety (5)

- [🔴 P7 - Undo / redo history manager for a rich editor or canvas](#-p7-undo--redo-history-manager-for-a-rich-editor-or-canvas)
- [🔴 P8 - Dirty-form tracker and minimal `PATCH` diff generator](#-p8-dirty-form-tracker-and-minimal-patch-diff-generator)
- [🔴 P9 - Batched analytics dispatcher with token-bucket rate limiting](#-p9-batched-analytics-dispatcher-with-token-bucket-rate-limiting)
- [🔴 P10 - Virtual list window calculator (100k variable-height rows)](#-p10-virtual-list-window-calculator-100k-variable-height-rows)
- [🔴 P11 - Reactive store with derived selectors and microtask batching](#-p11-reactive-store-with-derived-selectors-and-microtask-batching)

### 🔴 Browser, Real-Time & Micro-Frontends (2)

- [🔴 P12 - Auto-reconnecting WebSocket client with heartbeat and buffering](#-p12-auto-reconnecting-websocket-client-with-heartbeat-and-buffering)
- [🔴 P13 - Safe nested form/i18n helper (prototype-pollution guard)](#-p13-safe-nested-formi18n-helper-prototype-pollution-guard)

---

## Coding Problems

### 🔴 P1. Auth token refresh interceptor (single-flight 401 queue)

> **Status:** ⬜ Not Reviewed

**Problem:** When an access token expires while 5 dashboard requests run in parallel, trigger **only one** `/auth/refresh` call, pause the other 4 requests, replay all 5 with the new token, avoid infinite retry loops, and force logout if refresh fails.

**Answer:**
```text
Req 1..5 ──▶ 401 ──┐
                   ├──▶ 1× POST /auth/refresh (shared refreshPromise)
(paused)           │           │ new accessToken
                   ▼           ▼
Req 1..5 ◀── replay all 5 with new Bearer token (_retried: true)
```

```javascript
function createAuthFetch({ getToken, refreshToken, onLogout }) {
  let refreshPromise = null; // shared single-flight refresh promise

  async function ensureFreshToken() {
    if (!refreshPromise) {
      refreshPromise = Promise.resolve()
        .then(() => refreshToken())
        .catch((err) => {
          onLogout();
          throw err;
        })
        .finally(() => {
          refreshPromise = null; // allow future refreshes once this cycle finishes
        });
    }
    return refreshPromise;
  }

  return async function authFetch(url, options = {}) {
    const send = (token) => {
      const headers = new Headers(options.headers);
      if (token) headers.set("Authorization", `Bearer ${token}`);
      return fetch(url, { ...options, headers });
    };

    const usedToken = getToken();
    const res = await send(usedToken);
    if (res.status !== 401 || options._retried) {
      return res; // prevent infinite loop if the retried request also returns 401
    }

    // Only refresh if another request hasn't already rotated the token
    if (getToken() === usedToken) {
      await ensureFreshToken();
    }
    return authFetch(url, { ...options, _retried: true, headers: options.headers });
  };
}

// Usage: 5 parallel calls hit 401 -> only ONE POST /auth/refresh fires!
const apiFetch = createAuthFetch({
  getToken: () => sessionStorage.getItem("access_token"),
  refreshToken: async () => {
    const r = await fetch("/api/auth/refresh", { method: "POST", credentials: "include" });
    if (!r.ok) throw new Error("Refresh failed");
    const { accessToken } = await r.json();
    sessionStorage.setItem("access_token", accessToken);
    return accessToken;
  },
  onLogout: () => window.location.assign("/login"),
});
```

**Why it's tricky & edge cases:**
- **Single-flight locking:** storing `refreshPromise` synchronously before any `await` makes sure concurrent `401` responses all wait on the same refresh call instead of triggering a refresh storm (which breaks rotating refresh tokens!).
- **Preventing infinite loops:** the `_retried` guard keeps a permanently unauthorized endpoint (like wrong permissions returning `401`) from looping forever.
- **Clearing `refreshPromise` in `finally`:** makes sure the *next* expiration 15 minutes later starts a fresh refresh call instead of returning the old resolved token forever.

---

### 🔴 P2. Search-as-you-type autocomplete client (debounce + race guard + cache)

> **Status:** ⬜ Not Reviewed

**Problem:** Build a search client for an autocomplete input that debounces typing, cancels in-flight requests with `AbortController` so slower older responses never overwrite newer results, caches recent queries, and cleans up on unmount.

**Answer:**
```javascript
function createSearchClient(fetchResults, { delayMs = 250, cacheTtlMs = 30_000, maxCache = 100 } = {}) {
  let timer = null;
  let controller = null;
  let latestSeq = 0; // protects against races even if fetchResults ignores `signal`
  const cache = new Map(); // query -> { data, expiresAt }

  function setCache(query, data) {
    const now = Date.now();
    cache.delete(query);
    if (cache.size >= maxCache) {
      for (const [k, v] of cache) {
        if (v.expiresAt <= now) cache.delete(k);
      }
      if (cache.size >= maxCache) cache.delete(cache.keys().next().value); // evict oldest
    }
    cache.set(query, { data, expiresAt: now + cacheTtlMs });
  }

  function cancelPending() {
    if (timer !== null) {
      clearTimeout(timer);
      timer = null;
    }
    if (controller) {
      controller.abort();
      controller = null;
    }
  }

  function search(rawQuery, { onSuccess, onError, onLoading } = {}) {
    const query = rawQuery.trim();
    cancelPending();
    const seq = ++latestSeq;

    if (!query) {
      onLoading?.(false);
      onSuccess?.([]);
      return;
    }

    // Serve fresh cache immediately without waiting for debounce
    const cached = cache.get(query);
    if (cached && cached.expiresAt > Date.now()) {
      onLoading?.(false);
      onSuccess?.(cached.data);
      return;
    }
    if (cached) cache.delete(query);

    onLoading?.(true);
    timer = setTimeout(async () => {
      timer = null;
      controller = new AbortController();
      const { signal } = controller;

      let data;
      try {
        data = await fetchResults(query, { signal });
      } catch (err) {
        if (err?.name === "AbortError" || seq !== latestSeq) return;
        onLoading?.(false);
        onError?.(err);
        return;
      }

      if (seq !== latestSeq || signal.aborted) return; // drop stale response
      setCache(query, data);
      onLoading?.(false);
      onSuccess?.(data); // outside fetch try/catch so UI errors don't trigger onError
    }, delayMs);
  }

  return {
    search,
    dispose: () => {
      latestSeq++;
      cancelPending();
      cache.clear();
    },
  };
}
```

**Why it's tricky & edge cases:**
- **Dual race protection (`AbortController` + `latestSeq`):** `AbortController` saves bandwidth by canceling old HTTP requests, while `latestSeq` makes sure stale data never reaches the UI even if a mock or SDK ignores `signal`.
- **Empty query edge case:** clearing the input must immediately cancel any pending debounced request so results for `"react"` don't pop in after the user cleared the box!
- **Ignoring `AbortError`:** canceling an older request is expected, so it shouldn't trigger `onError` or flash an error banner.

---

### 🔴 P3. In-flight request deduplicator and SWR cache (with O(1) LRU)

> **Status:** ⬜ Not Reviewed

**Problem:** Build a data-fetching cache (like TanStack Query / SWR) where 3 widgets requesting `"/api/user/42"` at the same time share **one** HTTP call, stale cached entries return right away while refreshing in the background, and memory stays capped with O(1) LRU eviction.

**Answer:**
```text
0              staleAt                  expiresAt
├─── Fresh ────┼─── Stale (SWR) ────────┼─── Expired ───▶
return cached   return cached now        block & await
(no network)    + refresh in bg          fresh fetch
```

```javascript
class SwrCache {
  #maxEntries;
  #cache = new Map(); // key -> { value, staleAt, expiresAt } (Map keeps LRU order)
  #inflight = new Map(); // key -> Promise
  #versions = new Map(); // key -> number (guards against stale writes after invalidate)

  constructor({ maxEntries = 100 } = {}) {
    this.#maxEntries = Math.max(1, maxEntries);
  }

  #getEntry(key, now) {
    if (!this.#cache.has(key)) return undefined;
    const entry = this.#cache.get(key);
    if (now >= entry.expiresAt) {
      this.#cache.delete(key);
      return undefined; // evict expired entry instead of promoting it in LRU
    }
    // Refresh recency in O(1)
    this.#cache.delete(key);
    this.#cache.set(key, entry);
    return entry;
  }

  #setEntry(key, value, { staleTimeMs, ttlMs }) {
    const now = Date.now();
    if (this.#cache.has(key)) {
      this.#cache.delete(key);
    } else if (this.#cache.size >= this.#maxEntries) {
      const oldestKey = this.#cache.keys().next().value;
      this.#cache.delete(oldestKey);
      if (!this.#inflight.has(oldestKey)) this.#versions.delete(oldestKey); // prevent version map leak
    }
    this.#cache.set(key, {
      value,
      staleAt: now + staleTimeMs,
      expiresAt: now + ttlMs,
    });
  }

  #revalidate(key, fetcher, opts) {
    if (this.#inflight.has(key)) return this.#inflight.get(key);

    const version = this.#versions.get(key) ?? 0;
    const promise = Promise.resolve()
      .then(() => fetcher())
      .then((data) => {
        // Don't repopulate cache if `invalidate(key)` ran while this request was in flight
        if ((this.#versions.get(key) ?? 0) === version) {
          this.#setEntry(key, data, opts);
        }
        return data;
      })
      .finally(() => {
        if (this.#inflight.get(key) === promise) {
          this.#inflight.delete(key); // always clear on both resolve and reject
        }
      });

    this.#inflight.set(key, promise);
    return promise;
  }

  async query(key, fetcher, { staleTimeMs = 5_000, ttlMs = 60_000, onUpdate } = {}) {
    const now = Date.now();
    const entry = this.#getEntry(key, now);

    if (entry) {
      if (now >= entry.staleAt) {
        // Stale-while-revalidate: return cached value now, refresh in background
        this.#revalidate(key, fetcher, { staleTimeMs, ttlMs })
          .then((fresh) => onUpdate?.(fresh))
          .catch(() => {}); // background failure shouldn't crash caller
      }
      return entry.value;
    }

    return this.#revalidate(key, fetcher, { staleTimeMs, ttlMs });
  }

  invalidate(key) {
    this.#versions.set(key, (this.#versions.get(key) ?? 0) + 1);
    this.#cache.delete(key);
    this.#inflight.delete(key);
  }
}

// Usage: 3 widgets mount together -> only 1 GET /api/users/42 runs!
const store = new SwrCache({ maxEntries: 200 });
const loadUser = (id) => store.query(`user:${id}`, () => fetch(`/api/users/${id}`).then((r) => r.json()));
```

**Why it's tricky & edge cases:**
- **Never cache failed promises permanently:** clearing `#inflight` in `.finally()` lets the next call retry a failed network request instead of locking that key into a permanent rejection.
- **Two timestamps (`staleAt` vs `expiresAt`):** fresh data avoids network calls; stale-but-unexpired data renders instantly while silently refreshing; expired data blocks until fresh data arrives.
- **Bounded memory:** using `Map` insertion order gives O(1) LRU eviction without a manual doubly linked list.

---

### 🔴 P4. Bulk file upload manager (concurrency pool + retry + progress)

> **Status:** ⬜ Not Reviewed

**Problem:** Upload an array of files with at most `concurrency` uploads active at once, per-file exponential backoff + jitter on transient failures (`429`/`5xx`), live overall progress reporting, and cancel-all support via `AbortSignal`.

**Answer:**
```javascript
function sleep(ms, signal) {
  return new Promise((resolve, reject) => {
    if (signal?.aborted) return reject(signal.reason ?? new DOMException("Upload cancelled", "AbortError"));
    const onAbort = () => { clearTimeout(timer); reject(signal.reason ?? new DOMException("Upload cancelled", "AbortError")); };
    const timer = setTimeout(() => { signal?.removeEventListener("abort", onAbort); resolve(); }, ms);
    signal?.addEventListener("abort", onAbort, { once: true });
  });
}

async function uploadFiles(
  files,
  uploadOne,
  { concurrency = 3, maxRetries = 3, onProgress, signal } = {}
) {
  const results = new Array(files.length);
  const bytesLoaded = new Array(files.length).fill(0);
  const totalBytes = files.reduce((sum, f) => sum + (f.size || 1), 0);
  let nextIndex = 0;

  function reportProgress() {
    const loaded = bytesLoaded.reduce((sum, n) => sum + n, 0);
    const percent = totalBytes ? Math.round((loaded / totalBytes) * 100) : 100;
    onProgress?.({ loaded, total: totalBytes, percent });
  }

  async function uploadWithRetry(file, idx) {
    for (let attempt = 0; attempt <= maxRetries; attempt++) {
      if (signal?.aborted) throw new DOMException("Upload cancelled", "AbortError");
      try {
        return await uploadOne(file, {
          signal,
          onFileProgress: (loaded) => {
            bytesLoaded[idx] = Math.min(loaded, file.size || 1);
            reportProgress();
          },
        });
      } catch (err) {
        const retryable = err?.name !== "AbortError" && (!err?.status || err.status >= 500 || err.status === 429);
        if (attempt === maxRetries || !retryable) throw err;

        bytesLoaded[idx] = 0; // reset failed attempt's progress before retrying
        reportProgress();
        const delay = Math.min(8_000, 300 * 2 ** attempt) * (0.5 + Math.random() * 0.5);
        await sleep(delay, signal);
      }
    }
  }

  async function worker() {
    while (nextIndex < files.length && !signal?.aborted) {
      const idx = nextIndex++; // claim next file synchronously before `await`
      try {
        const value = await uploadWithRetry(files[idx], idx);
        bytesLoaded[idx] = files[idx].size || 1;
        reportProgress();
        results[idx] = { status: "fulfilled", file: files[idx].name, value };
      } catch (reason) {
        bytesLoaded[idx] = 0;
        reportProgress();
        results[idx] = { status: "rejected", file: files[idx].name, reason };
      }
    }
  }

  const workerCount = Math.min(Math.max(1, concurrency), files.length);
  await Promise.all(Array.from({ length: workerCount }, worker));

  // Fill any unclaimed slots after cancellation so `results` has no sparse holes
  for (let i = 0; i < files.length; i++) {
    if (!results[i]) {
      results[i] = {
        status: "rejected",
        file: files[i].name,
        reason: new DOMException("Upload cancelled", "AbortError"),
      };
    }
  }
  return results;
}
```

**Why it's tricky & edge cases:**
- **Partial failure isolation:** unlike naive `Promise.all`, one bad file (`413 Payload Too Large`) shouldn't throw away 49 successful uploads — each slot records `{ status: "fulfilled" | "rejected" }`.
- **Progress rollback on retry:** resetting `bytesLoaded[idx] = 0` before retrying prevents overall progress from exceeding 100% or getting stuck at 99%.
- **Zero idle worker slots:** spawning `concurrency` persistent workers pulling from `nextIndex++` keeps all upload slots busy with no idle gaps.

---

### 🔴 P5. Resilient `fetch` client (timeout + backoff + circuit breaker)

> **Status:** ⬜ Not Reviewed

**Problem:** Build an HTTP client wrapper that enforces a per-request timeout, retries transient failures with jittered backoff, and opens a 3-state **circuit breaker** (`CLOSED` → `OPEN` → `HALF_OPEN`) when a backend service is repeatedly failing.

**Answer:**
```text
             failures >= threshold
┌────────┐ ─────────────────────────▶ ┌────────┐
│ CLOSED │                            │  OPEN  │ (fail fast)
└───▲────┘                            └───┬────┘
    │ probe OK                            │ resetTimeoutMs
    │                                     ▼
    │      ┌───────────┐  probe fails
    └──────┤ HALF_OPEN ├──────────────▶ back to OPEN
           └───────────┘  (1 probe, 0 retries)
```

```javascript
class ResilientClient {
  #state = "CLOSED"; // CLOSED | OPEN | HALF_OPEN
  #failureCount = 0;
  #openedAt = 0;
  #halfOpenProbeInFlight = false;

  constructor({ failureThreshold = 5, resetTimeoutMs = 15_000, timeoutMs = 4_000, retries = 2 } = {}) {
    this.failureThreshold = failureThreshold;
    this.resetTimeoutMs = resetTimeoutMs;
    this.timeoutMs = timeoutMs;
    this.retries = retries;
  }

  #canExecute() {
    if (this.#state === "CLOSED") return true;
    if (this.#state === "OPEN") {
      if (Date.now() - this.#openedAt >= this.resetTimeoutMs) {
        this.#state = "HALF_OPEN";
      } else {
        return false;
      }
    }
    // Allow only ONE probe request through in HALF_OPEN
    if (this.#state === "HALF_OPEN" && !this.#halfOpenProbeInFlight) {
      this.#halfOpenProbeInFlight = true;
      return true;
    }
    return false;
  }

  #recordSuccess() {
    this.#failureCount = 0;
    this.#state = "CLOSED";
    this.#halfOpenProbeInFlight = false;
  }

  #recordFailure() {
    this.#halfOpenProbeInFlight = false;
    this.#failureCount++;
    if (this.#state === "HALF_OPEN" || this.#failureCount >= this.failureThreshold) {
      this.#state = "OPEN";
      this.#openedAt = Date.now();
    }
  }

  #sleep(ms, signal) { // abortable delay (same pattern as P4)
    return new Promise((resolve, reject) => {
      if (signal?.aborted) return reject(signal.reason ?? new DOMException("Aborted", "AbortError"));
      const onAbort = () => { clearTimeout(t); reject(signal.reason ?? new DOMException("Aborted", "AbortError")); };
      const t = setTimeout(() => { signal?.removeEventListener("abort", onAbort); resolve(); }, ms);
      signal?.addEventListener("abort", onAbort, { once: true });
    });
  }

  async request(url, options = {}) {
    if (!this.#canExecute()) {
      throw new Error("Circuit breaker is OPEN — failing fast");
    }
    const isHalfOpenProbe = this.#state === "HALF_OPEN";
    const maxAttempts = isHalfOpenProbe ? 0 : this.retries; // 1 probe only in HALF_OPEN

    let lastErr;
    try {
      for (let attempt = 0; attempt <= maxAttempts; attempt++) {
        const timeoutSignal = AbortSignal.timeout(this.timeoutMs);
        const signal = options.signal
          ? AbortSignal.any([options.signal, timeoutSignal])
          : timeoutSignal;

        try {
          const res = await fetch(url, { ...options, signal });
          if (res.status >= 500 || res.status === 429) {
            throw Object.assign(new Error(`HTTP ${res.status}`), { status: res.status });
          }
          this.#recordSuccess(); // 2xx and 4xx mean the service is reachable
          return res;
        } catch (err) {
          lastErr = err;
          if (options.signal?.aborted) throw err; // caller cancelled — don't trip breaker
          if (attempt < maxAttempts) {
            const wait = 200 * 2 ** attempt * (0.5 + Math.random() * 0.5);
            await this.#sleep(wait, options.signal);
          }
        }
      }

      this.#recordFailure();
      throw lastErr;
    } finally {
      // Always release HALF_OPEN probe lock (even on caller abort) to prevent deadlock
      if (isHalfOpenProbe) this.#halfOpenProbeInFlight = false;
    }
  }
}
```

**Why it's tricky & edge cases:**
- **Don't trip the breaker on `4xx` or caller aborts:** a `404 Not Found` or user-triggered `AbortError` doesn't mean the server is down — only timeouts, network errors, `429`, and `5xx` count as service failures.
- **Single probe in `HALF_OPEN`:** `#halfOpenProbeInFlight` stops 100 waiting clients from slamming a barely-recovered service at the same time when the cooldown expires.
- **`AbortSignal.any([callerSignal, timeoutSignal])`:** cleanly combines caller cancellation with per-attempt timeouts.

---

### 🔴 P6. Offline action queue with ordered sync and coalescing

> **Status:** ⬜ Not Reviewed

**Problem:** In an offline-capable app (like notes, tasks, or field checklists), queue user edits in `localStorage` while offline, coalesce (merge) repeated updates to the same item, and replay them **strictly in order** with idempotency keys when the user is back online.

**Answer:**
```javascript
const RETRYABLE_4XX = new Set([401, 403, 408, 409, 429]);

class OfflineMutationQueue {
  #storageKey;
  #syncFn;
  #flushing = false;
  #inFlightId = null;
  #retryTimer = null;
  #retryAttempt = 0;

  constructor(storageKey, syncFn) {
    this.#storageKey = storageKey;
    this.#syncFn = syncFn;
  }

  #load() {
    try {
      return JSON.parse(localStorage.getItem(this.#storageKey) || "[]");
    } catch {
      return [];
    }
  }

  #save(queue) {
    try {
      localStorage.setItem(this.#storageKey, JSON.stringify(queue));
    } catch (err) {
      // QuotaExceededError or private-mode restriction — log/surface or fall back to IndexedDB
      console.error("Failed to persist offline queue:", err);
    }
  }

  enqueue({ entityId, type, payload }) {
    const queue = this.#load();
    const idempotencyKey = crypto.randomUUID();

    // Coalesce into the latest unsent UPDATE for this entity (stop at any DELETE boundary)
    if (type === "UPDATE") {
      let existingIdx = -1;
      for (let i = queue.length - 1; i >= 0; i--) {
        const m = queue[i];
        if (m.entityId !== entityId) continue;
        if (m.type === "DELETE") break; // never merge into a pre-delete UPDATE
        if (m.type === "UPDATE" && m.idempotencyKey !== this.#inFlightId) {
          existingIdx = i;
          break;
        }
      }
      if (existingIdx !== -1) {
        queue[existingIdx] = {
          ...queue[existingIdx],
          payload: { ...queue[existingIdx].payload, ...payload },
          idempotencyKey,
        };
        this.#save(queue);
        return;
      }
    }

    // If entity is deleted while its CREATE is still unsent (and not in flight), drop both!
    if (type === "DELETE") {
      const createIdx = queue.findIndex(
        (m) => m.entityId === entityId && m.type === "CREATE" && m.idempotencyKey !== this.#inFlightId
      );
      if (createIdx !== -1) {
        const cleaned = queue.filter((m) => m.entityId !== entityId || m.idempotencyKey === this.#inFlightId);
        this.#save(cleaned);
        return;
      }
    }

    queue.push({ entityId, type, payload, idempotencyKey, createdAt: Date.now() });
    this.#save(queue);
  }

  async flush() {
    if (this.#flushing || !navigator.onLine) return;
    clearTimeout(this.#retryTimer);
    this.#retryTimer = null;
    this.#flushing = true;

    try {
      while (navigator.onLine) {
        const queue = this.#load();
        if (queue.length === 0) break;

        const next = queue[0];
        this.#inFlightId = next.idempotencyKey;
        try {
          await this.#syncFn(next); // server uses `next.idempotencyKey` to prevent duplicate writes
          this.#retryAttempt = 0;
          // Remove ONLY the confirmed item by idempotencyKey
          this.#save(this.#load().filter((m) => m.idempotencyKey !== next.idempotencyKey));
        } catch (err) {
          const isPermanentClientError =
            err?.status >= 400 && err?.status < 500 && !RETRYABLE_4XX.has(err.status);
          if (isPermanentClientError) {
            // Permanent validation/bad-request error: quarantine/drop so it doesn't poison the queue
            this.#save(this.#load().filter((m) => m.idempotencyKey !== next.idempotencyKey));
          } else {
            if (navigator.onLine) {
              const delay = Math.min(30_000, 1_000 * 2 ** this.#retryAttempt++);
              this.#retryTimer = setTimeout(() => this.flush(), delay);
            }
            break; // network/5xx/auth/rate-limit/conflict: stop to preserve strict FIFO order
          }
        } finally {
          this.#inFlightId = null;
        }
      }
    } finally {
      this.#flushing = false;
    }
  }
}
```

**Why it's tricky & edge cases:**
- **Strict FIFO ordering:** if `CREATE item` fails due to a transient outage, you **must** stop flushing instead of skipping ahead to `UPDATE item` (which would 404!).
- **Head-of-line poison pill:** on the other hand, you should move a permanent `400`/`422` validation error to a dead-letter store or drop it so it doesn't block every future sync forever.
- **Idempotency keys:** if the server succeeds but the response drops mid-flight, replaying the same `idempotencyKey` prevents duplicate records.

---

### 🔴 P7. Undo / redo history manager for a rich editor or canvas

> **Status:** ⬜ Not Reviewed

**Problem:** Implement an undo/redo history manager with a bounded stack size, transaction batching (grouping rapid typing or drag events into one undo step), and circular-safe snapshots so later mutations never corrupt past states.

**Answer:**
```text
[ s0, s1, s2 ]  ◀── undo ──  [ s3 ]  ── redo ──▶  [ s4, s5 ]
    #past                   #present                #future
                    (new push clears #future)
```

```javascript
class HistoryManager {
  #past = [];
  #present;
  #future = [];
  #maxSize;
  #lastPushAt = 0;
  #lastCoalesceable = false;

  constructor(initialState, { maxSize = 100 } = {}) {
    this.#present = structuredClone(initialState);
    this.#maxSize = maxSize;
  }

  get state() {
    return structuredClone(this.#present); // return copy so callers can't mutate internal history
  }

  push(nextState, { coalesceMs = 0 } = {}) {
    const now = Date.now();
    // Only merge if BOTH the previous and current push opted into coalescing
    const shouldMergeWithLast =
      coalesceMs > 0 &&
      this.#lastCoalesceable &&
      now - this.#lastPushAt < coalesceMs &&
      this.#past.length > 0;

    if (!shouldMergeWithLast) {
      this.#past.push(this.#present);
      if (this.#past.length > this.#maxSize) this.#past.shift(); // evict oldest
    }

    this.#present = structuredClone(nextState);
    this.#future = []; // any new edit invalidates redo branch
    this.#lastPushAt = now;
    this.#lastCoalesceable = coalesceMs > 0;
  }

  undo() {
    if (this.#past.length === 0) return this.state;
    this.#future.push(this.#present);
    this.#present = this.#past.pop();
    this.#lastPushAt = 0;
    this.#lastCoalesceable = false;
    return this.state;
  }

  redo() {
    if (this.#future.length === 0) return this.state;
    this.#past.push(this.#present);
    this.#present = this.#future.pop();
    this.#lastPushAt = 0;
    this.#lastCoalesceable = false;
    return this.state;
  }
}

// Usage: rapid typing within 500ms groups into one undo step
const history = new HistoryManager({ title: "Draft", blocks: [] }, { maxSize: 50 });
history.push({ title: "Draft 1", blocks: [] }, { coalesceMs: 500 });
```

**Why it's tricky & edge cases:**
- **Defending against shared references:** cloning on both `push` AND `state` read stops callers from mutating an object in-place and corrupting old history entries. Native `structuredClone()` handles circular refs, `Date`, `Map`, `Set`, `RegExp`, and `TypedArray`/`ArrayBuffer` — only swap in a custom `WeakMap`-backed cloner if state holds functions or class prototypes (or Immer patches for huge state).
- **Coalescing bursts safely:** passing `coalesceMs: 500` collapses rapid typing or dragging into one Undo step, while tracking `#lastCoalesceable` ensures typing never merges into a prior discrete action (`coalesceMs: 0`).
- **Invalidating redo:** any new `push()` clears `#future` so timeline branches never get tangled.

---

### 🔴 P8. Dirty-form tracker and minimal `PATCH` diff generator

> **Status:** ⬜ Not Reviewed

**Problem:** Given an initial form object loaded from an API and the user's edited form object (containing nested objects, arrays, `Date`s, `NaN`, and deleted keys), check whether the form is dirty and produce the minimal `PATCH` payload containing **only changed fields**.

**Answer:**
```javascript
function deepEqual(a, b, seen = new Map()) {
  if (Object.is(a, b)) return true; // handles NaN === NaN and identical refs
  if (a === null || b === null || typeof a !== "object" || typeof b !== "object") return false;
  if (Object.getPrototypeOf(a) !== Object.getPrototypeOf(b)) return false;
  if (a instanceof Date) return Object.is(a.getTime(), b.getTime());
  if (a instanceof RegExp) return a.source === b.source && a.flags === b.flags;

  if (seen.get(a)?.has(b)) return true;
  if (!seen.has(a)) seen.set(a, new Set());
  seen.get(a).add(b);

  if (a instanceof Set) {
    if (a.size !== b.size) return false;
    for (const v of a) if (!b.has(v)) return false;
    return true;
  }
  if (a instanceof Map) {
    if (a.size !== b.size) return false;
    for (const [k, v] of a) if (!b.has(k) || !deepEqual(v, b.get(k), seen)) return false;
    return true;
  }

  const keysA = Object.keys(a);
  const keysB = Object.keys(b);
  if (keysA.length !== keysB.length) return false;
  return keysA.every((k) => Object.hasOwn(b, k) && deepEqual(a[k], b[k], seen));
}

const UNCHANGED = Symbol("UNCHANGED");

function isPlainObject(v) {
  if (v === null || typeof v !== "object") return false;
  const proto = Object.getPrototypeOf(v);
  return proto === Object.prototype || proto === null;
}

function computePatch(initial, current) {
  if (Object.is(initial, current)) return UNCHANGED; // O(1) fast path without full subtree scan

  // Non-plain values (primitives, arrays, Date, RegExp, Map, Set) are replaced wholesale
  if (!isPlainObject(initial) || !isPlainObject(current)) {
    return deepEqual(initial, current) ? UNCHANGED : current;
  }

  const patch = {};
  const allKeys = new Set([...Object.keys(initial), ...Object.keys(current)]);

  for (const key of allKeys) {
    if (!Object.hasOwn(current, key)) {
      patch[key] = null; // RFC 7396 JSON Merge Patch convention for deleted keys
    } else if (!Object.hasOwn(initial, key)) {
      patch[key] = current[key];
    } else {
      const childDiff = computePatch(initial[key], current[key]);
      if (childDiff !== UNCHANGED) patch[key] = childDiff;
    }
  }

  return Object.keys(patch).length > 0 ? patch : UNCHANGED;
}

function getPatchDiff(initial, current) {
  const diff = computePatch(initial, current);
  return diff === UNCHANGED ? null : diff; // null at top level means form is clean
}

const saved = { name: "Ada", address: { city: "London", zip: "E1" }, tags: ["vip"] };
const edited = { name: "Ada", address: { city: "Cairo", zip: "E1" }, tags: ["vip"] };
getPatchDiff(saved, edited); // { address: { city: "Cairo" } } — only what changed!
```

**Why it's tricky & edge cases:**
- **Arrays vs objects in `PATCH`:** sending partial object diffs is safe, but you should usually send arrays in full (because index-based array patching breaks when items are reordered or deleted).
- **Distinguishing `{ phone: undefined }` from a deleted key:** `Object.hasOwn` makes sure keys set to `undefined` aren't treated as missing keys, and deleted keys send `null` per RFC 7396 JSON Merge Patch.
- **Why `Object.is` matters:** cleared numeric inputs often become `NaN`, and `NaN === NaN` is `false` — without `Object.is`, an untouched `NaN` field marks the form permanently dirty.

---

### 🔴 P9. Batched analytics dispatcher with token-bucket rate limiting

> **Status:** ⬜ Not Reviewed

**Problem:** Build a telemetry/analytics client that limits bursty UI events with an **O(1) Token Bucket**, batches events by max count or timer interval, and makes sure unsent events get flushed when the user closes or backgrounds the tab via `visibilitychange` + `navigator.sendBeacon`.

**Answer:**
```javascript
class AnalyticsDispatcher {
  #endpoint;
  #batchSize;
  #flushIntervalMs;
  #queue = [];
  #timer = null;

  // O(1) Token Bucket state
  #capacity;
  #refillPerSec;
  #tokens;
  #lastRefill = Date.now();

  #onVisibilityChange = () => {
    if (document.visibilityState === "hidden") this.flush({ useBeacon: true });
  };

  constructor(endpoint, { batchSize = 10, flushIntervalMs = 5_000, burst = 20, ratePerSec = 5 } = {}) {
    this.#endpoint = endpoint;
    this.#batchSize = batchSize;
    this.#flushIntervalMs = flushIntervalMs;
    this.#capacity = burst;
    this.#refillPerSec = ratePerSec;
    this.#tokens = burst;

    // `visibilitychange` is much more reliable than `unload`/`beforeunload` on mobile & bfcache
    if (typeof document !== "undefined") {
      document.addEventListener("visibilitychange", this.#onVisibilityChange);
    }
  }

  #consumeToken() {
    const now = Date.now();
    const elapsedSec = (now - this.#lastRefill) / 1000;
    this.#tokens = Math.min(this.#capacity, this.#tokens + elapsedSec * this.#refillPerSec);
    this.#lastRefill = now;
    if (this.#tokens < 1) return false;
    this.#tokens -= 1;
    return true;
  }

  #scheduleFlush() {
    if (!this.#timer) {
      this.#timer = setTimeout(() => this.flush(), this.#flushIntervalMs);
    }
  }

  track(name, properties = {}) {
    if (!this.#consumeToken()) return false; // drop noisy burst (e.g., scroll/mousemove spam)

    this.#queue.push({ name, properties, ts: Date.now() });
    if (this.#queue.length >= this.#batchSize) {
      this.flush();
    } else {
      this.#scheduleFlush();
    }
    return true;
  }

  async flush({ useBeacon = false } = {}) {
    if (this.#timer) {
      clearTimeout(this.#timer);
      this.#timer = null;
    }
    if (this.#queue.length === 0) return;

    const batch = this.#queue.splice(0, this.#queue.length);
    const body = JSON.stringify({ events: batch });

    // Note: both sendBeacon and fetch({ keepalive: true }) share a ~64KB quota;
    // split oversized unload batches in production, and only enable keepalive when unloading.
    if (useBeacon && typeof navigator !== "undefined" && navigator.sendBeacon) {
      const blob = new Blob([body], { type: "application/json" });
      if (navigator.sendBeacon(this.#endpoint, blob)) return;
    }

    try {
      const res = await fetch(this.#endpoint, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body,
        keepalive: useBeacon, // only apply 64KB-limited keepalive on unload/background
      });
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
    } catch {
      // Re-queue failed batch at the front; drop OLDEST events if over cap and schedule retry
      this.#queue.unshift(...batch);
      if (this.#queue.length > 500) this.#queue = this.#queue.slice(-500);
      this.#scheduleFlush();
    }
  }

  destroy() {
    if (this.#timer) {
      clearTimeout(this.#timer);
      this.#timer = null;
    }
    if (typeof document !== "undefined") {
      document.removeEventListener("visibilitychange", this.#onVisibilityChange);
    }
  }
}
```

**Why it's tricky & edge cases:**
- **Why `visibilitychange` + `sendBeacon` / `fetch({ keepalive: true })`:** `beforeunload` / `unload` break the browser's Back-Forward Cache (bfcache) and often don't fire on mobile tab switches; `visibilityState === "hidden"` fires reliably.
- **Re-queue cap on failure:** if the analytics server goes down, capping `#queue` at 500 prevents unbounded memory growth in long-lived SPA tabs.

---

### 🔴 P10. Virtual list window calculator (100k variable-height rows)

> **Status:** ⬜ Not Reviewed

**Problem:** Given 100,000 rows with **variable heights**, the current `scrollTop`, and `viewportHeight`, calculate the exact visible `[startIndex, endIndex]` slice (with overscan buffer) and top/bottom spacer heights in **O(log n)** time using prefix sums and binary search.

**Answer:**
```text
┌──────────────────────────────┐ 0 px
│ Top Spacer (offsetTop)       │
├──────────────────────────────┤ startIndex (overscan top)
│ ░░░░ Overscan rows ░░░░      │
╞══════════════════════════════╡ scrollTop
│ ██ Visible Viewport ██       │ viewportHeight
╞══════════════════════════════╡ scrollTop + viewportHeight
│ ░░░░ Overscan rows ░░░░      │
├──────────────────────────────┤ endIndex (overscan bottom)
│ Bottom Spacer                │
└──────────────────────────────┘ totalHeight
```

```javascript
class VirtualListEngine {
  #heights;
  #offsets; // prefix sums: offsets[i] = top Y coordinate of row i, offsets[n] = total height

  constructor(rowHeights) {
    this.#heights = [...rowHeights];
    this.#offsets = new Float64Array(rowHeights.length + 1);
    this.#rebuildOffsets(0);
  }

  #rebuildOffsets(fromIndex) {
    for (let i = fromIndex; i < this.#heights.length; i++) {
      this.#offsets[i + 1] = this.#offsets[i] + this.#heights[i];
    }
  }

  // Call when a row is measured after rendering a different real height than estimated
  updateRowHeight(index, newHeight) {
    if (this.#heights[index] === newHeight) return;
    this.#heights[index] = newHeight;
    this.#rebuildOffsets(index);
  }

  // Binary search: find first row whose bottom edge (offsets[i + 1]) > targetY
  #findIndexAtOffset(targetY) {
    let low = 0;
    let high = this.#heights.length - 1;
    while (low < high) {
      const mid = (low + high) >>> 1;
      if (this.#offsets[mid + 1] <= targetY) {
        low = mid + 1;
      } else {
        high = mid;
      }
    }
    return low;
  }

  getVisibleRange(scrollTop, viewportHeight, overscan = 3) {
    const count = this.#heights.length;
    if (count === 0) {
      return { startIndex: 0, endIndex: -1, offsetTop: 0, bottomSpacerHeight: 0, totalHeight: 0 };
    }

    const totalHeight = this.#offsets[count];
    const clampedScroll = Math.max(0, Math.min(scrollTop, totalHeight));
    const viewportBottom = clampedScroll + viewportHeight;

    const firstVisible = this.#findIndexAtOffset(clampedScroll);
    let lastVisible = this.#findIndexAtOffset(viewportBottom);
    // Avoid off-by-one when viewportBottom lands exactly on a row's top edge
    if (lastVisible > firstVisible && this.#offsets[lastVisible] >= viewportBottom) {
      lastVisible--;
    }

    const startIndex = Math.max(0, firstVisible - overscan);
    const endIndex = Math.min(count - 1, lastVisible + overscan);

    return {
      startIndex,
      endIndex,
      offsetTop: this.#offsets[startIndex], // top spacer height / translateY(offsetTop)
      bottomSpacerHeight: totalHeight - this.#offsets[endIndex + 1],
      totalHeight,
    };
  }
}

const engine = new VirtualListEngine(Array.from({ length: 100_000 }, (_, i) => (i % 3 === 0 ? 72 : 48)));
engine.getVisibleRange(12_000, 600, 2); // O(log n) lookup — renders ~15 DOM nodes instead of 100k!
```

**Why it's tricky & edge cases:**
- **Why O(log n) matters:** scanning 100,000 rows linearly on every 60fps scroll frame drops frames; storing cumulative `Float64Array` prefix sums lets binary search find `startIndex` and `endIndex` in ~17 comparisons.
- **Overscan buffer:** rendering 2–5 extra rows above and below the viewport prevents white flashes during fast trackpad/wheel scrolling.
- **Real-world follow-up:** if heights change frequently at the top of huge lists, swap the prefix array for a **Fenwick Tree (Binary Indexed Tree)** to get O(log n) height updates *and* O(log n) offset lookups.

---

### 🔴 P11. Reactive store with derived selectors and microtask batching

> **Status:** ⬜ Not Reviewed

**Problem:** Build a minimal reactive state store (like Zustand / Angular Signals) that supports fine-grained slice subscriptions, `WeakMap`-safe memoized derived selectors, and microtask batching so updating 3 fields in one action notifies subscribers **only once** (glitch-free).

**Answer:**
```javascript
function createStore(initialState) {
  let state = initialState;
  const listeners = new Set(); // { selector, equalityFn, lastSlice, callback }
  let flushScheduled = false;

  function notifyAll() {
    flushScheduled = false;
    for (const sub of [...listeners]) {
      if (!listeners.has(sub)) continue; // skip if unsubscribed by an earlier listener
      const nextSlice = sub.selector(state);
      if (!sub.equalityFn(sub.lastSlice, nextSlice)) {
        sub.lastSlice = nextSlice;
        sub.callback(nextSlice);
      }
    }
  }

  return {
    getState: () => state,

    setState(updater) {
      const partial = typeof updater === "function" ? updater(state) : updater;
      if (partial == null || Object.is(partial, state)) return;
      state = { ...state, ...partial };

      // Batch synchronous updates into a single microtask notification
      if (!flushScheduled) {
        flushScheduled = true;
        queueMicrotask(notifyAll);
      }
    },

    subscribe(selector, callback, equalityFn = Object.is) {
      const sub = { selector, equalityFn, lastSlice: selector(state), callback };
      listeners.add(sub);
      return () => listeners.delete(sub);
    },
  };
}

// Memoized selector: WeakMap for object inputs (GC-safe), 1-slot cache for primitives
function createSelector(inputSelector, projector) {
  const objCache = new WeakMap();
  let hasPrim = false, lastPrim, lastResult;
  return (state) => {
    const input = inputSelector(state);
    if (typeof input === "object" && input !== null) {
      if (objCache.has(input)) return objCache.get(input);
      const res = projector(input);
      objCache.set(input, res);
      return res;
    }
    if (hasPrim && Object.is(input, lastPrim)) return lastResult;
    hasPrim = true;
    lastPrim = input;
    return (lastResult = projector(input));
  };
}

// Usage: updating items AND taxRate synchronously fires the total subscriber only ONCE!
const cartStore = createStore({ items: [{ price: 20, qty: 2 }], taxRate: 0.1 });
const selectSubtotal = createSelector(
  (s) => s.items,
  (items) => items.reduce((sum, i) => sum + i.price * i.qty, 0)
);
const selectTotal = (s) => +(selectSubtotal(s) * (1 + s.taxRate)).toFixed(2);
const unsubscribe = cartStore.subscribe(selectTotal, (total) => console.log("Total:", total));
```

**Why it's tricky & edge cases:**
- **Glitch-free microtask batching:** if an action calls `setState({ items })` and then `setState({ taxRate })`, queuing `notifyAll` in `queueMicrotask` prevents subscribers from rendering an inconsistent half-updated state.
- **Preventing selector memory leaks:** caching derived results in a `WeakMap` keyed by `state.items` automatically frees old computed values as soon as `state.items` is replaced.

---

### 🔴 P12. Auto-reconnecting WebSocket client with heartbeat and buffering

> **Status:** ⬜ Not Reviewed

**Problem:** Build a resilient WebSocket client for a chat or live trading UI that detects silent half-open disconnects via ping/pong heartbeats, reconnects with jittered exponential backoff, buffers outbound messages while offline, and ignores events from stale sockets.

**Answer:**
```javascript
class ResilientSocket {
  #url;
  #socket = null;
  #closedByUser = false;
  #attempt = 0;
  #outbox = [];
  #pingTimer = null;
  #pongTimeout = null;
  #reconnectTimer = null;

  constructor(url, { onMessage, onStatusChange, onError, maxOutbox = 100 } = {}) {
    this.#url = url;
    Object.assign(this, { onMessage, onStatusChange, onError, maxOutbox });
    this.#connect();
  }

  #connect() {
    this.onStatusChange?.("connecting");
    const ws = (this.#socket = new WebSocket(this.#url));

    ws.onopen = () => {
      if (ws !== this.#socket) return; // ignore stale socket
      this.#attempt = 0;
      this.onStatusChange?.("open");
      this.#startHeartbeat(ws);
      while (this.#outbox.length > 0 && ws.readyState === WebSocket.OPEN) {
        ws.send(this.#outbox.shift());
      }
    };

    ws.onmessage = (event) => {
      if (ws !== this.#socket) return;
      if (event.data === "pong") return clearTimeout(this.#pongTimeout);
      try {
        this.onMessage?.(JSON.parse(event.data));
      } catch (err) {
        this.onError?.(err); // report malformed frames without crashing socket handler
      }
    };

    ws.onclose = () => {
      if (ws !== this.#socket) return; // stale socket closed after a newer one opened
      this.#stopHeartbeat();
      this.onStatusChange?.("closed");
      if (!this.#closedByUser) this.#scheduleReconnect();
    };

    ws.onerror = (err) => {
      if (ws !== this.#socket) return;
      this.onError?.(err);
      ws.close(); // triggers onclose uniformly
    };
  }

  #startHeartbeat(ws) {
    this.#stopHeartbeat();
    this.#pingTimer = setInterval(() => {
      if (ws.readyState !== WebSocket.OPEN) return;
      ws.send("ping");
      // Force close if server doesn't reply with "pong" within 5s (silent dead connection)
      this.#pongTimeout = setTimeout(() => ws.close(), 5_000);
    }, 20_000);
  }

  #stopHeartbeat() {
    clearInterval(this.#pingTimer);
    clearTimeout(this.#pongTimeout);
  }

  #scheduleReconnect() {
    const base = Math.min(30_000, 500 * 2 ** this.#attempt++);
    const delay = base * (0.5 + Math.random() * 0.5); // jitter avoids reconnect thundering herd
    this.#reconnectTimer = setTimeout(() => this.#connect(), delay);
  }

  send(payload) {
    const serialized = JSON.stringify(payload);
    if (this.#socket?.readyState === WebSocket.OPEN) {
      this.#socket.send(serialized);
      return true;
    }
    if (this.#outbox.length >= this.maxOutbox) {
      this.onError?.(new Error("Outbox full — message dropped"));
      return false;
    }
    this.#outbox.push(serialized);
    return true;
  }

  close() {
    this.#closedByUser = true;
    clearTimeout(this.#reconnectTimer);
    this.#stopHeartbeat();
    this.#socket?.close();
  }
}
```

**Why it's tricky & edge cases:**
- **Half-open TCP connections:** browsers often don't fire `onclose` for minutes when a user loses Wi-Fi or enters a tunnel — the ping/pong timeout actively detects dead connections and forces a clean reconnect.
- **Stale socket guard (`ws !== this.#socket`):** stops an old socket's delayed `onclose` event from accidentally killing a healthy replacement socket.

---

### 🔴 P13. Safe nested form/i18n helper (prototype-pollution guard)

> **Status:** ⬜ Not Reviewed

**Problem:** Build two production helpers that come up often for security and edge cases: (1) dynamic `get`/`set` for nested form paths like `"passengers[0].passport.number"` that blocks **prototype pollution**, and (2) `flatten`/`unflatten` for nested i18n JSON bundles.

**Answer:**
```javascript
const BLOCKED_KEYS = new Set(["__proto__", "constructor", "prototype"]);

function parsePath(path) {
  if (Array.isArray(path)) return path.map(String);
  return [...String(path).matchAll(/\[(['"])(.*?)\1\]|\[([^\]]+)\]|([^.[\]]+)/g)]
    .map((m) => m[2] ?? m[3] ?? m[4]);
}

function safeGet(obj, path, fallback) {
  let cur = obj;
  for (const key of parsePath(path)) {
    if (cur == null || BLOCKED_KEYS.has(key) || !Object.hasOwn(cur, key)) return fallback;
    cur = cur[key];
  }
  return cur === undefined ? fallback : cur;
}

function safeSet(obj, path, value) {
  if (obj == null || typeof obj !== "object") return obj;
  const keys = parsePath(path);
  let cur = obj;

  for (let i = 0; i < keys.length; i++) {
    const key = keys[i];
    if (BLOCKED_KEYS.has(key)) throw new Error(`Blocked unsafe path segment: ${key}`);
    if (i === keys.length - 1) {
      cur[key] = value;
    } else {
      // Check Object.hasOwn so we never descend into or mutate inherited prototype objects
      if (!Object.hasOwn(cur, key) || cur[key] == null || typeof cur[key] !== "object") {
        cur[key] = /^\d+$/.test(keys[i + 1]) ? [] : {};
      }
      cur = cur[key];
    }
  }
  return obj;
}

function flattenMessages(obj, prefix = "", out = {}) {
  for (const [key, value] of Object.entries(obj)) {
    const nextKey = prefix ? `${prefix}.${key}` : key;
    const isNested = value !== null && typeof value === "object" && !Array.isArray(value) && !(value instanceof Date);
    if (isNested && Object.keys(value).length > 0) flattenMessages(value, nextKey, out);
    else out[nextKey] = value;
  }
  return out;
}

function unflattenMessages(flat) {
  const out = {};
  for (const [path, value] of Object.entries(flat)) safeSet(out, path, value);
  return out;
}

const booking = {};
safeSet(booking, "passengers[0].passport.number", "A123456");
safeGet(booking, "passengers[0].passport.number"); // "A123456"
// safeSet(booking, "__proto__.isAdmin", true); // ❌ Throws — blocks prototype pollution!

const flat = flattenMessages({ auth: { login: { title: "Sign in", cta: "Continue" } } });
// { "auth.login.title": "Sign in", "auth.login.cta": "Continue" }
unflattenMessages(flat);
// { auth: { login: { title: "Sign in", cta: "Continue" } } }
```

**Why it's tricky & edge cases:**
- **Prototype pollution defense:** if a query string or form payload contains `"__proto__.isAdmin=true"`, a naive `set()` mutates `Object.prototype.isAdmin = true` for the entire app! Blocking `__proto__`, `constructor`, and `prototype` closes that attack vector.
- **Creating arrays vs objects automatically:** checking `/^\d+$/` on `keys[i + 1]` makes sure `"passengers[0].name"` builds an array `passengers: [{ name }]` instead of `{ "0": { name } }`.
