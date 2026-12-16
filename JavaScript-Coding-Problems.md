# 🚀 JavaScript Coding Interview Problems

> 🔴 Advanced & Tricky Only — Real-World Production Problems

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

### 🔴 Browser, Real-Time & Micro-Frontends (4)

- [🔴 P12 - Cross-tab leader election and state sync (`BroadcastChannel`)](#-p12-cross-tab-leader-election-and-state-sync-broadcastchannel)
- [🔴 P13 - Auto-reconnecting WebSocket client with heartbeat and buffering](#-p13-auto-reconnecting-websocket-client-with-heartbeat-and-buffering)
- [🔴 P14 - Micro-frontend event bus (error isolation + sticky replay)](#-p14-micro-frontend-event-bus-error-isolation--sticky-replay)
- [🔴 P15 - Safe nested form/i18n helper (prototype-pollution guard)](#-p15-safe-nested-formi18n-helper-prototype-pollution-guard)

---

## Coding Problems

### 🔴 P1. Auth token refresh interceptor (single-flight 401 queue)

**Problem:** When an access token expires while 5 dashboard requests run in parallel, trigger **only one** `/auth/refresh` call, pause the other 4 requests, replay all 5 with the new token, avoid infinite retry loops, and force logout if refresh fails.

**Answer:**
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

    const res = await send(getToken());
    if (res.status !== 401 || options._retried) {
      return res; // prevent infinite loop if the retried request also returns 401
    }

    const newToken = await ensureFreshToken();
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
- **Single-flight locking:** storing `refreshPromise` synchronously before any `await` guarantees concurrent `401` responses all await the exact same refresh call instead of triggering a refresh storm (which breaks rotating refresh tokens!).
- **Preventing infinite loops:** the `_retried` guard ensures a permanently unauthorized endpoint (like wrong permissions returning `401`) never loops forever.
- **Clearing `refreshPromise` in `finally`:** ensures the *next* expiration 15 minutes later starts a fresh refresh call rather than returning the stale resolved token forever.

---

### 🔴 P2. Search-as-you-type autocomplete client (debounce + race guard + cache)

**Problem:** Build a search client for an autocomplete input that debounces typing, cancels in-flight requests with `AbortController` so slower older responses never overwrite newer results, caches recent queries, and cleans up on unmount.

**Answer:**
```javascript
function createSearchClient(fetchResults, { delayMs = 250, cacheTtlMs = 30_000 } = {}) {
  let timer = null;
  let controller = null;
  let latestSeq = 0; // protects against races even if fetchResults ignores `signal`
  const cache = new Map(); // query -> { data, expiresAt }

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

    onLoading?.(true);
    timer = setTimeout(async () => {
      timer = null;
      controller = new AbortController();
      const { signal } = controller;

      try {
        const data = await fetchResults(query, { signal });
        if (seq !== latestSeq || signal.aborted) return; // drop stale response
        cache.set(query, { data, expiresAt: Date.now() + cacheTtlMs });
        onSuccess?.(data);
      } catch (err) {
        if (err?.name === "AbortError" || seq !== latestSeq) return;
        onError?.(err);
      } finally {
        if (seq === latestSeq) onLoading?.(false);
      }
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
- **Dual race protection (`AbortController` + `latestSeq`):** `AbortController` saves bandwidth by canceling old HTTP requests, while `latestSeq` guarantees stale data never reaches the UI even if a mock/SDK ignores `signal`.
- **Empty query edge case:** clearing the input must immediately cancel any pending debounced request so results for `"react"` don't pop in after the user cleared the box!
- **Ignoring `AbortError`:** canceling a superseded request is expected behavior and must not trigger `onError` or flash an error banner.

---

### 🔴 P3. In-flight request deduplicator and SWR cache (with O(1) LRU)

**Problem:** Build a data-fetching cache (like TanStack Query / SWR) where 3 widgets requesting `"/api/user/42"` simultaneously share **one** HTTP call, stale cached entries are returned immediately while revalidating in the background, and memory stays bounded via O(1) LRU eviction.

**Answer:**
```javascript
class SwrCache {
  #maxEntries;
  #cache = new Map(); // key -> { value, staleAt, expiresAt } (Map keeps LRU order)
  #inflight = new Map(); // key -> Promise

  constructor({ maxEntries = 100 } = {}) {
    this.#maxEntries = maxEntries;
  }

  #getEntry(key) {
    if (!this.#cache.has(key)) return undefined;
    const entry = this.#cache.get(key);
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
    }
    this.#cache.set(key, {
      value,
      staleAt: now + staleTimeMs,
      expiresAt: now + ttlMs,
    });
  }

  #revalidate(key, fetcher, opts) {
    if (this.#inflight.has(key)) return this.#inflight.get(key);

    const promise = Promise.resolve()
      .then(() => fetcher())
      .then((data) => {
        this.#setEntry(key, data, opts);
        return data;
      })
      .finally(() => {
        this.#inflight.delete(key); // always clear on both resolve and reject
      });

    this.#inflight.set(key, promise);
    return promise;
  }

  async query(key, fetcher, { staleTimeMs = 5_000, ttlMs = 60_000, onUpdate } = {}) {
    const now = Date.now();
    const entry = this.#getEntry(key);

    if (entry && now < entry.expiresAt) {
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
    this.#cache.delete(key);
  }
}

// Usage: 3 widgets mount together -> only 1 GET /api/users/42 runs!
const store = new SwrCache({ maxEntries: 200 });
const loadUser = (id) => store.query(`user:${id}`, () => fetch(`/api/users/${id}`).then((r) => r.json()));
```

**Why it's tricky & edge cases:**
- **Never cache failed promises permanently:** clearing `#inflight` in `.finally()` ensures a failed network request can be retried on the next call instead of locking the key into a permanent rejection.
- **Two timestamps (`staleAt` vs `expiresAt`):** fresh data avoids network calls; stale-but-unexpired data renders instantly while silently refreshing; expired data blocks until fresh data arrives.
- **Bounded memory:** using `Map` insertion order gives O(1) LRU eviction without a manual doubly linked list.

---

### 🔴 P4. Bulk file upload manager (concurrency pool + retry + progress)

**Problem:** Upload an array of files with at most `concurrency` uploads active at once, per-file exponential backoff + jitter on transient failures (`429`/`5xx`), live aggregate progress reporting, and individual or cancel-all support.

**Answer:**
```javascript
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
    onProgress?.({ loaded, total: totalBytes, percent: Math.round((loaded / totalBytes) * 100) });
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
        const delay = Math.min(8_000, 300 * 2 ** attempt) * (0.5 + Math.random() * 0.5);
        await new Promise((res) => setTimeout(res, delay));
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
        results[idx] = { status: "rejected", file: files[idx].name, reason };
      }
    }
  }

  const workerCount = Math.min(concurrency, files.length);
  await Promise.all(Array.from({ length: workerCount }, worker));
  return results;
}
```

**Why it's tricky & edge cases:**
- **Partial failure isolation:** unlike naive `Promise.all`, one bad file (`413 Payload Too Large`) shouldn't throw away 49 successful uploads — each slot records `{ status: "fulfilled" | "rejected" }`.
- **Progress rollback on retry:** resetting `bytesLoaded[idx] = 0` before retrying prevents overall progress from exceeding 100% or getting stuck at 99%.
- **Zero idle worker slots:** spawning `concurrency` persistent workers pulling from `nextIndex++` keeps the upload pipeline completely saturated.

---

### 🔴 P5. Resilient `fetch` client (timeout + backoff + circuit breaker)

**Problem:** Build an HTTP client wrapper that enforces a per-request timeout, retries transient failures with jittered backoff, and opens a 3-state **circuit breaker** (`CLOSED` → `OPEN` → `HALF_OPEN`) when a backend service is repeatedly failing.

**Answer:**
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

  async request(url, options = {}) {
    if (!this.#canExecute()) {
      throw new Error("Circuit breaker is OPEN — failing fast");
    }

    let lastErr;
    for (let attempt = 0; attempt <= this.retries; attempt++) {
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
        if (attempt < this.retries) {
          const wait = 200 * 2 ** attempt * (0.5 + Math.random() * 0.5);
          await new Promise((r) => setTimeout(r, wait));
        }
      }
    }

    this.#recordFailure();
    throw lastErr;
  }
}
```

**Why it's tricky & edge cases:**
- **Don't trip the breaker on `4xx` or caller aborts:** a `404 Not Found` or user-triggered `AbortError` does not mean the server is down — only timeouts, network errors, `429`, and `5xx` count as service failures.
- **Single probe in `HALF_OPEN`:** `#halfOpenProbeInFlight` stops 100 waiting clients from slamming a barely-recovered service simultaneously when the cooldown expires.
- **`AbortSignal.any([callerSignal, timeoutSignal])`:** cleanly combines caller cancellation with per-attempt timeouts.

