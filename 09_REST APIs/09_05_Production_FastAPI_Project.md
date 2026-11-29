# Production FastAPI Project

> [← Course index](../README.md)

A single file is fine for learning, but real projects are split into small modules with **one job each**. This lesson assembles everything from the last two lessons into a modular, production-style backend:

- **Async SQLModel** database access ([lesson 09_03](09_03_Building_APIs_with_FastAPI.md)),
- **JWT access tokens** and Argon2 password hashing ([lesson 09_04](09_04_Auth_RBAC_and_Permissions.md)),
- and the three security ideas that lesson only described: **refresh-token rotation**, **per-user task ownership** and **admin RBAC**.

> 📦 You need the packages from the two previous lessons (`fastapi`, `uvicorn`, `sqlmodel`, `aiosqlite`, `pyjwt`, `pwdlib[argon2]`, `python-multipart`, `pydantic-settings`).

## Directory Layout

```text
my_api/
├── .env                  # Environment secrets (DATABASE_URL, SECRET_KEY, ADMIN_*)
├── main.py               # App entrypoint, lifespan startup, router registration
└── app/
    ├── __init__.py
    ├── config.py         # Pydantic Settings loaded from .env
    ├── db.py             # Async engine & AsyncSession dependency
    ├── models.py         # SQLModel tables, relationships, enums & DTO schemas
    ├── auth.py           # Argon2 hashing, JWT + refresh tokens, RBAC dependencies
    └── routers/
        ├── __init__.py
        ├── users.py      # /register, /login, /refresh, /logout, /me
        ├── tasks.py      # /tasks CRUD with per-user ownership & admin override
        └── admin.py      # /admin user & role management endpoints
```

Dependencies flow in one direction, which keeps the modules free of circular imports: `config` → `db` → `models` → `auth` → `routers` → `main`.

## 1. Configuration & Database

### `.env`

