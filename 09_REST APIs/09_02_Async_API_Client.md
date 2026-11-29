# Async API Client: `httpx`, Retries & Concurrency

> [← Course index](../README.md)

In the [previous lesson](09_01_REST_APIs.md) every request waited for the one before it. That is fine for a handful of calls, but a script that needs 500 pages spends almost all of its time **waiting for the network**, not computing. **Asynchronous** code lets one thread start many requests and wait for all of them at the same time. Two third-party packages do the heavy lifting:

- **`httpx`**: an HTTP client with an API very close to `requests`, plus an **async** client.
- **`tenacity`**: a decorator that retries a function with configurable waits and limits (the `requests` lesson used `Retry` for this; `httpx` has no equivalent for status codes).

```bash
pip install httpx tenacity
```

> 🌐 Like the previous lesson, every example runs against a tiny **local server** (defined in the next section), so it works offline and behaves the same every time. Timings differ slightly on your machine.

> 📓 Code in this lesson is started with `asyncio.run(main())`. In **Jupyter** an event loop is already running, so there you write `await main()` instead of `asyncio.run(main())`.

## A Tiny Local Practice Server

The server answers these endpoints on `BASE` and also **counts how many requests it handles at the same moment** (`load["peak"]`). That lets us *prove* later how many connections a program really opened.

| Endpoint | Behaviour |
|----------|-----------|
| `/posts/<n>` | Takes 0.2 seconds, then returns `{"id": n, "title": "Post n"}` |
| `/missing/<n>` | Always answers **404** |
| `/flaky?key=k&fail=2` | Answers **503** for the first `fail` requests with that key, then **200** |
| `/limited?key=k` | Answers **429** with `Retry-After: 1` on the first request with that key, then **200** |
| `/always503` | Always answers **503** |
| `/items?page=N&limit=L` | 25 items, paginated, with a `next` URL in the JSON body |

<details>
<summary>Show the practice server code (optional reading)</summary>

```python
import json
import threading
import time
from collections import Counter
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from urllib.parse import parse_qs, urlparse

hits = Counter()                       # requests seen per key
lock = threading.Lock()
load = {"active": 0, "peak": 0}        # requests being handled at the same moment


class PracticeHandler(BaseHTTPRequestHandler):
    def log_message(self, *args):
        pass

    def send_json(self, status, body, headers=None):
        raw = json.dumps(body).encode()
        self.send_response(status)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(raw)))
        for key, value in (headers or {}).items():
            self.send_header(key, value)
        self.end_headers()
        self.wfile.write(raw)

    def do_GET(self):
        url = urlparse(self.path)
        q = {k: v[0] for k, v in parse_qs(url.query).items()}
        base = f"http://{self.headers['Host']}"

        if url.path.startswith("/posts/"):
            n = int(url.path.rsplit("/", 1)[1])
            with lock:
                load["active"] += 1
                load["peak"] = max(load["peak"], load["active"])
            time.sleep(0.2)
            with lock:
                load["active"] -= 1
            return self.send_json(200, {"id": n, "title": f"Post {n}"})

        if url.path.startswith("/missing/"):
            return self.send_json(404, {"error": "not found"})

        if url.path == "/flaky":
            hits[q["key"]] += 1
            if hits[q["key"]] <= int(q.get("fail", 2)):
                return self.send_json(503, {"error": "temporarily unavailable"})
            return self.send_json(200, {"status": "ok", "attempt": hits[q["key"]]})

        if url.path == "/limited":
            hits[q["key"]] += 1
            if hits[q["key"]] == 1:
                return self.send_json(429, {"error": "slow down"}, {"Retry-After": "1"})
            return self.send_json(200, {"status": "ok", "attempt": hits[q["key"]]})

        if url.path == "/always503":
            hits["always503"] += 1
            return self.send_json(503, {"error": "down"})

        if url.path == "/items":
            page, limit = int(q.get("page", 1)), int(q.get("limit", 10))
            everything = [{"id": n} for n in range(1, 26)]
            batch = everything[(page - 1) * limit: page * limit]
            has_next = page * limit < len(everything)
            next_url = f"{base}/items?page={page + 1}&limit={limit}" if has_next else None
            return self.send_json(200, {"results": batch, "next": next_url})

        self.send_json(404, {"error": "not found"})


server = ThreadingHTTPServer(("127.0.0.1", 0), PracticeHandler)
threading.Thread(target=server.serve_forever, daemon=True).start()
BASE = f"http://127.0.0.1:{server.server_address[1]}"
print("Practice server is running.")
```

