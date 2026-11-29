# Authentication, JWT & Permissions

> [← Course index](../README.md)

An API that anyone can call is fine for a tutorial, but a real one must know **who** is calling (**authentication**) and **what that caller may do** (**authorization**). In [lesson 09_01](09_01_REST_APIs.md#authentication-with-requestssession) you were the *client* sending a Bearer token; here you build the *server* side that hands out and checks those tokens.

## Installation

```bash
pip install fastapi uvicorn sqlmodel pyjwt "pwdlib[argon2]" python-multipart pydantic-settings
```

| Package | Used for |
|---------|----------|
| `pyjwt` | Creating and verifying **JSON Web Tokens** |
| `pwdlib[argon2]` | Hashing passwords with **Argon2** |
| `python-multipart` | Reading the **form data** of the login request |
| `pydantic-settings` | Loading configuration from a `.env` file (used in the [next lesson](09_05_Production_FastAPI_Project.md)) |

## Core Security Concepts

1. **Password hashing (`pwdlib` with Argon2).** Never store plain-text passwords. Store a one-way **hash** and compare with `PasswordHash.recommended()`.
2. **Short-lived access tokens (`PyJWT`).** A JWT valid for 15–30 minutes carrying `"sub"` (the username), `"type": "access"` and `"exp"` (expiry).
3. **Long-lived refresh tokens with rotation.** Opaque random tokens (`secrets.token_urlsafe(48)`) valid for 7–30 days and stored only as `SHA-256` hashes in the database. Calling `/refresh` revokes the old token and issues a new token pair.
4. **Per-user ownership.** A foreign key (`owner_id`) plus a reusable dependency make sure users only reach their own records, answering **`404 Not Found`** instead of `403` so that nobody can discover which IDs exist (*ID enumeration*).
5. **Role-Based Access Control (RBAC).** A `UserRole` enum (`"user"` vs `"admin"`) and a `require_role` dependency factory protect administrative endpoints and give admins override access where appropriate.

This lesson builds points **1 and 2** in one small, complete app. Points **3 to 5** are added in [Production FastAPI Project](09_05_Production_FastAPI_Project.md).

## Hashing Passwords

A **hash** is a one-way fingerprint: easy to compute from the password, practically impossible to reverse. **Argon2** is deliberately slow and memory-hungry, so guessing millions of passwords is expensive for an attacker. It also adds a random **salt** to every hash, so two users with the same password get different hashes.

```python
from pwdlib import PasswordHash

password_hash = PasswordHash.recommended()

first = password_hash.hash("correct horse battery staple")
second = password_hash.hash("correct horse battery staple")

print("Algorithm      :", first.split("$")[1])
print("Same password, two different hashes:", first != second)
print("Right password :", password_hash.verify("correct horse battery staple", first))
print("Wrong password :", password_hash.verify("wrong guess", first))
```

**Output:**

```text
Algorithm      : argon2id
Same password, two different hashes: True
Right password : True
Wrong password : False
```

## JSON Web Tokens in a Nutshell

After a successful login the server returns a **JWT**. The client sends it back in every request as `Authorization: Bearer <token>`, and the server needs no session memory: the token itself proves who the caller is. A JWT is three Base64 parts separated by dots, `header.payload.signature`:

- the **payload** holds *claims* such as `sub` (the subject, here the username) and `exp` (expiry time);
- the **signature** is computed with the server's `SECRET_KEY`, so any change to the payload invalidates it.

> ⚠️ A JWT is **signed, not encrypted**: anyone holding the token can read its payload. Never put passwords or other secrets inside it, and keep `SECRET_KEY` private (generate one with `openssl rand -hex 32`).

```python
import time
import jwt

SECRET = "a-demo-secret"
token = jwt.encode({"sub": "alice", "exp": time.time() + 30 * 60}, SECRET, algorithm="HS256")
print("Three parts:", len(token.split(".")))

# Anyone can read the payload ...
print("Unverified payload:", jwt.decode(token, options={"verify_signature": False})["sub"])

# ... but only the holder of the secret can verify it
print("Verified payload  :", jwt.decode(token, SECRET, algorithms=["HS256"])["sub"])
try:
    jwt.decode(token, "some-other-secret", algorithms=["HS256"])
except jwt.exceptions.InvalidTokenError as err:
    print("Wrong secret      :", type(err).__name__)
```

**Output:**

```text
Three parts: 3
Unverified payload: alice
Verified payload  : alice
Wrong secret      : InvalidSignatureError
```

## A Standalone JWT Authentication App

The app below has three endpoints: `POST /register`, `POST /login` (returns the token) and `GET /users/me` (needs the token). Save it as `auth_app.py`:

```python
from contextlib import asynccontextmanager
from datetime import datetime, timedelta, timezone
from typing import Annotated, Optional

import jwt
from fastapi import Depends, FastAPI, HTTPException, status
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm
from jwt.exceptions import InvalidTokenError
from pwdlib import PasswordHash
from sqlmodel import Field, Session, SQLModel, create_engine, select

SECRET_KEY = "replace-with-a-long-random-hex-string"  # Generate via: openssl rand -hex 32
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 30

password_hash = PasswordHash.recommended()
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="login")


class User(SQLModel, table=True):
    id: Optional[int] = Field(default=None, primary_key=True)
    username: str = Field(index=True, unique=True)
    hashed_password: str


class UserCreate(SQLModel):
    username: str
    password: str


class Token(SQLModel):
    access_token: str
    token_type: str


engine = create_engine("sqlite:///./auth.db", connect_args={"check_same_thread": False})


def get_session():
    with Session(engine) as session:
        yield session


SessionDep = Annotated[Session, Depends(get_session)]


def create_access_token(data: dict) -> str:
    to_encode = data.copy()
    expire = datetime.now(timezone.utc) + timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES)
    to_encode.update({"exp": expire})
    return jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)


def get_current_user(
    token: Annotated[str, Depends(oauth2_scheme)],
    session: SessionDep,
) -> User:
    credentials_exception = HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="Could not validate credentials",
        headers={"WWW-Authenticate": "Bearer"},
    )
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        username: str = payload.get("sub")
        if username is None:
            raise credentials_exception
    except InvalidTokenError:
        raise credentials_exception

    user = session.exec(select(User).where(User.username == username)).first()
    if user is None:
        raise credentials_exception
    return user


CurrentUser = Annotated[User, Depends(get_current_user)]


@asynccontextmanager
async def lifespan(app: FastAPI):
    SQLModel.metadata.create_all(engine)       # create the tables at start-up
    yield


app = FastAPI(title="FastAPI JWT Auth", lifespan=lifespan)


@app.post("/register", status_code=201)
def register(user_in: UserCreate, session: SessionDep):
    existing = session.exec(select(User).where(User.username == user_in.username)).first()
    if existing:
        raise HTTPException(status_code=400, detail="Username already registered")

    new_user = User(
        username=user_in.username,
        hashed_password=password_hash.hash(user_in.password),
    )
    session.add(new_user)
    session.commit()
    return {"message": "User created successfully"}


@app.post("/login", response_model=Token)
def login(
    form_data: Annotated[OAuth2PasswordRequestForm, Depends()],
    session: SessionDep,
):
    user = session.exec(select(User).where(User.username == form_data.username)).first()
    if not user or not password_hash.verify(form_data.password, user.hashed_password):
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Incorrect username or password",
            headers={"WWW-Authenticate": "Bearer"},
        )

    access_token = create_access_token(data={"sub": user.username})
    return Token(access_token=access_token, token_type="bearer")


@app.get("/users/me")
def read_users_me(current_user: CurrentUser):
    return {"id": current_user.id, "username": current_user.username}
```

> 📝 Older tutorials start the database with `@app.on_event("startup")`. That decorator is **deprecated**; the `lifespan` function above (also used in the [previous lesson](09_03_Building_APIs_with_FastAPI.md#connecting-a-database-with-sqlmodel-sqlite--postgresql)) is the current way.

How a request travels through the code:

1. `POST /login` receives a **form** (`OAuth2PasswordRequestForm`: fields `username` and `password`), looks the user up, calls `password_hash.verify()` and answers with a signed token. The same message is returned for an unknown user and a wrong password, so an attacker cannot tell which usernames exist.
2. For `GET /users/me`, `OAuth2PasswordBearer` pulls the token out of the `Authorization: Bearer ...` header (or answers `401` when it is missing).
3. `get_current_user` decodes it (`InvalidTokenError` covers a bad signature, a malformed token **and** an expired one), loads the user and passes it to the route as `current_user`.
4. Any route that lists `CurrentUser` among its parameters is **protected**, with no further code.


Now use it as a client would. Note that the login call sends **form data** (`data=`), not JSON, because that is what `OAuth2PasswordRequestForm` reads. That is the same exception to the `json=` rule that you saw for OAuth token endpoints in lesson 09_01.

```python
import requests

BASE = "http://127.0.0.1:8002"
creds = {"username": "alice", "password": "s3cret-pass"}

print("Register   :", requests.post(f"{BASE}/register", json=creds, timeout=10).json())
res = requests.post(f"{BASE}/register", json=creds, timeout=10)
print("Register 2 :", res.status_code, res.json())

res = requests.post(f"{BASE}/login", data={"username": "alice", "password": "wrong"}, timeout=10)
print("Bad login  :", res.status_code, res.json())

res = requests.post(f"{BASE}/login", data=creds, timeout=10)
token = res.json()["access_token"]
print("Login      :", res.status_code, "| token type:", res.json()["token_type"], "| token starts with", token[:10] + "...")

res = requests.get(f"{BASE}/users/me", timeout=10)
print("No token   :", res.status_code, res.json())

res = requests.get(f"{BASE}/users/me", headers={"Authorization": f"Bearer {token}"}, timeout=10)
print("With token :", res.status_code, res.json())
```

**Output:**

```text
Register   : {'message': 'User created successfully'}
Register 2 : 400 {'detail': 'Username already registered'}
Bad login  : 401 {'detail': 'Incorrect username or password'}
Login      : 200 | token type: bearer | token starts with eyJhbGciOi...
No token   : 401 {'detail': 'Not authenticated'}
With token : 200 {'id': 1, 'username': 'alice'}
```

The signature protects the token. Below, an "attacker" changes the payload to claim the user `admin` but cannot recompute the signature, and a token that is **past its expiry** is refused as well. Both fail with the same `401`.

```python
import base64
import json
import time

import auth_app                                  # the module above: gives us its SECRET_KEY and password_hash


def b64(data: bytes) -> str:
    return base64.urlsafe_b64encode(data).rstrip(b"=").decode()


# 1) Tamper with the payload but keep the old signature
header, payload, signature = token.split(".")
claims = json.loads(base64.urlsafe_b64decode(payload + "=" * (-len(payload) % 4)))
print("Original claims :", claims["sub"], "| expires in about", round((claims["exp"] - time.time()) / 60), "minutes")
forged = ".".join([header, b64(json.dumps({**claims, "sub": "admin"}).encode()), signature])
res = requests.get(f"{BASE}/users/me", headers={"Authorization": f"Bearer {forged}"}, timeout=10)
print("Forged payload  :", res.status_code, res.json()["detail"])

# 2) A correctly signed token whose expiry time has passed
expired = jwt.encode({"sub": "alice", "exp": time.time() - 10}, auth_app.SECRET_KEY, algorithm="HS256")
res = requests.get(f"{BASE}/users/me", headers={"Authorization": f"Bearer {expired}"}, timeout=10)
print("Expired token   :", res.status_code, res.json()["detail"])
```

**Output:**

```text
Original claims : alice | expires in about 30 minutes
Forged payload  : 401 Could not validate credentials
Expired token   : 401 Could not validate credentials
```

Finally, look inside the database: the password is nowhere to be seen, only its Argon2 hash.

```python
import sqlite3

with sqlite3.connect("auth.db") as db:
    username, stored = db.execute("SELECT username, hashed_password FROM user").fetchone()
print(username, "->", stored[:30] + "...")
print("Verifies   :", auth_app.password_hash.verify("s3cret-pass", stored))
```

**Output:**

```text
alice -> $argon2id$v=19$m=65536,t=3,p=4...
Verifies   : True
```


> 🔌 **Using the token from the browser:** open `/docs`, press **Authorize**, enter the username and password, and Swagger UI attaches the token to every request you try.

## Clean Up & Key Takeaways

1. Store only **Argon2 hashes** (`pwdlib`), never passwords. `verify()` compares a password with a stored hash.
2. A **JWT** is signed (tamper-proof) but **not encrypted**: keep secrets out of it, keep `SECRET_KEY` private, and give it a short lifetime through the `exp` claim.
3. `OAuth2PasswordRequestForm` reads the login **form** (`data=` on the client), `OAuth2PasswordBearer` reads the `Authorization: Bearer` header, and one dependency (`get_current_user`) turns a token into a `User`.
4. Return `401` with the same message for an unknown user and a wrong password; every invalid, forged or expired token is `InvalidTokenError`.

> ➡️ **Next:** [Production FastAPI Project](09_05_Production_FastAPI_Project.md) splits the app into modules and adds refresh tokens, per-user ownership and admin roles.