---

### 🔴 P6. Offline action queue with ordered sync and coalescing

**Problem:** In an offline-capable app (like notes, tasks, or field checklists), queue user mutations in `localStorage` while offline, coalesce repeated updates to the same entity, and replay them **strictly in order** with idempotency keys when connectivity returns.

**Answer:**
```javascript
class OfflineMutationQueue {
  #storageKey;
  #syncFn;
  #flushing = false;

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
    localStorage.setItem(this.#storageKey, JSON.stringify(queue));
  }

  enqueue({ entityId, type, payload }) {
    const queue = this.#load();
    const idempotencyKey = crypto.randomUUID();

    // Coalesce consecutive UPDATE mutations for the same entity (keep only latest payload)
    if (type === "UPDATE") {
      const existingIdx = queue.findIndex((m) => m.entityId === entityId && m.type === "UPDATE");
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

    // If entity is deleted while its CREATE is still unsent, drop both!
    if (type === "DELETE") {
      const createIdx = queue.findIndex((m) => m.entityId === entityId && m.type === "CREATE");
      if (createIdx !== -1) {
        const cleaned = queue.filter((m) => m.entityId !== entityId);
        this.#save(cleaned);
        return;
      }
    }

    queue.push({ entityId, type, payload, idempotencyKey, createdAt: Date.now() });
    this.#save(queue);
  }

  async flush() {
    if (this.#flushing || !navigator.onLine) return;
    this.#flushing = true;

    try {
      while (navigator.onLine) {
        const queue = this.#load();
        if (queue.length === 0) break;

        const next = queue[0];
        try {
          await this.#syncFn(next); // server uses `next.idempotencyKey` to prevent duplicate writes
          const latest = this.#load();
          latest.shift(); // remove ONLY after server confirms success
          this.#save(latest);
        } catch (err) {
          if (err?.status >= 400 && err?.status < 500 && err?.status !== 409) {
            // Permanent client error: quarantine/drop so it doesn't poison the head of the queue
            const latest = this.#load();
            latest.shift();
            this.#save(latest);
          } else {
            break; // network/5xx/conflict: stop to preserve strict FIFO order
          }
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
- **Head-of-line poison pill:** conversely, a permanent `400`/`422` validation error must be moved to a dead-letter store or dropped so it doesn't block every future sync forever.
- **Idempotency keys:** if the server succeeds but the response drops mid-flight, replaying the same `idempotencyKey` prevents duplicate records.

---

### 🔴 P7. Undo / redo history manager for a rich editor or canvas

**Problem:** Implement an undo/redo history manager with a bounded stack size, transaction batching (grouping rapid typing or drag events into one undo step), and circular-safe snapshots so subsequent mutations never corrupt past states.

**Answer:**
```javascript
function cloneSnapshot(value, seen = new WeakMap()) {
  if (value === null || typeof value !== "object") return value;
  if (seen.has(value)) return seen.get(value);
  if (value instanceof Date) return new Date(value.getTime());
  if (value instanceof Map) {
    const out = new Map();
    seen.set(value, out);
    value.forEach((v, k) => out.set(cloneSnapshot(k, seen), cloneSnapshot(v, seen)));
    return out;
  }
  if (value instanceof Set) {
    const out = new Set();
    seen.set(value, out);
    value.forEach((v) => out.add(cloneSnapshot(v, seen)));
    return out;
  }
  const out = Array.isArray(value) ? [] : Object.create(Object.getPrototypeOf(value));
  seen.set(value, out);
  for (const key of Reflect.ownKeys(value)) out[key] = cloneSnapshot(value[key], seen);
  return out;
}