**Output:**

```text
Practice server is running.
```

</details>

## `async` / `await` in One Minute

- `async def` defines a **coroutine function**. Calling it does not run it; it returns a coroutine object.
- `await` runs a coroutine and **pauses it while it waits** (for the network, a timer, …). While one coroutine is paused, others can run.
- `asyncio.run(main())` starts the event loop and runs `main()` to the end. Use it **once**, at the entry point of the program.
- `asyncio.gather(a, b, c)` runs several coroutines **concurrently** and returns their results in the same order.

The classic demonstration uses `asyncio.sleep()`, the async version of `time.sleep()`: three waits of 0.2 seconds take 0.6 seconds one after another, but only 0.2 seconds together.

```python
import asyncio
import time


async def wait_a_bit(name):
    await asyncio.sleep(0.2)
    return name


async def main():
    start = time.perf_counter()
    for name in "abc":                                   # one after another
        await wait_a_bit(name)
    print(f"Sequential: {time.perf_counter() - start:.1f} s")

    start = time.perf_counter()
    results = await asyncio.gather(*(wait_a_bit(n) for n in "abc"))     # all at once
    print(f"Concurrent: {time.perf_counter() - start:.1f} s -> {results}")


asyncio.run(main())
```

**Output:**

```text
Sequential: 0.6 s
Concurrent: 0.2 s -> ['a', 'b', 'c']
```

> ⚠️ A blocking call such as `time.sleep()` or `requests.get()` **inside** a coroutine freezes the whole event loop, and nothing else can run until it returns. In async code use `asyncio.sleep()` and an async HTTP client such as `httpx.AsyncClient`.

## `httpx.AsyncClient` vs `requests`

`httpx` looks familiar on purpose: `get`, `post`, `params=`, `json=`, `headers=`, `raise_for_status()` and `.json()` all work as before. The differences matter, though:

| | `requests` | `httpx` |
|---|-----------|---------|
| Client object | `requests.Session()` | `httpx.Client()` (sync) / `httpx.AsyncClient()` (async) |
| Calling it | `session.get(url)` | `await client.get(url)` for the async client |
| Default timeout | **none** (can wait forever) | **5 seconds** |
| Redirects | followed automatically | **not** followed unless `follow_redirects=True` |
| Retries | `HTTPAdapter(max_retries=Retry(...))` | none for status codes; use `tenacity` (below) |
| Exceptions | `requests.exceptions.*` | `httpx.HTTPStatusError`, `httpx.TimeoutException`, `httpx.NetworkError`, … |

Always create **one** `AsyncClient` with `async with` and share it between requests: it re-uses connections just like a `Session`, and closes them when the block ends. `base_url` lets you write short paths.

```python
import httpx


async def main():
    async with httpx.AsyncClient(base_url=BASE, headers={"Accept": "application/json"}) as client:
        res = await client.get("/posts/1", timeout=10.0)
        res.raise_for_status()
        print(res.status_code, res.json())


asyncio.run(main())
```

**Output:**

```text
200 {'id': 1, 'title': 'Post 1'}
```

Ten requests of 0.2 seconds each show the benefit: sequentially they take about 2 seconds, concurrently about 0.2 seconds.

```python
async def get_post(client, n):
    res = await client.get(f"/posts/{n}")
    res.raise_for_status()
    return res.json()


async def main():
    async with httpx.AsyncClient(base_url=BASE) as client:
        start = time.perf_counter()
        sequential = [await get_post(client, n) for n in range(1, 11)]
        print(f"Sequential: {len(sequential)} posts in {time.perf_counter() - start:.1f} s")

        start = time.perf_counter()
        concurrent = await asyncio.gather(*(get_post(client, n) for n in range(1, 11)))
        print(f"Concurrent: {len(concurrent)} posts in {time.perf_counter() - start:.1f} s")


asyncio.run(main())
```

**Output:**

```text
Sequential: 10 posts in 2.0 s
Concurrent: 10 posts in 0.2 s
```

## Rate Limits & Automatic Retries with `tenacity`

`tenacity` wraps a function in a retry loop. You describe the policy with four building blocks:

| Option | Meaning |
|--------|---------|
| `retry=` | **When** to retry, usually `retry_if_exception(predicate)` |
| `wait=` | **How long** to pause between attempts, e.g. `wait_exponential(multiplier=1, min=2, max=30)` waits 2 s, 4 s, 8 s, … up to 30 s |
| `stop=` | **When to give up**, e.g. `stop_after_attempt(5)` |
| `reraise=True` | When the attempts run out, raise the **original** exception instead of tenacity's `RetryError` |

