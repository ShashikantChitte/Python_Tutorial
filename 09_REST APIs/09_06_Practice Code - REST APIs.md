# Practice Code – REST APIs

> [← Course index](../README.md)

Calling REST APIs with `requests` and `httpx`, then building and securing your own API with FastAPI: query parameters, `POST` / `PATCH` / `DELETE`, sessions and authentication, retries, pagination, `.env` secrets, OAuth tokens, async concurrency, validation, async databases, JWT, roles, ownership and refresh-token rotation. Problems 1–4 and 6 call free public practice services and therefore need an internet connection; problem 5 and problems 7–19 run completely offline (`httpx.MockTransport` replaces the network, FastAPI's `TestClient` calls the app without a server).

Install everything once (each problem names the packages it needs):

```bash
pip install requests python-dotenv httpx tenacity fastapi sqlmodel aiosqlite pyjwt "pwdlib[argon2]" python-multipart
```

**19 problems** · 4 Easy · 9 Medium · 6 Hard

| # | Problem | Level |
|--:|---------|-------|
| 1 | [GET request with query parameters](#1-get-request-with-query-parameters) | Easy |
| 2 | [Create a resource with POST](#2-create-a-resource-with-post) | Easy |
| 3 | [Update with PATCH and delete with DELETE](#3-update-with-patch-and-delete-with-delete) | Medium |
| 4 | [Reuse an authenticated Session](#4-reuse-an-authenticated-session) | Medium |
| 5 | [Build a session with automatic retries](#5-build-a-session-with-automatic-retries) | Hard |
| 6 | [Fetch all pages of a paginated API](#6-fetch-all-pages-of-a-paginated-api) | Medium |
| 7 | [Load secrets from a .env file](#7-load-secrets-from-a-env-file) | Easy |
| 8 | [Get an OAuth token and call a protected endpoint](#8-get-an-oauth-token-and-call-a-protected-endpoint) | Medium |
| 9 | [Decide whether a response should be retried](#9-decide-whether-a-response-should-be-retried) | Medium |
| 10 | [Fetch several URLs concurrently with httpx](#10-fetch-several-urls-concurrently-with-httpx) | Medium |
| 11 | [Limit concurrency with a Semaphore](#11-limit-concurrency-with-a-semaphore) | Hard |
| 12 | [Retry an async call with tenacity](#12-retry-an-async-call-with-tenacity) | Hard |
| 13 | [Your first FastAPI endpoint with automatic validation](#13-your-first-fastapi-endpoint-with-automatic-validation) | Easy |
| 14 | [CRUD routes with a query filter and 404 handling](#14-crud-routes-with-a-query-filter-and-404-handling) | Medium |
| 15 | [An async database API with SQLModel](#15-an-async-database-api-with-sqlmodel) | Hard |
| 16 | [Hash passwords and verify JWT access tokens](#16-hash-passwords-and-verify-jwt-access-tokens) | Medium |
| 17 | [Protect routes with a role dependency](#17-protect-routes-with-a-role-dependency) | Hard |
| 18 | [Per-user ownership with 404 instead of 403](#18-per-user-ownership-with-404-instead-of-403) | Medium |
| 19 | [Implement refresh-token rotation](#19-implement-refresh-token-rotation) | Hard |

---

## 1. GET request with query parameters

**Level:** Easy

**Problem:** Fetch the comments for `postId=1` from `https://jsonplaceholder.typicode.com/comments` using `params=`, verify the HTTP status and print the first 2 commenter e-mails.

**Explanation:** `params={"postId": 1}` appends `?postId=1` to the URL and takes care of encoding. `raise_for_status()` turns a 4xx / 5xx answer into an exception, `timeout=10` stops the program waiting forever, and `.json()` converts the body into a list of dictionaries. One `except RequestException` catches every network or HTTP failure. *(Needs an internet connection.)*

```python
import requests

url = "https://jsonplaceholder.typicode.com/comments"

try:
    res = requests.get(url, params={"postId": 1}, timeout=10)
    res.raise_for_status()
    comments = res.json()
    print("Status:", res.status_code)
    for c in comments[:2]:
        print(c["email"])
except requests.exceptions.RequestException as err:
    print("Request failed:", err)

# ------------Expected Output---------

# Status: 200
# Eliseo@gardner.biz
# Jayne_Kuhic@sydney.com
```

---

## 2. Create a resource with POST

**Level:** Easy

**Problem:** Send a `POST` request to `https://jsonplaceholder.typicode.com/posts` with a JSON payload containing `title`, `body` and `userId`, then print the newly assigned `id`.

**Explanation:** `json=payload` serializes the dictionary and sets `Content-Type: application/json`. A successful creation normally answers `201 Created` with the new object, including its generated `id`. JSONPlaceholder only simulates the creation, so the same `id` (101) comes back every time. *(Needs an internet connection.)*

```python
import requests

url = "https://jsonplaceholder.typicode.com/posts"
payload = {"title": "Learning Python APIs", "body": "Practice makes perfect.", "userId": 10}

res = requests.post(url, json=payload, timeout=10)
res.raise_for_status()
created = res.json()
print(f"Status: {res.status_code} | New Post ID: {created.get('id')}")

# ------------Expected Output---------

# Status: 201 | New Post ID: 101
```

---

## 3. Update with PATCH and delete with DELETE

**Level:** Medium

**Problem:** Update only the `title` of post 1 using `PATCH`, then send a `DELETE` request to the same URL and safely handle a potentially empty response body.

**Explanation:** `PATCH` sends only the changed field, whereas `PUT` would have to send the whole post. Many APIs answer `DELETE` with `204 No Content` and **no body**, and calling `.json()` on an empty body would raise an error, so the code checks the status code and `res.content` first. JSONPlaceholder replies `200` with `{}`, so the `else` branch runs here. *(Needs an internet connection.)*

```python
import requests

url = "https://jsonplaceholder.typicode.com/posts/1"

patch_res = requests.patch(url, json={"title": "Patched Title"}, timeout=10)
patch_res.raise_for_status()
print("Patched:", patch_res.json()["title"])

del_res = requests.delete(url, timeout=10)
del_res.raise_for_status()
if del_res.status_code == 204 or not del_res.content:
    print("Deleted with empty body.")
else:
    print("Delete status:", del_res.status_code, del_res.json())

# ------------Expected Output---------

# Patched: Patched Title
# Delete status: 200 {}
```

---

## 4. Reuse an authenticated Session

**Level:** Medium

**Problem:** Configure a `requests.Session()` with a custom `Authorization: Bearer demo-token-123` header and verify via `https://httpbin.org/headers` that the header is sent automatically.

**Explanation:** Headers placed in `session.headers` travel with **every** request made through that session, so the individual `get()` call needs no `headers=` argument. httpbin's `/headers` endpoint echoes back what it received, which proves the token was sent. The `with` block closes the connection pool afterwards. *(Needs an internet connection.)*

```python
import requests

with requests.Session() as session:
    session.headers.update({
        "Authorization": "Bearer demo-token-123",
        "Accept": "application/json",
    })

    res = session.get("https://httpbin.org/headers", timeout=10)
    res.raise_for_status()

    sent_headers = res.json().get("headers", {})
    print("Server received Auth:", sent_headers.get("Authorization"))

# ------------Expected Output---------

# Server received Auth: Bearer demo-token-123
```

---

## 5. Build a session with automatic retries

**Level:** Hard

**Problem:** Write a helper function that returns a `Session` configured to retry 3 times with exponential backoff on HTTP `429`, `500`, `502`, `503` and `504`, and prove that it works.

**Explanation:** `Retry` describes *when* to try again (`status_forcelist`), *how often* (`total`) and *how long to wait* (`backoff_factor`); an `HTTPAdapter` mounted on both `https://` and `http://` applies it to every request. `POST` is deliberately left out of `allowed_methods`, because retrying a `POST` can create duplicates. To make the result **provable** offline, the snippet starts a tiny local server that fails twice with `503` and then succeeds: the retry session ends with `200` after 3 requests. (Against a real service you would simply call `s.get("https://httpbin.org/status/200", timeout=10)`.)

```python
import threading
from http.server import BaseHTTPRequestHandler, HTTPServer

import requests
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry


def get_retry_session() -> requests.Session:
    session = requests.Session()
    retry = Retry(
        total=3,
        backoff_factor=0.1,                       # 0 s, 0.2 s, 0.4 s between tries
        status_forcelist=[429, 500, 502, 503, 504],
        allowed_methods=["GET", "PUT", "DELETE", "HEAD"],
    )
    adapter = HTTPAdapter(max_retries=retry)
    session.mount("https://", adapter)
    session.mount("http://", adapter)
    return session


# --- a tiny test server that fails twice, then succeeds ---
calls = []

class Flaky(BaseHTTPRequestHandler):
    def do_GET(self):
        calls.append(1)
        self.send_response(503 if len(calls) <= 2 else 200)
        self.send_header("Content-Length", "0")
        self.end_headers()

    def log_message(self, *args):
        pass

server = HTTPServer(("127.0.0.1", 0), Flaky)
threading.Thread(target=server.serve_forever, daemon=True).start()

with get_retry_session() as s:
    r = s.get(f"http://127.0.0.1:{server.server_address[1]}/", timeout=10)
    print("Success:", r.status_code)
    print("Server handled", len(calls), "requests")

server.shutdown()
server.server_close()

# ------------Expected Output---------

# Success: 200
# Server handled 3 requests
```

---

## 6. Fetch all pages of a paginated API

**Level:** Medium

**Problem:** Fetch pages of todos from `https://jsonplaceholder.typicode.com/todos` using `_page` and `_limit=20`, stopping automatically after page 3 or when an empty list is returned.

**Explanation:** The loop asks for one page at a time through a `Session` (which re-uses the connection). An **empty** batch means there is nothing left, so the loop stops early; otherwise `range(1, max_pages + 1)` caps it at 3 pages. `time.sleep(0.1)` between requests keeps the program polite towards the API. Three pages of 20 items give 60 todos. *(Needs an internet connection.)*

```python
import time
import requests


def fetch_todos(max_pages: int = 3):
    collected = []
    with requests.Session() as session:
        for page in range(1, max_pages + 1):
            res = session.get(
                "https://jsonplaceholder.typicode.com/todos",
                params={"_page": page, "_limit": 20},
                timeout=10,
            )
            res.raise_for_status()
            batch = res.json()
            if not batch:                 # empty page -> stop early
                break
            collected.extend(batch)
            print(f"page {page}: {len(batch)} todos")
            time.sleep(0.1)
    return collected


items = fetch_todos(max_pages=3)
print(f"Total items fetched: {len(items)}")

# ------------Expected Output---------

# page 1: 20 todos
# page 2: 20 todos
# page 3: 20 todos
# Total items fetched: 60
```

---

## 7. Load secrets from a .env file

**Level:** Easy

**Problem:** Create a file `.env.practice` containing `API_KEY=abc123` and `DEBUG=true`, load it with `python-dotenv`, print the key, convert `DEBUG` to a real boolean, read `TIMEOUT` with a default of `10`, and report a missing `BEARER_TOKEN` with a clear message. Delete the file at the end.

**Explanation:** `load_dotenv(path)` copies the `NAME=value` lines into `os.environ`. Everything in the environment is a **string**, so `"true"` has to be compared and `TIMEOUT` converted with `int()`. `os.getenv(name, default)` returns the default for a missing variable, while `os.environ[name]` raises `KeyError`, which is the right choice for a secret that **must** exist. Requires `pip install python-dotenv`.

```python
import os
from pathlib import Path

from dotenv import load_dotenv

Path(".env.practice").write_text("API_KEY=abc123\nDEBUG=true\n")
load_dotenv(".env.practice")

api_key = os.getenv("API_KEY")
debug = os.getenv("DEBUG", "false").lower() == "true"      # strings -> bool
timeout = int(os.getenv("TIMEOUT", "10"))                   # default when missing

print("API_KEY:", api_key)
print("DEBUG  :", debug)
print("TIMEOUT:", timeout)

try:
    token = os.environ["BEARER_TOKEN"]                      # [] raises KeyError when missing
except KeyError as err:
    print("Missing variable:", err)

Path(".env.practice").unlink()                              # clean up

# ------------Expected Output---------

# API_KEY: abc123
# DEBUG  : True
# TIMEOUT: 10
# Missing variable: 'BEARER_TOKEN'
```

---

## 8. Get an OAuth token and call a protected endpoint

**Level:** Medium

**Problem:** A local server issues an access token at `POST /token` when it receives the client credentials `my-client` / `my-secret` (as HTTP Basic auth) and serves `GET /data` only to requests that carry that token as a Bearer token. Write `get_token()` and use the token through a `Session`. Show that wrong credentials are rejected.

**Explanation:** The **client-credentials flow** is two steps: trade the credentials for a short-lived token, then send the token as `Authorization: Bearer ...`. The token request uses `data=` (form encoding, the OAuth convention) and `auth=(id, secret)`. `raise_for_status()` turns the server's `401` for wrong credentials into an `HTTPError`. A small local server makes the example work offline.

```python
import base64
import json
import threading
from http.server import BaseHTTPRequestHandler, HTTPServer

import requests


class AuthServer(BaseHTTPRequestHandler):
    def log_message(self, *args):
        pass

    def reply(self, status, body):
        raw = json.dumps(body).encode()
        self.send_response(status)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(raw)))
        self.end_headers()
        self.wfile.write(raw)

    def do_POST(self):
        expected = "Basic " + base64.b64encode(b"my-client:my-secret").decode()
        if self.path == "/token" and self.headers.get("Authorization") == expected:
            return self.reply(200, {"access_token": "tok-1", "expires_in": 3600})
        self.reply(401, {"error": "invalid_client"})

    def do_GET(self):
        if self.headers.get("Authorization") == "Bearer tok-1":
            return self.reply(200, {"data": [1, 2, 3]})
        self.reply(401, {"error": "invalid token"})


server = HTTPServer(("127.0.0.1", 0), AuthServer)
threading.Thread(target=server.serve_forever, daemon=True).start()
BASE = f"http://127.0.0.1:{server.server_address[1]}"


def get_token(client_id, client_secret):
    res = requests.post(f"{BASE}/token", data={"grant_type": "client_credentials"},
                        auth=(client_id, client_secret), timeout=10)
    res.raise_for_status()
    return res.json()["access_token"]


token = get_token("my-client", "my-secret")
print("Token:", token)

with requests.Session() as session:
    session.headers["Authorization"] = f"Bearer {token}"
    print("Protected data:", session.get(f"{BASE}/data", timeout=10).json())

print("Without a token:", requests.get(f"{BASE}/data", timeout=10).status_code)

try:
    get_token("my-client", "wrong-secret")
except requests.exceptions.HTTPError as err:
    print("Wrong secret  :", err.response.status_code, err.response.json())

server.shutdown()
server.server_close()

# ------------Expected Output---------

# Token: tok-1
# Protected data: {'data': [1, 2, 3]}
# Without a token: 401
# Wrong secret  : 401 {'error': 'invalid_client'}
```

---

## 9. Decide whether a response should be retried

**Level:** Medium

**Problem:** Write `retry_delay(response, attempt)` that returns how many seconds to wait before the next try, or `None` when the response must **not** be retried. Retry only `429`, `500`, `502`, `503` and `504`. If the response has a `Retry-After` header, use its value; otherwise wait `1 * 2 ** (attempt - 1)` seconds. Test it with hand-made responses.

**Explanation:** Retrying a `404` or `401` is pointless because it will fail the same way, while `429` and `5xx` are usually temporary. A server's `Retry-After` header is the best waiting time, with exponential backoff (1 s, 2 s, 4 s, ...) as the fallback. A `requests.Response()` can be created by hand and given a `status_code` and `headers`, so the logic is testable **without any network**.

```python
import requests

RETRY_STATUSES = {429, 500, 502, 503, 504}


def fake_response(status, headers=None):
    res = requests.Response()
    res.status_code = status
    res.headers.update(headers or {})
    return res


def retry_delay(response, attempt):
    """Seconds to wait before the next try, or None when retrying is pointless."""
    if response.status_code not in RETRY_STATUSES:
        return None
    retry_after = response.headers.get("Retry-After")
    if retry_after and retry_after.isdigit():
        return float(retry_after)
    return float(1 * 2 ** (attempt - 1))


cases = [
    (fake_response(200), 1),
    (fake_response(404), 1),
    (fake_response(503), 1),
    (fake_response(503), 3),
    (fake_response(429, {"Retry-After": "30"}), 1),
    (fake_response(401), 2),
]
for res, attempt in cases:
    print(f"status {res.status_code}, attempt {attempt} -> {retry_delay(res, attempt)}")

# ------------Expected Output---------

# status 200, attempt 1 -> None
# status 404, attempt 1 -> None
# status 503, attempt 1 -> 1.0
# status 503, attempt 3 -> 4.0
# status 429, attempt 1 -> 30.0
# status 401, attempt 2 -> None
```

---

## 10. Fetch several URLs concurrently with httpx

**Level:** Medium

**Problem:** Fetch five URLs that each take 0.2 seconds, first one after another and then at once with `asyncio.gather()`. Show that both give the same results in the same order, and that the concurrent version is much faster.

**Explanation:** `httpx.MockTransport` replaces the real network with a Python function, so the example runs offline; the handler waits `0.2` s with `asyncio.sleep()` to imitate a slow server. Awaiting five calls one by one takes about 1 s, but `gather()` starts them all together and takes about 0.2 s, and returns the results in **input order**. Requires `pip install httpx`.

```python
import asyncio
import time

import httpx


async def handler(request):
    await asyncio.sleep(0.2)                                   # pretend the network is slow
    return httpx.Response(200, json={"path": request.url.path})


async def main():
    transport = httpx.MockTransport(handler)
    async with httpx.AsyncClient(transport=transport, base_url="http://test") as client:
        paths = [f"/items/{n}" for n in range(1, 6)]

        start = time.perf_counter()
        sequential = [(await client.get(p)).json()["path"] for p in paths]
        t_sequential = time.perf_counter() - start

        start = time.perf_counter()
        responses = await asyncio.gather(*(client.get(p) for p in paths))
        concurrent = [r.json()["path"] for r in responses]
        t_concurrent = time.perf_counter() - start

    print("Results:", concurrent)
    print("Same results, same order:", sequential == concurrent)
    print("Sequential takes about 1 s  :", 0.9 < t_sequential < 1.6)
    print("Concurrent takes about 0.2 s:", t_concurrent < 0.6)


asyncio.run(main())

# ------------Expected Output---------

# Results: ['/items/1', '/items/2', '/items/3', '/items/4', '/items/5']
# Same results, same order: True
# Sequential takes about 1 s  : True
# Concurrent takes about 0.2 s: True
```

---

## 11. Limit concurrency with a Semaphore

**Level:** Hard

**Problem:** Fetch 30 URLs concurrently, but make sure that **never more than 4** requests run at the same moment. Prove it by recording the highest number of simultaneous requests, and check that the results still come back in input order.

**Explanation:** An `asyncio.Semaphore(4)` hands out four slots; `async with semaphore:` waits when none is free, so at most four requests are inside the block at any time. The mock handler counts how many requests are active (`active`) and remembers the maximum (`peak`). Without the semaphore `gather()` would start all 30 at once and the peak would be 30.

```python
import asyncio

import httpx

active = 0
peak = 0


async def handler(request):
    global active, peak
    active += 1
    peak = max(peak, active)                                   # highest number of simultaneous requests
    await asyncio.sleep(0.05)
    active -= 1
    return httpx.Response(200, json={"id": int(request.url.path.rsplit("/", 1)[1])})


async def fetch_all(urls, max_concurrent):
    semaphore = asyncio.Semaphore(max_concurrent)

    async with httpx.AsyncClient(transport=httpx.MockTransport(handler), base_url="http://test") as client:
        async def bounded(url):
            async with semaphore:
                res = await client.get(url)
                return res.json()["id"]

        return await asyncio.gather(*(bounded(u) for u in urls))


urls = [f"/items/{n}" for n in range(1, 31)]
ids = asyncio.run(fetch_all(urls, max_concurrent=4))

print("Fetched      :", len(ids))
print("In order     :", ids == list(range(1, 31)))
print("Highest load :", peak)
print("Never above 4:", peak <= 4)

# ------------Expected Output---------

# Fetched      : 30
# In order     : True
# Highest load : 4
# Never above 4: True
```

---

## 12. Retry an async call with tenacity

**Level:** Hard

**Problem:** Write an async `fetch(client, path)` that retries only transient failures (`429` and `5xx`) up to 5 attempts and re-raises the original error when the attempts run out. Show three cases: a server that fails twice and then succeeds, a `404` that must **not** be retried, and a server that never recovers.

**Explanation:** `tenacity.retry` wraps the coroutine: `retry_if_exception()` decides **which** errors are worth another try, `stop_after_attempt(5)` limits the tries, `wait_none()` removes the pause so the demo is instant (in real code use `wait_exponential`), and `reraise=True` raises the original `HTTPStatusError` instead of tenacity's `RetryError`. The `calls` counter shows how often each endpoint was really called. Requires `pip install httpx tenacity`.

```python
import asyncio

import httpx
from tenacity import retry, retry_if_exception, stop_after_attempt, wait_none

calls = {"flaky": 0, "missing": 0, "down": 0}


async def handler(request):
    name = request.url.path.strip("/")
    calls[name] += 1
    if name == "flaky":
        status = 503 if calls[name] < 3 else 200               # fails twice, then works
    elif name == "down":
        status = 503                                           # never recovers
    else:
        status = 404
    return httpx.Response(status, json={"attempt": calls[name]})


def is_retryable(exc):
    return isinstance(exc, httpx.HTTPStatusError) and exc.response.status_code in (429, 500, 502, 503, 504)


@retry(retry=retry_if_exception(is_retryable), wait=wait_none(), stop=stop_after_attempt(5), reraise=True)
async def fetch(client, path):
    res = await client.get(path)
    res.raise_for_status()
    return res.json()


async def main():
    async with httpx.AsyncClient(transport=httpx.MockTransport(handler), base_url="http://test") as client:
        print("flaky  ->", await fetch(client, "/flaky"), "| calls:", calls["flaky"])

        for name in ("missing", "down"):
            try:
                await fetch(client, f"/{name}")
            except httpx.HTTPStatusError as err:
                print(f"{name:<8}-> HTTPStatusError {err.response.status_code} | calls: {calls[name]}")


asyncio.run(main())

# ------------Expected Output---------

# flaky  -> {'attempt': 3} | calls: 3
# missing -> HTTPStatusError 404 | calls: 1
# down    -> HTTPStatusError 503 | calls: 5
```

---

## 13. Your first FastAPI endpoint with automatic validation

**Level:** Easy

**Problem:** Create a FastAPI app with `POST /items` that accepts a JSON body with a non-empty `name` and a `price` greater than 0, and returns the price including 20 % tax. Call it with `TestClient` using one valid body and several invalid ones, and print what FastAPI answers.

**Explanation:** A parameter typed with a Pydantic model is read from the JSON body and **validated before your function runs**; `Field(min_length=1)` and `Field(gt=0)` add the constraints. Invalid data never reaches your code: FastAPI answers `422` and describes the problem in `detail` (`loc` says where, `msg` says why). `TestClient` calls the app inside your process, so no server has to be started. Requires `pip install fastapi httpx`.

```python
from fastapi import FastAPI
from fastapi.testclient import TestClient
from pydantic import BaseModel, Field

app = FastAPI()


class Item(BaseModel):
    name: str = Field(min_length=1)
    price: float = Field(gt=0)


@app.post("/items", status_code=201)
def create_item(item: Item):
    return {"name": item.name, "price_with_tax": round(item.price * 1.2, 2)}


client = TestClient(app)

res = client.post("/items", json={"name": "Pen", "price": 2.5})
print(res.status_code, res.json())

bad_bodies = [
    {"name": "Pen", "price": -1},
    {"name": "", "price": 1},
    {"price": 1},
    {"name": "Pen", "price": "free"},
]
for body in bad_bodies:
    res = client.post("/items", json=body)
    problem = res.json()["detail"][0]
    print(res.status_code, problem["loc"], "->", problem["msg"])

# ------------Expected Output---------

# 201 {'name': 'Pen', 'price_with_tax': 3.0}
# 422 ['body', 'price'] -> Input should be greater than 0
# 422 ['body', 'name'] -> String should have at least 1 character
# 422 ['body', 'name'] -> Field required
# 422 ['body', 'price'] -> Input should be a valid number, unable to parse string as a number
```

---

## 14. CRUD routes with a query filter and 404 handling

**Level:** Medium

**Problem:** Build an in-memory task API with `GET /tasks` (optionally filtered with `?completed=true|false`), `GET /tasks/{task_id}` and `DELETE /tasks/{task_id}`. A missing task must answer `404`, and a successful delete must answer `204 No Content` with an empty body.

**Explanation:** `completed: bool | None = None` is a function parameter that is **not** part of the path, so FastAPI treats it as an optional **query parameter** and converts `true` / `false` to `bool`. `HTTPException(404)` stops the function with an error response. With `status_code=204` the route returns nothing, and the client must not call `.json()` on the empty body (the same pitfall as in the REST lesson).

```python
from fastapi import FastAPI, HTTPException
from fastapi.testclient import TestClient

app = FastAPI()

tasks = {
    1: {"title": "Learn FastAPI", "completed": True},
    2: {"title": "Write tests", "completed": False},
    3: {"title": "Deploy", "completed": False},
}


@app.get("/tasks")
def list_tasks(completed: bool | None = None):
    items = [{"id": task_id, **task} for task_id, task in tasks.items()]
    if completed is not None:
        items = [t for t in items if t["completed"] == completed]
    return items


@app.get("/tasks/{task_id}")
def get_task(task_id: int):
    if task_id not in tasks:
        raise HTTPException(status_code=404, detail="Task not found")
    return {"id": task_id, **tasks[task_id]}


@app.delete("/tasks/{task_id}", status_code=204)
def delete_task(task_id: int):
    if task_id not in tasks:
        raise HTTPException(status_code=404, detail="Task not found")
    del tasks[task_id]


client = TestClient(app)

print("all       :", [t["id"] for t in client.get("/tasks").json()])
print("completed :", [t["id"] for t in client.get("/tasks", params={"completed": True}).json()])
print("open      :", [t["id"] for t in client.get("/tasks", params={"completed": False}).json()])

res = client.delete("/tasks/2")
print("delete 2  :", res.status_code, "| empty body:", res.content == b"")
res = client.get("/tasks/2")
print("get 2     :", res.status_code, res.json())
print("left      :", [t["id"] for t in client.get("/tasks").json()])

# ------------Expected Output---------

# all       : [1, 2, 3]
# completed : [1]
# open      : [2, 3]
# delete 2  : 204 | empty body: True
# get 2     : 404 {'detail': 'Task not found'}
# left      : [1, 3]
```

---

## 15. An async database API with SQLModel

**Level:** Hard

**Problem:** Create a `Book` table (`id`, `title`, `author`) and a FastAPI app with `POST /books` and `GET /books` that use an **async** SQLite session. Create the tables in a `lifespan` function, test with `TestClient`, then "restart" the app and show that the data is still there.

**Explanation:** This is the pattern of the FastAPI lessons in miniature: `create_async_engine` + `async_sessionmaker(..., expire_on_commit=False)`, a `get_session` dependency, `await session.commit()` / `await session.refresh()` and `await session.exec(select(...))`. `lifespan` creates the tables before the first request and disposes the engine at shutdown. A **file** database is used so the data survives the second `with TestClient(app)` (a restart). Requires `pip install fastapi httpx sqlmodel aiosqlite`.

```python
import os
import tempfile
from contextlib import asynccontextmanager
from typing import Annotated, Optional

from fastapi import Depends, FastAPI
from fastapi.testclient import TestClient
from sqlalchemy.ext.asyncio import async_sessionmaker, create_async_engine
from sqlmodel import Field, SQLModel, select
from sqlmodel.ext.asyncio.session import AsyncSession

db_dir = tempfile.mkdtemp()
engine = create_async_engine(f"sqlite+aiosqlite:///{os.path.join(db_dir, 'books.db')}")
session_factory = async_sessionmaker(engine, class_=AsyncSession, expire_on_commit=False)


class BookBase(SQLModel):
    title: str
    author: str


class Book(BookBase, table=True):
    id: Optional[int] = Field(default=None, primary_key=True)


@asynccontextmanager
async def lifespan(app: FastAPI):
    async with engine.begin() as conn:
        await conn.run_sync(SQLModel.metadata.create_all)
    yield
    await engine.dispose()


async def get_session():
    async with session_factory() as session:
        yield session


SessionDep = Annotated[AsyncSession, Depends(get_session)]
app = FastAPI(lifespan=lifespan)


@app.post("/books", response_model=Book, status_code=201)
async def create_book(book: BookBase, session: SessionDep):
    db_book = Book.model_validate(book)
    session.add(db_book)
    await session.commit()
    await session.refresh(db_book)
    return db_book


@app.get("/books", response_model=list[Book])
async def list_books(session: SessionDep):
    result = await session.exec(select(Book))
    return result.all()


with TestClient(app) as client:                      # "with" runs the lifespan: tables are created
    res = client.post("/books", json={"title": "Dune", "author": "Frank Herbert"})
    print(res.status_code, res.json())
    client.post("/books", json={"title": "Emma", "author": "Jane Austen"})
    print("Before restart:", [b["title"] for b in client.get("/books").json()])

# the first TestClient is closed here, as if the server had been stopped; the engine was disposed in lifespan

with TestClient(app) as client:                      # a second start: same database file
    print("After restart :", [b["title"] for b in client.get("/books").json()])

# ------------Expected Output---------

# 201 {'id': 1, 'title': 'Dune', 'author': 'Frank Herbert'}
# Before restart: ['Dune', 'Emma']
# After restart : ['Dune', 'Emma']
```

---

## 16. Hash passwords and verify JWT access tokens

**Level:** Medium

**Problem:** Using `pwdlib` and `PyJWT`: hash a password and verify it, then write `create_token(username, minutes)` and `read_token(token)`. `read_token` must return the username for a valid token and a clear message for an **expired** token, a token signed with **another key**, and **garbage**.

**Explanation:** `PasswordHash.recommended()` uses Argon2 with a random salt: `verify()` compares a password with a stored hash. A JWT carries claims such as `sub` and `exp`; `jwt.decode()` checks the signature and the expiry and raises `ExpiredSignatureError` or another `InvalidTokenError`. `ExpiredSignatureError` is a **subclass** of `InvalidTokenError`, so it must be caught **first**. Requires `pip install pyjwt "pwdlib[argon2]"`.

```python
import time

import jwt
from pwdlib import PasswordHash

# --- Passwords ---
password_hash = PasswordHash.recommended()
stored = password_hash.hash("s3cret-pass")
print("Stored hash is not the password:", stored != "s3cret-pass")
print("Right password:", password_hash.verify("s3cret-pass", stored))
print("Wrong password:", password_hash.verify("guess", stored))

# --- Tokens ---
SECRET = "demo-secret-key"


def create_token(username, minutes, secret=SECRET):
    payload = {"sub": username, "type": "access", "exp": time.time() + minutes * 60}
    return jwt.encode(payload, secret, algorithm="HS256")


def read_token(token):
    try:
        payload = jwt.decode(token, SECRET, algorithms=["HS256"])
        return "valid, user = " + payload["sub"]
    except jwt.ExpiredSignatureError:                # must come first: it is a subclass of InvalidTokenError
        return "expired"
    except jwt.InvalidTokenError as err:
        return "invalid (" + type(err).__name__ + ")"


print()
print("fresh token    :", read_token(create_token("alice", 15)))
print("expired token  :", read_token(create_token("alice", -1)))
print("other key      :", read_token(create_token("alice", 15, secret="another-key")))
print("garbage        :", read_token("not.a.token"))

# ------------Expected Output---------

# Stored hash is not the password: True
# Right password: True
# Wrong password: False
#
# fresh token    : valid, user = alice
# expired token  : expired
# other key      : invalid (InvalidSignatureError)
# garbage        : invalid (DecodeError)
```

---

## 17. Protect routes with a role dependency

**Level:** Hard

**Problem:** Build an app where `GET /me` needs any logged-in user and `GET /admin/report` needs the role `admin`. Tokens are looked up in a dictionary. Write a `require_role(*roles)` dependency factory and show the four possible outcomes: no token, an unknown token, a valid user without the role, and a valid admin.

**Explanation:** `OAuth2PasswordBearer` extracts the Bearer token (and answers `401` when the header is missing). `get_current_user` turns the token into a user or raises `401`. `require_role()` **returns a dependency function** that checks the user's role and raises `403`: *401 = I do not know who you are*, *403 = I know you, but you may not do this*. Listing `Depends(require_role("admin"))` in a route's parameters is all it takes to protect it. Requires `pip install fastapi httpx python-multipart`.

```python
from typing import Annotated

from fastapi import Depends, FastAPI, HTTPException
from fastapi.security import OAuth2PasswordBearer
from fastapi.testclient import TestClient

USERS = {
    "tok-alice": {"name": "alice", "role": "user"},
    "tok-root": {"name": "root", "role": "admin"},
}

app = FastAPI()
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="login")


def get_current_user(token: Annotated[str, Depends(oauth2_scheme)]):
    user = USERS.get(token)
    if user is None:
        raise HTTPException(status_code=401, detail="Invalid token", headers={"WWW-Authenticate": "Bearer"})
    return user


CurrentUser = Annotated[dict, Depends(get_current_user)]


def require_role(*allowed_roles):
    def checker(user: CurrentUser):
        if user["role"] not in allowed_roles:
            raise HTTPException(status_code=403, detail="Insufficient permissions")
        return user
    return checker


@app.get("/me")
def me(user: CurrentUser):
    return user


@app.get("/admin/report")
def report(admin: Annotated[dict, Depends(require_role("admin"))]):
    return {"report": "secret numbers", "requested_by": admin["name"]}


client = TestClient(app)


def call(path, token=None):
    headers = {"Authorization": f"Bearer {token}"} if token else {}
    res = client.get(path, headers=headers)
    print(f"{path:<14} token={token or '-':<10} -> {res.status_code} {res.json()}")


call("/me")
call("/me", "tok-wrong")
call("/me", "tok-alice")
call("/admin/report", "tok-alice")
call("/admin/report", "tok-root")

# ------------Expected Output---------

# /me            token=-          -> 401 {'detail': 'Not authenticated'}
# /me            token=tok-wrong  -> 401 {'detail': 'Invalid token'}
# /me            token=tok-alice  -> 200 {'name': 'alice', 'role': 'user'}
# /admin/report  token=tok-alice  -> 403 {'detail': 'Insufficient permissions'}
# /admin/report  token=tok-root   -> 200 {'report': 'secret numbers', 'requested_by': 'root'}
```

---

## 18. Per-user ownership with 404 instead of 403

**Level:** Medium

**Problem:** Tasks belong to an owner. Write a dependency `get_owned_task` so that a user can read only their own tasks, an admin can read all of them, and **a task of someone else looks exactly like a task that does not exist** (`404`). The caller is identified by an `X-User` header, which stands in for real token authentication here.

**Explanation:** If the answer for "someone else's task" were `403`, an attacker could learn which IDs exist. Answering `404` in both cases reveals nothing. The ownership rule lives in **one dependency**, so every route that needs a single task just declares `task: OwnedTask` and the rule cannot be forgotten. The `X-User` header is a simplification for the exercise: in the real project the user comes from the verified token. Requires `pip install fastapi httpx`.

```python
from typing import Annotated

from fastapi import Depends, FastAPI, Header, HTTPException
from fastapi.testclient import TestClient

USERS = {"alice": "user", "bob": "user", "root": "admin"}
TASKS = {
    1: {"title": "Alice: report", "owner": "alice"},
    2: {"title": "Bob: bike", "owner": "bob"},
}

app = FastAPI()


def current_user(x_user: Annotated[str, Header()]):
    if x_user not in USERS:
        raise HTTPException(status_code=401, detail="Unknown user")
    return x_user


def get_owned_task(task_id: int, user: Annotated[str, Depends(current_user)]):
    task = TASKS.get(task_id)
    if task is None or (task["owner"] != user and USERS[user] != "admin"):
        raise HTTPException(status_code=404, detail="Task not found")
    return task


OwnedTask = Annotated[dict, Depends(get_owned_task)]


@app.get("/tasks/{task_id}")
def read_task(task: OwnedTask):
    return task


@app.get("/tasks")
def list_tasks(user: Annotated[str, Depends(current_user)]):
    return [t["title"] for t in TASKS.values() if t["owner"] == user or USERS[user] == "admin"]


client = TestClient(app)


def ask(user, path):
    res = client.get(path, headers={"X-User": user})
    print(f"{user:<6} GET {path:<9} -> {res.status_code} {res.json()}")


ask("alice", "/tasks/1")     # her own task
ask("bob", "/tasks/1")       # someone else's task
ask("bob", "/tasks/99")      # a task that does not exist: the same answer
ask("root", "/tasks/1")      # admin override
ask("alice", "/tasks")
ask("root", "/tasks")

# ------------Expected Output---------

# alice  GET /tasks/1  -> 200 {'title': 'Alice: report', 'owner': 'alice'}
# bob    GET /tasks/1  -> 404 {'detail': 'Task not found'}
# bob    GET /tasks/99 -> 404 {'detail': 'Task not found'}
# root   GET /tasks/1  -> 200 {'title': 'Alice: report', 'owner': 'alice'}
# alice  GET /tasks    -> 200 ['Alice: report']
# root   GET /tasks    -> 200 ['Alice: report', 'Bob: bike']
```

---

## 19. Implement refresh-token rotation

**Level:** Hard

**Problem:** Write `issue(user)` and `rotate(raw_token)` for refresh tokens. Store only the **SHA-256 hash** of each token. `rotate()` must accept a token **once**: it marks it revoked and issues a new token, and it must return `None` for an already-used, unknown or expired token. Prove all three cases.

**Explanation:** A refresh token is a long random string (`secrets.token_urlsafe(48)`); the database keeps only its hash, so a leaked table contains nothing a thief could use. `rotate()` looks the hash up and refuses revoked or expired entries; for a valid one it sets `revoked = True` and issues a replacement. Replaying the old token therefore fails, which limits the damage of a stolen token. This is the same logic as the `/users/refresh` route of the production project, without the web framework.

```python
import hashlib
import secrets
from datetime import datetime, timedelta, timezone

store = {}                                    # token_hash -> record (the raw token is never stored)


def hash_token(raw):
    return hashlib.sha256(raw.encode()).hexdigest()


def issue(user, days=7):
    raw = secrets.token_urlsafe(48)
    store[hash_token(raw)] = {
        "user": user,
        "expires": datetime.now(timezone.utc) + timedelta(days=days),
        "revoked": False,
    }
    return raw


def rotate(raw):
    """Exchange a refresh token for a new one. Each token works exactly once."""
    record = store.get(hash_token(raw))
    if record is None or record["revoked"] or record["expires"] <= datetime.now(timezone.utc):
        return None
    record["revoked"] = True
    return issue(record["user"])


first = issue("alice")
second = rotate(first)
print("Rotation worked           :", second is not None and second != first)
print("Replaying the old token   :", rotate(first))
third = rotate(second)
print("The new token works once  :", third is not None, "| again:", rotate(second))
print("Unknown token             :", rotate("made-up-token"))
print("Expired token             :", rotate(issue("bob", days=-1)))

print()
print("Raw tokens are not stored :", first not in store and second not in store)
print("Stored keys are hashes    :", all(len(key) == 64 for key in store))
print("Records (revoked flags)   :", [r["revoked"] for r in store.values()])

# ------------Expected Output---------

# Rotation worked           : True
# Replaying the old token   : None
# The new token works once  : True | again: None
# Unknown token             : None
# Expired token             : None
#
# Raw tokens are not stored : True
# Stored keys are hashes    : True
# Records (revoked flags)   : [True, True, False, False]
```