Secrets live in the environment, not in code (compare the `.env` idea in [lesson 09_01](09_01_REST_APIs.md#keeping-secrets-in-a-env-file)). Add `.env` to `.gitignore`. Generate a real key with `openssl rand -hex 32`; the values below are for this demo only.

```text
DATABASE_URL=sqlite+aiosqlite:///./app.db
SECRET_KEY=3f9c1d7a5b2e48f0a6c4d19e7b83f25a0c6e91d4b7a3582fe0d1c94a6b7e3f58
ADMIN_USERNAME=admin
ADMIN_PASSWORD=change-me-now
```



### `app/config.py`

`pydantic-settings` reads the `.env` file (and real environment variables, which win) into a typed `Settings` object. The defaults make the app start even without a `.env`, **but you must override `secret_key` and `admin_password` in production.**

```python
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    database_url: str = "sqlite+aiosqlite:///./app.db"
    secret_key: str = "replace-with-openssl-rand-hex-32"
    algorithm: str = "HS256"
    access_token_expire_minutes: int = 15
    refresh_token_expire_days: int = 7

    # Optional initial admin seed
    admin_username: str = "admin"
    admin_password: str = "changeme123"

    model_config = SettingsConfigDict(env_file=".env")


settings = Settings()
```

### `app/db.py`

The engine and session factory from lesson 09_03, now in their own module so that every router can import `SessionDep`.

```python
from typing import Annotated

from fastapi import Depends
from sqlalchemy.ext.asyncio import async_sessionmaker, create_async_engine
from sqlmodel.ext.asyncio.session import AsyncSession

from app.config import settings

async_engine = create_async_engine(settings.database_url, echo=False)
async_session_factory = async_sessionmaker(
    async_engine, class_=AsyncSession, expire_on_commit=False
)


async def get_session():
    async with async_session_factory() as session:
        yield session


SessionDep = Annotated[AsyncSession, Depends(get_session)]
```

### `app/models.py`

Three kinds of classes live here: the **enum**, the **tables** (with `Relationship`s that link users to their tasks and refresh tokens, and `cascade_delete=True` so deleting a user removes their rows too) and the **request/response schemas** (DTOs: *data transfer objects*). Note that `UserPublic` has **no `hashed_password` field**, so a response can never leak it.

```python
from datetime import datetime
from enum import Enum
from typing import Optional

from sqlmodel import Field, Relationship, SQLModel


# --- Enums ---
class UserRole(str, Enum):
    USER = "user"
    ADMIN = "admin"


# --- Database Tables ---
class User(SQLModel, table=True):
    id: Optional[int] = Field(default=None, primary_key=True)
    username: str = Field(index=True, unique=True)
    hashed_password: str
    role: UserRole = Field(default=UserRole.USER)

    tasks: list["Task"] = Relationship(back_populates="owner", cascade_delete=True)
    refresh_tokens: list["RefreshToken"] = Relationship(back_populates="user", cascade_delete=True)


class RefreshToken(SQLModel, table=True):
    id: Optional[int] = Field(default=None, primary_key=True)
    token_hash: str = Field(index=True, unique=True)
    user_id: int = Field(foreign_key="user.id", index=True)
    expires_at: datetime
    revoked: bool = Field(default=False)

    user: Optional[User] = Relationship(back_populates="refresh_tokens")


class TaskBase(SQLModel):
    title: str = Field(index=True)
    completed: bool = Field(default=False)


class Task(TaskBase, table=True):
    id: Optional[int] = Field(default=None, primary_key=True)
    owner_id: int = Field(foreign_key="user.id", index=True)

    owner: Optional[User] = Relationship(back_populates="tasks")


# --- Request / Response Schemas ---
class UserCreate(SQLModel):
    username: str
    password: str


class UserPublic(SQLModel):
    id: int
    username: str
    role: UserRole


class TokenPair(SQLModel):
    access_token: str
    refresh_token: str
    token_type: str = "bearer"


class RefreshRequest(SQLModel):
    refresh_token: str


class TaskCreate(TaskBase):
    pass


class TaskUpdate(SQLModel):
    title: Optional[str] = None
    completed: Optional[bool] = None
```

## 2. Security, Tokens & RBAC

### `app/auth.py`

Compared with the standalone app of lesson 09_04, this module adds:

- **`type: "access"`** inside the JWT, checked in `get_current_user`, so a token minted for another purpose is never accepted as an access token.
- **Refresh tokens**: random opaque strings (`secrets.token_urlsafe`). Only their **SHA-256 hash** is stored, so a leaked database does not leak usable tokens. (A fast hash is fine here, unlike for passwords, because the token is already long and random and cannot be guessed.)
- **`require_role(...)`**: a *dependency factory*, a function that returns a dependency configured with the roles allowed, and the `AdminUser` shortcut built from it.

```python
import hashlib
import secrets
from datetime import datetime, timedelta, timezone
from typing import Annotated

import jwt
from fastapi import Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer
from jwt.exceptions import InvalidTokenError
from pwdlib import PasswordHash
from sqlmodel import select

from app.config import settings
from app.db import SessionDep
from app.models import User, UserRole

password_hash = PasswordHash.recommended()
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/users/login")


def hash_token(token: str) -> str:
    return hashlib.sha256(token.encode()).hexdigest()


def create_access_token(username: str) -> str:
    expire = datetime.now(timezone.utc) + timedelta(minutes=settings.access_token_expire_minutes)
    payload = {"sub": username, "type": "access", "exp": expire}
    return jwt.encode(payload, settings.secret_key, algorithm=settings.algorithm)


def generate_refresh_token() -> tuple[str, str, datetime]:
    raw_token = secrets.token_urlsafe(48)
    expires_at = datetime.now(timezone.utc) + timedelta(days=settings.refresh_token_expire_days)
    return raw_token, hash_token(raw_token), expires_at


async def get_current_user(
    token: Annotated[str, Depends(oauth2_scheme)],
    session: SessionDep,
) -> User:
    credentials_exception = HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="Could not validate credentials",
        headers={"WWW-Authenticate": "Bearer"},
    )
    try:
        payload = jwt.decode(token, settings.secret_key, algorithms=[settings.algorithm])
        if payload.get("type") != "access":
            raise credentials_exception
        username: str = payload.get("sub")
        if not username:
            raise credentials_exception
    except InvalidTokenError:
        raise credentials_exception

    result = await session.exec(select(User).where(User.username == username))
    user = result.first()
    if not user:
        raise credentials_exception
    return user


CurrentUser = Annotated[User, Depends(get_current_user)]


def require_role(*allowed_roles: UserRole):
    async def role_checker(current_user: CurrentUser) -> User:
        if current_user.role not in allowed_roles:
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail="Insufficient permissions",
            )
        return current_user

    return role_checker


AdminUser = Annotated[User, Depends(require_role(UserRole.ADMIN))]
```

> 🔑 **401 vs 403.** `401 Unauthorized` means *"I do not know who you are"* (missing or invalid token). `403 Forbidden` means *"I know who you are, and you may not do this"* (a normal user calling an admin route). The role is read from the **database on every request**, so an admin change takes effect immediately, even for tokens already issued.

## 3. Feature Routers

### `app/routers/users.py`

Five endpoints. The interesting one is **`/refresh`**, which implements **rotation**: a refresh token works **once**. It is marked revoked, and a brand-new pair is issued. If an old token is ever presented again, the call fails, which limits the damage of a stolen token. `/logout` simply revokes the refresh token, and the short-lived access token expires on its own.

```python
from datetime import datetime, timezone
from typing import Annotated

from fastapi import APIRouter, Depends, HTTPException, status
from fastapi.security import OAuth2PasswordRequestForm
from sqlmodel import select

from app.auth import (
    CurrentUser,
    create_access_token,
    generate_refresh_token,
    hash_token,
    password_hash,
)
from app.db import SessionDep
from app.models import (
    RefreshRequest,
    RefreshToken,
    TokenPair,
    User,
    UserCreate,
    UserPublic,
)

router = APIRouter(prefix="/users", tags=["Users"])


@router.post("/register", response_model=UserPublic, status_code=201)
async def register(user_in: UserCreate, session: SessionDep):
    result = await session.exec(select(User).where(User.username == user_in.username))
    if result.first():
        raise HTTPException(status_code=400, detail="Username already registered")

    new_user = User(
        username=user_in.username,
        hashed_password=password_hash.hash(user_in.password),
    )
    session.add(new_user)
    await session.commit()
    await session.refresh(new_user)
    return new_user


@router.post("/login", response_model=TokenPair)
async def login(
    form_data: Annotated[OAuth2PasswordRequestForm, Depends()],
    session: SessionDep,
):
    result = await session.exec(select(User).where(User.username == form_data.username))
    user = result.first()
    if not user or not password_hash.verify(form_data.password, user.hashed_password):
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Incorrect username or password",
        )

    access_token = create_access_token(user.username)
    raw_refresh, token_hash, expires_at = generate_refresh_token()

    session.add(RefreshToken(token_hash=token_hash, user_id=user.id, expires_at=expires_at))
    await session.commit()
    return TokenPair(access_token=access_token, refresh_token=raw_refresh)


@router.post("/refresh", response_model=TokenPair)
async def refresh_tokens(body: RefreshRequest, session: SessionDep):
    hashed = hash_token(body.refresh_token)
    result = await session.exec(select(RefreshToken).where(RefreshToken.token_hash == hashed))
    db_token = result.first()

    now = datetime.now(timezone.utc)
    expires_at = db_token.expires_at.replace(tzinfo=timezone.utc) if db_token else now

    if not db_token or db_token.revoked or expires_at <= now:
        raise HTTPException(status_code=401, detail="Invalid or expired refresh token")

    db_token.revoked = True
    session.add(db_token)

    user = await session.get(User, db_token.user_id)
    new_access = create_access_token(user.username)
    raw_refresh, new_hash, new_expires = generate_refresh_token()

    session.add(RefreshToken(token_hash=new_hash, user_id=user.id, expires_at=new_expires))
    await session.commit()
    return TokenPair(access_token=new_access, refresh_token=raw_refresh)


@router.post("/logout")
async def logout(body: RefreshRequest, session: SessionDep):
    hashed = hash_token(body.refresh_token)
    result = await session.exec(select(RefreshToken).where(RefreshToken.token_hash == hashed))
    db_token = result.first()

    if db_token and not db_token.revoked:
        db_token.revoked = True
        session.add(db_token)
        await session.commit()
    return {"message": "Logged out successfully"}


@router.get("/me", response_model=UserPublic)
async def read_users_me(current_user: CurrentUser):
    return current_user
```

### `app/routers/tasks.py`

This is the per-user **ownership** pattern. One dependency, `get_owned_or_admin_task`, loads the task and enforces the rule *"owner or admin"*. Every route that needs a single task just declares `task: AccessibleTask`, so the rule cannot be forgotten in any of them. A task that exists but belongs to someone else gets the **same `404`** as a task that does not exist, so no one can probe for IDs.

```python
from typing import Annotated

from fastapi import APIRouter, Depends, HTTPException, status
from sqlmodel import select

from app.auth import CurrentUser
from app.db import SessionDep
from app.models import Task, TaskCreate, TaskUpdate, UserRole

router = APIRouter(prefix="/tasks", tags=["Tasks"])


async def get_owned_or_admin_task(
    task_id: int,
    session: SessionDep,
    current_user: CurrentUser,
) -> Task:
    task = await session.get(Task, task_id)
    is_admin = current_user.role == UserRole.ADMIN
    if not task or (task.owner_id != current_user.id and not is_admin):
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail="Task not found")
    return task


AccessibleTask = Annotated[Task, Depends(get_owned_or_admin_task)]


@router.post("/", response_model=Task, status_code=201)
async def create_task(task: TaskCreate, session: SessionDep, current_user: CurrentUser):
    db_task = Task(**task.model_dump(), owner_id=current_user.id)
    session.add(db_task)
    await session.commit()
    await session.refresh(db_task)
    return db_task


@router.get("/", response_model=list[Task])
async def read_tasks(session: SessionDep, current_user: CurrentUser):
    statement = select(Task)
    if current_user.role != UserRole.ADMIN:
        statement = statement.where(Task.owner_id == current_user.id)
    result = await session.exec(statement)
    return result.all()


@router.get("/{task_id}", response_model=Task)
async def read_task(task: AccessibleTask):
    return task


@router.patch("/{task_id}", response_model=Task)
async def update_task(task_update: TaskUpdate, task: AccessibleTask, session: SessionDep):
    task.sqlmodel_update(task_update.model_dump(exclude_unset=True))
    session.add(task)
    await session.commit()
    await session.refresh(task)
    return task


@router.delete("/{task_id}")
async def delete_task(task: AccessibleTask, session: SessionDep):
    await session.delete(task)
    await session.commit()
    return {"message": "Task deleted"}
```

Two details: `Task(**task.model_dump(), owner_id=current_user.id)` takes the owner from the **token**, never from the request body, so a client cannot create tasks for someone else. And `exclude_unset=True` in `update_task` means a `PATCH` changes **only the fields the client actually sent**.

### `app/routers/admin.py`

Both endpoints take `admin: AdminUser`. The parameter is never used inside the function; its presence is what **runs the role check** (non-admins get `403`).

```python
from fastapi import APIRouter, HTTPException
from sqlmodel import select

from app.auth import AdminUser
from app.db import SessionDep
from app.models import User, UserPublic, UserRole

router = APIRouter(prefix="/admin", tags=["Admin"])


@router.get("/users", response_model=list[UserPublic])
async def list_all_users(session: SessionDep, admin: AdminUser):
    result = await session.exec(select(User))
    return result.all()


@router.patch("/users/{user_id}/role", response_model=UserPublic)
async def update_user_role(
    user_id: int,
    new_role: UserRole,
    session: SessionDep,
    admin: AdminUser,
):
    user = await session.get(User, user_id)
    if not user:
        raise HTTPException(status_code=404, detail="User not found")
    user.role = new_role
    session.add(user)
    await session.commit()
    await session.refresh(user)
    return user
```

## 4. Application Entrypoint

`main.py` creates the tables, **seeds the first admin** (otherwise nobody could ever promote anyone) and registers the three routers.

```python
from contextlib import asynccontextmanager

from fastapi import FastAPI
from sqlmodel import SQLModel, select

from app.auth import password_hash
from app.config import settings
from app.db import async_engine, async_session_factory
from app.models import User, UserRole
from app.routers import admin, tasks, users


@asynccontextmanager
async def lifespan(app: FastAPI):
    async with async_engine.begin() as conn:
        await conn.run_sync(SQLModel.metadata.create_all)

    # Seed initial admin user if not present
    async with async_session_factory() as session:
        result = await session.exec(
            select(User).where(User.username == settings.admin_username)
        )
        if not result.first():
            session.add(
                User(
                    username=settings.admin_username,
                    hashed_password=password_hash.hash(settings.admin_password),
                    role=UserRole.ADMIN,
                )
            )
            await session.commit()
    yield


app = FastAPI(title="Production FastAPI Backend", lifespan=lifespan)

app.include_router(users.router)
app.include_router(tasks.router)
app.include_router(admin.router)
```

Run the server from inside the `my_api/` folder:

```bash
uvicorn main:app --reload
```


## 5. Try It: A Full Walk-Through

The client below plays several roles against the running server: the seeded **admin**, and two ordinary users, **alice** and **bob**. A small helper keeps the calls short.

```python
import requests

BASE = "http://127.0.0.1:8003"


def api(method, path, token=None, **kwargs):
    headers = {"Authorization": f"Bearer {token}"} if token else {}
    return requests.request(method, BASE + path, headers=headers, timeout=10, **kwargs)


def login(username, password):
    res = api("POST", "/users/login", data={"username": username, "password": password})
    res.raise_for_status()
    return res.json()                                  # {"access_token", "refresh_token", ...}


admin = login("admin", "change-me-now")                # the account seeded from .env
for name in ("alice", "bob"):
    print("register:", api("POST", "/users/register", json={"username": name, "password": f"{name}-pass"}).json())

alice, bob = login("alice", "alice-pass"), login("bob", "bob-pass")
print("alice sees herself as:", api("GET", "/users/me", alice["access_token"]).json())
```

**Output:**

```text
register: {'id': 2, 'username': 'alice', 'role': 'user'}
register: {'id': 3, 'username': 'bob', 'role': 'user'}
alice sees herself as: {'id': 2, 'username': 'alice', 'role': 'user'}
```

### Per-user ownership

Alice creates two tasks, Bob one. Each user lists only their own, and Bob cannot touch Alice's task, not even to find out that it exists. The admin can see everything.

```python
a1 = api("POST", "/tasks/", alice["access_token"], json={"title": "Alice: write report"}).json()
a2 = api("POST", "/tasks/", alice["access_token"], json={"title": "Alice: book flights"}).json()
b1 = api("POST", "/tasks/", bob["access_token"], json={"title": "Bob: fix bike"}).json()
print("created ids:", a1["id"], a2["id"], b1["id"], "| owners:", a1["owner_id"], a2["owner_id"], b1["owner_id"])

titles = lambda res: [t["title"] for t in res.json()]
print("alice lists:", titles(api("GET", "/tasks/", alice["access_token"])))
print("bob lists  :", titles(api("GET", "/tasks/", bob["access_token"])))
print("admin lists:", titles(api("GET", "/tasks/", admin["access_token"])))

print("\nbob reads alice's task  :", api("GET", f"/tasks/{a1['id']}", bob["access_token"]).status_code)
print("bob deletes alice's task:", api("DELETE", f"/tasks/{a1['id']}", bob["access_token"]).status_code)
print("bob reads a task that does not exist:", api("GET", "/tasks/999", bob["access_token"]).status_code)
print("admin reads alice's task:", api("GET", f"/tasks/{a1['id']}", admin["access_token"]).status_code)

res = api("PATCH", f"/tasks/{a1['id']}", alice["access_token"], json={"completed": True})
print("alice PATCH (only 'completed' sent):", res.json())
```

**Output:**

```text
created ids: 1 2 3 | owners: 2 2 3
alice lists: ['Alice: write report', 'Alice: book flights']
bob lists  : ['Bob: fix bike']
admin lists: ['Alice: write report', 'Alice: book flights', 'Bob: fix bike']

bob reads alice's task  : 404
bob deletes alice's task: 404
bob reads a task that does not exist: 404
admin reads alice's task: 200
alice PATCH (only 'completed' sent): {'title': 'Alice: write report', 'owner_id': 2, 'completed': True, 'id': 1}
```

### Roles and RBAC

`401` (no valid token) and `403` (valid token, wrong role) are different answers. An admin can promote a user, and because the role is read from the database on every request, the promotion works **at once** with Bob's existing token.

```python
print("no token       :", api("GET", "/admin/users").status_code)
res = api("GET", "/admin/users", alice["access_token"])
print("alice (user)   :", res.status_code, res.json())

res = api("GET", "/admin/users", admin["access_token"])
print("admin          :", res.status_code, [(u["username"], u["role"]) for u in res.json()])

bob_id = next(u["id"] for u in res.json() if u["username"] == "bob")
res = api("PATCH", f"/admin/users/{bob_id}/role", admin["access_token"], params={"new_role": "admin"})
print("\npromote bob    :", res.status_code, res.json())
print("bob, same token:", api("GET", "/admin/users", bob["access_token"]).status_code)

api("PATCH", f"/admin/users/{bob_id}/role", admin["access_token"], params={"new_role": "user"})
print("bob demoted    :", api("GET", "/admin/users", bob["access_token"]).status_code)
```

**Output:**

```text
no token       : 401
alice (user)   : 403 {'detail': 'Insufficient permissions'}
admin          : 200 [('admin', 'admin'), ('alice', 'user'), ('bob', 'user')]

promote bob    : 200 {'id': 3, 'username': 'bob', 'role': 'admin'}
bob, same token: 200
bob demoted    : 403
```

### Refresh-token rotation and logout

Each refresh token can be used **once**. After a refresh, the old token is dead and a new pair is in force; replaying the old one fails.

```python
old_refresh = alice["refresh_token"]

res = api("POST", "/users/refresh", json={"refresh_token": old_refresh})
new_pair = res.json()
print("refresh            :", res.status_code, "| got a different refresh token:", new_pair["refresh_token"] != old_refresh)
print("new access token   :", api("GET", "/users/me", new_pair["access_token"]).status_code)

res = api("POST", "/users/refresh", json={"refresh_token": old_refresh})
print("replay old token   :", res.status_code, res.json())

print("logout             :", api("POST", "/users/logout", json={"refresh_token": new_pair["refresh_token"]}).json())
res = api("POST", "/users/refresh", json={"refresh_token": new_pair["refresh_token"]})
print("refresh after logout:", res.status_code, res.json())
print("invented token     :", api("POST", "/users/refresh", json={"refresh_token": "made-up"}).status_code)
```

**Output:**

```text
refresh            : 200 | got a different refresh token: True
new access token   : 200
replay old token   : 401 {'detail': 'Invalid or expired refresh token'}
logout             : {'message': 'Logged out successfully'}
refresh after logout: 401 {'detail': 'Invalid or expired refresh token'}
invented token     : 401
```

Finally, look at what the database really stores for refresh tokens: only 64-character hashes and a `revoked` flag, never a token that a client could use.

```python
import sqlite3

with sqlite3.connect("my_api/app.db") as db:
    rows = db.execute(
        "SELECT u.username, length(r.token_hash), r.revoked FROM refreshtoken r JOIN user u ON u.id = r.user_id ORDER BY r.id"
    ).fetchall()
for username, hash_length, revoked in rows:
    print(f"{username:<6} hash length {hash_length} | revoked: {bool(revoked)}")
```

**Output:**

```text
admin  hash length 64 | revoked: False
alice  hash length 64 | revoked: True
bob    hash length 64 | revoked: False
alice  hash length 64 | revoked: True
```


## Hardening Checklist Before Going Live

| Topic | What to do |
|-------|------------|
| **Secrets** | Replace `SECRET_KEY` and `ADMIN_PASSWORD`; load them from the environment of the server, not from a committed file |
| **HTTPS** | Serve the API only over HTTPS, because bearer tokens and passwords are readable on plain HTTP |
| **Schema changes** | Replace `create_all()` with [Alembic migrations](09_03_Building_APIs_with_FastAPI.md#database-migrations-with-alembic) |
| **Brute force** | Rate-limit `/users/login` and `/users/register` |
| **Housekeeping** | Periodically delete expired or revoked rows from the `refreshtoken` table |
| **Token theft** | Rotation already limits it; to go further, revoke **all** of a user's refresh tokens when an already-used one is presented again |

## Clean Up & Key Takeaways

1. Split the app by responsibility: `config` → `db` → `models` → `auth` → `routers` → `main`. Each router is an `APIRouter` registered with `app.include_router()`.
2. Keep settings in `pydantic-settings` (`.env`), and keep table models separate from request/response schemas so secrets such as `hashed_password` never leave the server.
3. **Refresh-token rotation**: store only hashes, make every token single-use, and issue a new pair on each refresh.
4. **Ownership**: put the rule in one dependency and answer `404` for other people's records; take `owner_id` from the token, never from the request body.
5. **RBAC**: `require_role(...)` returns a dependency; `401` means unknown caller, `403` means known caller with insufficient rights. Seed the first admin at start-up.