Only **transient** problems deserve a retry: rate limits (`429`), server errors (`500`, `502`, `503`, `504`) and network timeouts or connection failures. A `404` or `401` will fail again the same way, so retrying it only wastes time.

### Honouring `Retry-After`

A `429` response often carries a **`Retry-After`** header: the number of seconds the server asks you to wait. Waiting for exactly that long beats guessing. The trap is to `asyncio.sleep(retry_after)` inside the function: tenacity would **then add its own exponential wait on top**. The clean solution is a custom `wait` function: it receives the state of the failed attempt, returns the server's `Retry-After` when there is one, and otherwise falls back to exponential backoff.

```python
from tenacity import retry, retry_if_exception, stop_after_attempt, wait_exponential


def is_retryable_error(exc: BaseException) -> bool:
    """Retry on 429 / 5xx answers and on network timeouts or connection problems only."""
    if isinstance(exc, httpx.HTTPStatusError):
        return exc.response.status_code in (429, 500, 502, 503, 504)
    return isinstance(exc, (httpx.TimeoutException, httpx.NetworkError))


def wait_retry_after_or_backoff(backoff):
    """Build a tenacity `wait`: use the server's Retry-After if present, else `backoff`."""
    def wait(retry_state):
        exc = retry_state.outcome.exception()
        if isinstance(exc, httpx.HTTPStatusError):
            retry_after = exc.response.headers.get("Retry-After")
            if retry_after and retry_after.isdigit():
                return float(retry_after)
        return backoff(retry_state)
    return wait


@retry(
    retry=retry_if_exception(is_retryable_error),
    wait=wait_retry_after_or_backoff(wait_exponential(multiplier=1, min=2, max=30)),   # 2 s, 4 s, 8 s ... 30 s
    stop=stop_after_attempt(5),
    reraise=True,
)
async def fetch_with_retry(client: httpx.AsyncClient, url: str, params: dict | None = None) -> dict:
    response = await client.get(url, params=params, timeout=10.0)
    response.raise_for_status()                 # 4xx / 5xx -> HTTPStatusError -> the predicate decides
    return response.json()
```

Waiting 2 s, 4 s, 8 s would make this demo slow, so `retry_with()` creates a copy of the same function with a **much shorter backoff**. The retry *logic* (which errors, how many attempts, `Retry-After`) is exactly the same.

```python
fetch_fast = fetch_with_retry.retry_with(
    wait=wait_retry_after_or_backoff(wait_exponential(multiplier=0.05, min=0.05, max=1)),
    stop=stop_after_attempt(4),
)


async def main():
    async with httpx.AsyncClient(base_url=BASE) as client:
        print("--- 503 twice, then success ---")
        data = await fetch_fast(client, "/flaky", params={"key": "a", "fail": 2})
        print(data, "| server saw", hits["a"], "requests")

        print("\n--- 429 with Retry-After: 1 -> waits the 1 second the server asked for ---")
        start = time.perf_counter()
        data = await fetch_fast(client, "/limited", params={"key": "b"})
        print(data, f"| waited {time.perf_counter() - start:.1f} s")

        print("\n--- 404 is not retryable: it fails at once ---")
        try:
            await fetch_fast(client, "/missing/1")
        except httpx.HTTPStatusError as err:
            print("HTTPStatusError", err.response.status_code)

        print("\n--- A server that never recovers: 4 attempts, then the original error (reraise=True) ---")
        try:
            await fetch_fast(client, "/always503")
        except httpx.HTTPStatusError as err:
            print("HTTPStatusError", err.response.status_code, "| server saw", hits["always503"], "requests")


asyncio.run(main())
```

**Output:**

```text
--- 503 twice, then success ---
{'status': 'ok', 'attempt': 3} | server saw 3 requests

--- 429 with Retry-After: 1 -> waits the 1 second the server asked for ---
{'status': 'ok', 'attempt': 2} | waited 1.0 s

--- 404 is not retryable: it fails at once ---
HTTPStatusError 404

--- A server that never recovers: 4 attempts, then the original error (reraise=True) ---
HTTPStatusError 503 | server saw 4 requests
```

## Fetching Many URLs Concurrently