class HistoryManager {
  #past = [];
  #present;
  #future = [];
  #maxSize;
  #lastPushAt = 0;

  constructor(initialState, { maxSize = 100 } = {}) {
    this.#present = cloneSnapshot(initialState);
    this.#maxSize = maxSize;
  }

  get state() {
    return cloneSnapshot(this.#present); // return copy so callers can't mutate internal history
  }

  push(nextState, { coalesceMs = 0 } = {}) {
    const now = Date.now();
    const shouldMergeWithLast = coalesceMs > 0 && now - this.#lastPushAt < coalesceMs && this.#past.length > 0;

    if (!shouldMergeWithLast) {
      this.#past.push(this.#present);
      if (this.#past.length > this.#maxSize) this.#past.shift(); // evict oldest
    }

    this.#present = cloneSnapshot(nextState);
    this.#future = []; // any new edit invalidates redo branch
    this.#lastPushAt = now;
  }

  undo() {
    if (this.#past.length === 0) return this.state;
    this.#future.push(this.#present);
    this.#present = this.#past.pop();
    this.#lastPushAt = 0;
    return this.state;
  }

  redo() {
    if (this.#future.length === 0) return this.state;
    this.#past.push(this.#present);
    this.#present = this.#future.pop();
    this.#lastPushAt = 0;
    return this.state;
  }
}

// Usage: rapid typing within 500ms groups into one undo step
const history = new HistoryManager({ title: "Draft", blocks: [] }, { maxSize: 50 });
history.push({ title: "Draft 1", blocks: [] }, { coalesceMs: 500 });
```

**Why it's tricky & edge cases:**
- **Defending against shared references:** cloning on both `push` AND `state` read prevents callers from mutating an object in-place and silently corrupting old history entries (in real apps, prefer `structuredClone()` or Immer patches when state is large).
- **Coalescing bursts:** passing `coalesceMs: 500` lets dragging a shape 60 times/second or typing a word collapse into a single clean Undo step instead of 60 tiny steps.
- **Invalidating redo:** any new `push()` clears `#future` so timeline branches never get tangled.

---

### 🔴 P8. Dirty-form tracker and minimal `PATCH` diff generator

**Problem:** Given an initial form object loaded from an API and the user's edited form object (containing nested objects, arrays, `Date`s, `NaN`, and deleted keys), check whether the form is dirty and produce the minimal `PATCH` payload containing **only changed fields**.

**Answer:**
```javascript
function deepEqual(a, b, seen = new Map()) {
  if (Object.is(a, b)) return true; // handles NaN === NaN and identical refs
  if (a === null || b === null || typeof a !== "object" || typeof b !== "object") return false;
  if (Array.isArray(a) !== Array.isArray(b)) return false;
  if (a instanceof Date && b instanceof Date) return Object.is(a.getTime(), b.getTime());

  if (seen.get(a)?.has(b)) return true;
  if (!seen.has(a)) seen.set(a, new Set());
  seen.get(a).add(b);

  const keysA = Object.keys(a);
  const keysB = Object.keys(b);
  if (keysA.length !== keysB.length) return false;

  return keysA.every((k) => Object.hasOwn(b, k) && deepEqual(a[k], b[k], seen));
}

function getPatchDiff(initial, current) {
  if (deepEqual(initial, current)) return null; // form is clean

  // Arrays and built-ins are replaced wholesale in JSON Merge Patch
  if (
    initial === null || current === null ||
    typeof initial !== "object" || typeof current !== "object" ||
    Array.isArray(initial) || Array.isArray(current) ||
    initial instanceof Date || current instanceof Date
  ) {
    return current;
  }

  const patch = {};
  const allKeys = new Set([...Object.keys(initial), ...Object.keys(current)]);

  for (const key of allKeys) {
    if (!Object.hasOwn(current, key)) {
      patch[key] = null; // RFC 7396 JSON Merge Patch convention for deleted keys
    } else if (!Object.hasOwn(initial, key)) {
      patch[key] = current[key];
    } else {
      const childDiff = getPatchDiff(initial[key], current[key]);
      if (childDiff !== null) patch[key] = childDiff;
    }
  }

  return Object.keys(patch).length > 0 ? patch : null;
}

const saved = { name: "Ada", address: { city: "London", zip: "E1" }, tags: ["vip"] };
const edited = { name: "Ada", address: { city: "Cairo", zip: "E1" }, tags: ["vip"] };
getPatchDiff(saved, edited); // { address: { city: "Cairo" } } — only what changed!
```

**Why it's tricky & edge cases:**
- **Arrays vs objects in `PATCH`:** sending partial object diffs is safe, but arrays should usually be sent in full (because index-based array patching breaks when items are reordered or deleted).
- **Distinguishing `{ phone: undefined }` from a deleted key:** `Object.hasOwn` ensures keys present with `undefined` aren't falsely treated as equal to missing keys, and deleted keys emit `null` per RFC 7396 JSON Merge Patch.
- **Why `Object.is` matters:** cleared numeric inputs often become `NaN`, and `NaN === NaN` is `false` — without `Object.is`, an untouched `NaN` field marks the form permanently dirty.

---

### 🔴 P9. Batched analytics dispatcher with token-bucket rate limiting

**Problem:** Build a telemetry/analytics client that limits bursty UI events with an **O(1) Token Bucket**, batches events by max count or timer interval, and guarantees unsent events are flushed when the user closes or backgrounds the tab via `visibilitychange` + `navigator.sendBeacon`.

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

  constructor(endpoint, { batchSize = 10, flushIntervalMs = 5_000, burst = 20, ratePerSec = 5 } = {}) {
    this.#endpoint = endpoint;
    this.#batchSize = batchSize;
    this.#flushIntervalMs = flushIntervalMs;
    this.#capacity = burst;
    this.#refillPerSec = ratePerSec;
    this.#tokens = burst;

    // `visibilitychange` is much more reliable than `unload`/`beforeunload` on mobile & bfcache
    if (typeof document !== "undefined") {
      document.addEventListener("visibilitychange", () => {
        if (document.visibilityState === "hidden") this.flush({ useBeacon: true });
      });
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

  track(name, properties = {}) {
    if (!this.#consumeToken()) return false; // drop noisy burst (e.g., scroll/mousemove spam)

    this.#queue.push({ name, properties, ts: Date.now() });
    if (this.#queue.length >= this.#batchSize) {
      this.flush();
    } else if (!this.#timer) {
      this.#timer = setTimeout(() => this.flush(), this.#flushIntervalMs);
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

    if (useBeacon && typeof navigator !== "undefined" && navigator.sendBeacon) {
      const blob = new Blob([body], { type: "application/json" });
      navigator.sendBeacon(this.#endpoint, blob);
      return;
    }

    try {
      const res = await fetch(this.#endpoint, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body,
        keepalive: true, // survives page navigation even without sendBeacon
      });
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
    } catch {
      // Re-queue failed batch at the front (capped so offline errors don't leak memory)
      this.#queue.unshift(...batch);
      if (this.#queue.length > 500) this.#queue.length = 500;
    }
  }
}
```

**Why it's tricky & edge cases:**
- **Why `visibilitychange` + `sendBeacon` / `fetch({ keepalive: true })`:** `beforeunload` / `unload` break the browser's Back-Forward Cache (bfcache) and often don't fire on mobile tab switches; `visibilityState === "hidden"` fires reliably.
- **Re-queue cap on failure:** if the analytics server goes down, capping `#queue` at 500 prevents unbounded memory growth in long-lived SPA tabs.

---

### 🔴 P10. Virtual list window calculator (100k variable-height rows)

**Problem:** Given 100,000 rows with **variable heights**, the current `scrollTop`, and `viewportHeight`, calculate the exact visible `[startIndex, endIndex]` slice (with overscan buffer) and top/bottom spacer heights in **O(log n)** time using prefix sums and binary search.

**Answer:**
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
      return { startIndex: 0, endIndex: -1, offsetTop: 0, totalHeight: 0 };
    }

    const clampedScroll = Math.max(0, Math.min(scrollTop, this.#offsets[count]));
    const firstVisible = this.#findIndexAtOffset(clampedScroll);
    const lastVisible = this.#findIndexAtOffset(clampedScroll + viewportHeight);

    const startIndex = Math.max(0, firstVisible - overscan);
    const endIndex = Math.min(count - 1, lastVisible + overscan);

    return {
      startIndex,
      endIndex,
      offsetTop: this.#offsets[startIndex], // apply as transform: translateY(offsetTop)
      totalHeight: this.#offsets[count],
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
      const next = { ...state, ...partial };
      if (Object.is(next, state)) return;
      state = next;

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

// Reference-equality memoized selector (like Redux reselect — uses WeakMap so old state is GC'd)
function createSelector(inputSelector, projector) {
  const cache = new WeakMap();
  return (state) => {
    const input = inputSelector(state);
    if (typeof input === "object" && input !== null) {
      if (cache.has(input)) return cache.get(input);
      const computed = projector(input);
      cache.set(input, computed);
      return computed;
    }
    return projector(input);
  };
}

// Usage: updating price AND tax synchronously fires the total subscriber only ONCE!
const cartStore = createStore({ items: [{ price: 20, qty: 2 }], taxRate: 0.1 });
const selectSubtotal = createSelector(
  (s) => s.items,
  (items) => items.reduce((sum, i) => sum + i.price * i.qty, 0)
);
const unsubscribe = cartStore.subscribe(selectSubtotal, (sub) => console.log("Subtotal:", sub));
```

**Why it's tricky & edge cases:**
- **Glitch-free microtask batching:** if an action calls `setState({ items })` and then `setState({ taxRate })`, queuing `notifyAll` in `queueMicrotask` prevents subscribers from rendering an inconsistent half-updated state.
- **Preventing selector memory leaks:** caching derived results in a `WeakMap` keyed by `state.items` automatically frees old computed values as soon as `state.items` is replaced.

---

### 🔴 P12. Cross-tab leader election and state sync (`BroadcastChannel`)

**Problem:** Sync critical state (like logout or shopping cart changes) across all open browser tabs, and elect a **single leader tab** to own a shared WebSocket/polling loop — automatically failing over to another tab when the leader closes.

**Answer:**
```javascript
class CrossTabCoordinator {
  #tabId = crypto.randomUUID();
  #channel;
  #isLeader = false;
  #leaderId = null;
  #lastLeaderPing = 0;
  #heartbeatTimer = null;
  #watchdogTimer = null;

  constructor(channelName, { onLeaderChange, onStateSync } = {}) {
    this.onLeaderChange = onLeaderChange;
    this.onStateSync = onStateSync;
    this.#channel = new BroadcastChannel(channelName);
    this.#channel.onmessage = ({ data }) => this.#handleMessage(data);

    // Release leadership cleanly when tab closes
    window.addEventListener("pagehide", () => {
      if (this.#isLeader) this.#channel.postMessage({ type: "LEADER_RESIGN", tabId: this.#tabId });
      this.destroy();
    });

    this.#startElection();
  }

  #setLeader(isLeader, leaderId) {
    const changed = this.#isLeader !== isLeader;
    this.#isLeader = isLeader;
    this.#leaderId = leaderId;
    if (changed) this.onLeaderChange?.(isLeader);
  }

  #startElection() {
    this.#lastLeaderPing = Date.now();
    this.#channel.postMessage({ type: "ELECTION_CLAIM", tabId: this.#tabId });

    // If no higher-priority leader responds within 300ms, assume leadership
    setTimeout(() => {
      if (!this.#leaderId) this.#becomeLeader();
    }, 300);

    // Watchdog: detect crashed/frozen leader tabs that never fired pagehide
    this.#watchdogTimer = setInterval(() => {
      if (!this.#isLeader && Date.now() - this.#lastLeaderPing > 4_000) {
        this.#leaderId = null;
        this.#becomeLeader();
      }
    }, 1_500);
  }

  #becomeLeader() {
    this.#setLeader(true, this.#tabId);
    this.#channel.postMessage({ type: "LEADER_HEARTBEAT", tabId: this.#tabId });
    clearInterval(this.#heartbeatTimer);
    this.#heartbeatTimer = setInterval(() => {
      this.#channel.postMessage({ type: "LEADER_HEARTBEAT", tabId: this.#tabId });
    }, 1_500);
  }

  #handleMessage(msg) {
    if (msg.type === "STATE_SYNC") {
      this.onStateSync?.(msg.payload);
      return;
    }
    if (msg.type === "LEADER_HEARTBEAT") {
      this.#lastLeaderPing = Date.now();
      // Split-brain tie-breaker: lexicographically smaller tabId wins deterministically
      if (this.#isLeader && msg.tabId < this.#tabId) {
        clearInterval(this.#heartbeatTimer);
        this.#setLeader(false, msg.tabId);
      } else if (!this.#isLeader) {
        this.#setLeader(false, msg.tabId);
      }
    } else if (msg.type === "LEADER_RESIGN" && msg.tabId === this.#leaderId) {
      this.#leaderId = null;
      this.#startElection();
    }
  }

  broadcastState(payload) {
    this.#channel.postMessage({ type: "STATE_SYNC", payload });
  }

  destroy() {
    clearInterval(this.#heartbeatTimer);
    clearInterval(this.#watchdogTimer);
    this.#channel.close();
  }
}
```

**Why it's tricky & edge cases:**
- **Split-brain tie-breaking:** if two tabs open simultaneously and both claim leadership, comparing `msg.tabId < this.#tabId` deterministically forces one tab to step down without endless election loops.
- **Crashed tab detection:** `pagehide` handles normal tab closes, while the heartbeat watchdog catches hard crashes or killed processes.
- **Modern browser shortcut:** in browsers supporting the **Web Locks API**, `navigator.locks.request("ws-leader", () => new Promise(() => {}))` provides built-in OS-level leader election with instant automatic failover on crash!

---

### 🔴 P13. Auto-reconnecting WebSocket client with heartbeat and buffering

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

  constructor(url, { onMessage, onStatusChange, maxOutbox = 100 } = {}) {
    this.#url = url;
    this.onMessage = onMessage;
    this.onStatusChange = onStatusChange;
    this.maxOutbox = maxOutbox;
    this.#connect();
  }

  #connect() {
    this.onStatusChange?.("connecting");
    const ws = new WebSocket(this.#url);
    this.#socket = ws;

    ws.onopen = () => {
      if (ws !== this.#socket) return; // ignore stale socket
      this.#attempt = 0;
      this.onStatusChange?.("open");
      this.#startHeartbeat(ws);

      // Flush buffered outbound messages in order
      while (this.#outbox.length > 0 && ws.readyState === WebSocket.OPEN) {
        ws.send(this.#outbox.shift());
      }
    };

    ws.onmessage = (event) => {
      if (ws !== this.#socket) return;
      if (event.data === "pong") {
        clearTimeout(this.#pongTimeout);
        return;
      }
      this.onMessage?.(JSON.parse(event.data));
    };

    ws.onclose = () => {
      if (ws !== this.#socket) return; // stale socket closed after a newer one opened
      this.#stopHeartbeat();
      this.onStatusChange?.("closed");
      if (!this.#closedByUser) this.#scheduleReconnect();
    };

    ws.onerror = () => ws.close(); // triggers onclose uniformly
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
    } else if (this.#outbox.length < this.maxOutbox) {
      this.#outbox.push(serialized);
    }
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

### 🔴 P14. Micro-frontend event bus (error isolation + sticky replay)

**Problem:** Build a production event bus connecting independently deployed micro-frontends where: (1) a bug in one widget's listener never crashes other listeners, (2) late-mounting widgets automatically receive the last sticky event (like `"auth:ready"`), and (3) `unsubscribe()` is safe to call repeatedly.

**Answer:**
```javascript
class AppEventBus {
  #listeners = new Map(); // event -> Set<fn>
  #stickyEvents = new Map(); // event -> lastArgs[]
  #onListenerError;

  constructor({ onListenerError = (err, event) => console.error(`[EventBus:${event}]`, err) } = {}) {
    this.#onListenerError = onListenerError;
  }

  on(event, listener, { replay = false } = {}) {
    if (!this.#listeners.has(event)) this.#listeners.set(event, new Set());
    const set = this.#listeners.get(event);
    set.add(listener);

    // Late-mounted widget receives the last sticky payload immediately
    if (replay && this.#stickyEvents.has(event)) {
      this.#invokeSafely(event, listener, this.#stickyEvents.get(event));
    }

    let active = true;
    return () => {
      if (!active) return; // idempotent unsubscribe
      active = false;
      set.delete(listener);
      if (set.size === 0) this.#listeners.delete(event); // prevent empty-key memory leak
    };
  }

  once(event, listener, opts = {}) {
    const unsubscribe = this.on(
      event,
      (...args) => {
        unsubscribe();
        listener(...args);
      },
      opts
    );
    return unsubscribe;
  }

  emit(event, ...args) {
    this.#dispatch(event, args);
  }

  emitSticky(event, ...args) {
    this.#stickyEvents.set(event, args);
    this.#dispatch(event, args);
  }

  #dispatch(event, args) {
    const set = this.#listeners.get(event);
    if (!set) return;
    // Snapshot so listeners unsubscribing mid-emit don't disrupt iteration
    for (const fn of [...set]) {
      this.#invokeSafely(event, fn, args);
    }
  }

  #invokeSafely(event, fn, args) {
    try {
      fn(...args);
    } catch (err) {
      this.#onListenerError(err, event); // isolate failure so remaining widgets still receive event
    }
  }
}

// Usage: shell emits sticky auth once; lazy-loaded billing widget still receives it on mount!
const bus = new AppEventBus();
bus.emitSticky("auth:ready", { userId: "u_42", role: "admin" });
const off = bus.on("auth:ready", (user) => console.log("Billing widget user:", user.userId), { replay: true });
```

**Why it's tricky & edge cases:**
- **Error isolation:** without `try/catch` around each listener, one broken third-party widget throws synchronously inside `emit()` and starves every downstream listener.
- **Sticky replay for lazy routes:** micro-frontends load asynchronously; `emitSticky` + `{ replay: true }` solves the classic "event fired before my chunk loaded" race condition.

---

### 🔴 P15. Safe nested form/i18n helper (prototype-pollution guard)

**Problem:** Build two production utilities frequently tested for security and edge cases: (1) dynamic `get`/`set` for nested form paths like `"passengers[0].passport.number"` that blocks **prototype pollution**, and (2) `flatten`/`unflatten` for nested i18n JSON bundles.

**Answer:**
```javascript
const BLOCKED_KEYS = new Set(["__proto__", "constructor", "prototype"]);

function parsePath(path) {
  if (Array.isArray(path)) return path.map(String);
  const keys = [];
  const re = /\[(['"])(.*?)\1\]|\[([^\]]+)\]|([^.[\]]+)/g;
  for (const match of String(path).matchAll(re)) {
    keys.push(match[2] ?? match[3] ?? match[4]);
  }
  return keys;
}

function safeGet(obj, path, fallback) {
  let cur = obj;
  for (const key of parsePath(path)) {
    if (cur == null) return fallback;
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
      if (cur[key] == null || typeof cur[key] !== "object") {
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
    if (value !== null && typeof value === "object" && !Array.isArray(value) && !(value instanceof Date)) {
      if (Object.keys(value).length === 0) out[nextKey] = value;
      else flattenMessages(value, nextKey, out);
    } else {
      out[nextKey] = value;
    }
  }
  return out;
}

const booking = {};
safeSet(booking, "passengers[0].passport.number", "A123456");
safeGet(booking, "passengers[0].passport.number"); // "A123456"
// safeSet(booking, "__proto__.isAdmin", true); // ❌ Throws — blocks prototype pollution!

flattenMessages({ auth: { login: { title: "Sign in", cta: "Continue" } } });
// { "auth.login.title": "Sign in", "auth.login.cta": "Continue" }
```

**Why it's tricky & edge cases:**
- **Prototype pollution defense:** if a query string or form payload contains `"__proto__.isAdmin=true"`, a naive `set()` mutates `Object.prototype.isAdmin = true` for the entire app! Blocking `__proto__`, `constructor`, and `prototype` closes that attack vector.
- **Creating arrays vs objects automatically:** checking `/^\d+$/` on `keys[i + 1]` ensures `"passengers[0].name"` builds an array `passengers: [{ name }]` rather than `{ "0": { name } }`.