`asyncio.gather()` starts everything **at once**. That is exactly what you want for 20 requests, and exactly what you do **not** want for 2,000: the API will answer with `429` almost immediately. An **`asyncio.Semaphore`** is a counter of free slots: `async with semaphore:` takes a slot and waits if none are free, which caps how many requests run in parallel.

Two more details make the helper robust:

- **`return_exceptions=True`** makes `gather()` return a failed request's exception *as a result* instead of cancelling the whole batch, so one bad URL cannot lose the other 19 answers.
- Results come back **in the same order as the input**, so `results[i]` belongs to `urls[i]`.

```python
async def fetch_many_urls(urls, max_concurrent=5):
    semaphore = asyncio.Semaphore(max_concurrent)         # at most 5 requests in flight

    async def bounded_fetch(client, url):
        async with semaphore:
            return await fetch_fast(client, url)

    async with httpx.AsyncClient(headers={"Accept": "application/json"}) as client:
        tasks = [bounded_fetch(client, url) for url in urls]
        return await asyncio.gather(*tasks, return_exceptions=True)


async def main():
    urls = [f"{BASE}/posts/{n}" for n in range(1, 21)]
    urls[6] = f"{BASE}/missing/7"                         # one bad URL in the batch

    load["peak"] = 0                                      # reset the server's counter
    start = time.perf_counter()
    results = await fetch_many_urls(urls, max_concurrent=5)
    elapsed = time.perf_counter() - start

    good = [r for r in results if not isinstance(r, Exception)]
    bad = [(i, r) for i, r in enumerate(results) if isinstance(r, Exception)]
    print(f"{len(good)} succeeded, {len(bad)} failed in {elapsed:.1f} s")
    print("Failed:", [(i, type(r).__name__, r.response.status_code) for i, r in bad])
    print("Most requests the server handled at once:", load["peak"])


asyncio.run(main())
```

**Output:**

```text
19 succeeded, 1 failed in 0.9 s
Failed: [(6, 'HTTPStatusError', 404)]
Most requests the server handled at once: 5
```

Without the semaphore, all 20 requests hit the server at the same moment:

```python
async def main():
    load["peak"] = 0
    async with httpx.AsyncClient(base_url=BASE) as client:
        await asyncio.gather(*(get_post(client, n) for n in range(1, 21)))
    print("Most requests the server handled at once:", load["peak"])


asyncio.run(main())
```

**Output:**

```text
Most requests the server handled at once: 11
```

## Pagination in Async Code

The pagination patterns from the [previous lesson](09_01_REST_APIs.md#handling-api-pagination) do not change; each request simply becomes an `await` and goes through the retrying fetch function (`fetch_fast` here). Following a `next` URL is inherently sequential (you only learn the next address from the current page), so there is no benefit from `gather()` here; the gain is that retries and rate-limit waits come for free.

```python
async def fetch_all_cursor_pages(client, start_url):
    all_items = []
    next_url = start_url
    while next_url:
        data = await fetch_fast(client, next_url)
        all_items.extend(data.get("results", []))
        next_url = data.get("next")             # None on the last page
    return all_items


async def main():
    async with httpx.AsyncClient() as client:
        items = await fetch_all_cursor_pages(client, f"{BASE}/items?page=1&limit=10")
    print("Total items:", len(items), "| last id:", items[-1]["id"])


asyncio.run(main())
```

**Output:**

```text
Total items: 25 | last id: 25
```

## Clean Up & Key Takeaways

1. `async def` / `await` let one thread wait for many things at once; start the loop **once** with `asyncio.run()` and never call blocking functions such as `requests.get()` or `time.sleep()` inside a coroutine.
2. Use **one** shared `httpx.AsyncClient` in an `async with` block. Mind the differences from `requests`: `httpx` has a 5-second default timeout and does not follow redirects unless told to.
3. `tenacity` supplies the retry loop: `retry=` (which errors), `wait=` (how long), `stop=` (when to give up), `reraise=True` (get the original exception). Retry only `429`, `5xx` and network errors, never `404` or `401`.
4. Respect `Retry-After` through a custom `wait`, not with an extra `sleep` inside the function.
5. `asyncio.gather()` + `asyncio.Semaphore` give fast but **bounded** concurrency; `return_exceptions=True` keeps one failure from destroying the batch, and results keep the input order.

Stop the local practice server:

```python
server.shutdown()
server.server_close()
print("Practice server stopped.")
```

**Output:**

```text
Practice server stopped.
```

> ➡️ **Next:** [Building APIs with FastAPI](09_03_Building_APIs_with_FastAPI.md) turns the tables: instead of calling an API, you write one.
