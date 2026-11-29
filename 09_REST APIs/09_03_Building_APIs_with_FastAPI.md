# Building APIs with FastAPI

> [← Course index](../README.md)

The previous lessons *called* other people's APIs. Now you switch sides and **build** one. **FastAPI** is a modern Python web framework: you write ordinary functions with type hints, and it validates the incoming data (using the **Pydantic** models you met in the [JSON lesson](../08_JSON/08_01_JSON.md#validating-json-pydantic-vs-jsonschema)), converts it, documents it and serves it.

## Framework Comparison

| Framework | Best For | Key Features |
| :--- | :--- | :--- |
| **FastAPI** | Modern, high-performance APIs | Automatic interactive docs (Swagger UI), native `async` support, automatic validation via type hints |
| **Flask** | Simple microservices & prototypes | Lightweight, minimal boilerplate, extensible with plugins |
| **Django REST Framework** | Large, database-heavy apps | Built-in authentication, serialization and ORM out of the box |

> 🧪 How the outputs were made: each example below is saved as a file, the server is started with `uvicorn`, and the calls are made with the **`requests`** library from [lesson 09_01](09_01_REST_APIs.md). In practice you run the server in one terminal and the client code in another (or use the browser: see the docs page below).

## A Basic In-Memory CRUD API

The smallest useful API keeps its data in a Python dictionary, so you can focus on how FastAPI works. Install it with:

```bash
pip install fastapi uvicorn
```

Save this as `main.py`:

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI(title="Task Manager API")


class Task(BaseModel):
    title: str
    completed: bool = False


tasks = {
    1: {"title": "Learn FastAPI", "completed": False}
}


@app.get("/tasks")
def get_tasks():
    return tasks


@app.get("/tasks/{task_id}")
def get_task(task_id: int):
    if task_id not in tasks:
        raise HTTPException(status_code=404, detail="Task not found")
    return tasks[task_id]


@app.post("/tasks", status_code=201)
def create_task(task: Task):
    new_id = max(tasks.keys(), default=0) + 1
    tasks[new_id] = task.model_dump()
    return {"id": new_id, **tasks[new_id]}


@app.put("/tasks/{task_id}")
def update_task(task_id: int, updated_task: Task):
    if task_id not in tasks:
        raise HTTPException(status_code=404, detail="Task not found")
    tasks[task_id] = updated_task.model_dump()
    return {"id": task_id, **tasks[task_id]}


@app.delete("/tasks/{task_id}")
def delete_task(task_id: int):
    if task_id not in tasks:
        raise HTTPException(status_code=404, detail="Task not found")
    del tasks[task_id]
    return {"message": "Task deleted"}
```

How the pieces fit together:

| Piece | What it does |
|-------|--------------|
| `app = FastAPI(...)` | The application object; `uvicorn` serves it |
| `@app.get("/tasks/{task_id}")` | A **route**: HTTP method + URL pattern. `{task_id}` is a **path parameter** |
| `task_id: int` | The type hint makes FastAPI convert the URL text to `int`, or answer `422` if it is not a number |
| `task: Task` | A parameter typed with a Pydantic model is read from the **JSON request body** and validated |
| `raise HTTPException(404, ...)` | Stops the function and sends an error response with that status |
| `status_code=201` | The status sent on success (the default is `200`) |

Run the server (`--reload` restarts it whenever you save the file, which is handy while developing):

```bash
uvicorn main:app --reload
```

Open **http://127.0.0.1:8000/docs** for the interactive **Swagger UI**, where you can try every route from the browser. FastAPI generates it, and the machine-readable **OpenAPI** description it is built from, automatically from your type hints (`/redoc` shows an alternative page).


Now call the running server with `requests`, exactly as you would call any other API:

```python
import requests

BASE = "http://127.0.0.1:8000"

print("GET all    :", requests.get(f"{BASE}/tasks", timeout=10).json())
print("POST       :", requests.post(f"{BASE}/tasks", json={"title": "Write a lesson"}, timeout=10).json())
print("GET one    :", requests.get(f"{BASE}/tasks/2", timeout=10).json())
print("PUT        :", requests.put(f"{BASE}/tasks/2", json={"title": "Write a lesson", "completed": True}, timeout=10).json())

res = requests.delete(f"{BASE}/tasks/2", timeout=10)
print("DELETE     :", res.status_code, res.json())

res = requests.get(f"{BASE}/tasks/2", timeout=10)
print("After that :", res.status_code, res.json())

print("Docs routes:", sorted(requests.get(f"{BASE}/openapi.json", timeout=10).json()["paths"]))
```

**Output:**

```text
GET all    : {'1': {'title': 'Learn FastAPI', 'completed': False}}
POST       : {'id': 2, 'title': 'Write a lesson', 'completed': False}
GET one    : {'title': 'Write a lesson', 'completed': False}
PUT        : {'id': 2, 'title': 'Write a lesson', 'completed': True}
DELETE     : 200 {'message': 'Task deleted'}
After that : 404 {'detail': 'Task not found'}
Docs routes: ['/tasks', '/tasks/{task_id}']
```

> 💡 Look at the first line of output: the dictionary keys `1` and `2` are integers in Python, but **JSON object keys are always strings**, so the client sees `"1"`. A real API therefore returns a **list** of objects that each contain their `id`, which is what the database version below does.

FastAPI validates for you. Send a body that does not match the `Task` model and you get a **`422 Unprocessable Entity`** with a precise description (the exact text comes from Pydantic), without a single `if` in your code. The path parameter is checked as well.

```python
res = requests.post(f"{BASE}/tasks", json={"completed": True}, timeout=10)      # "title" is missing
error = res.json()["detail"][0]
print(res.status_code, "| where:", error["loc"], "| why:", error["msg"])

res = requests.get(f"{BASE}/tasks/abc", timeout=10)                             # "abc" is not an int
error = res.json()["detail"][0]
print(res.status_code, "| where:", error["loc"], "| why:", error["msg"])
```

**Output:**

```text
422 | where: ['body', 'title'] | why: Field required
422 | where: ['path', 'task_id'] | why: Input should be a valid integer, unable to parse string as an integer
```


## Connecting a Database with SQLModel (SQLite & PostgreSQL)

A dictionary disappears when the server stops. **SQLModel** combines Pydantic (validation) and SQLAlchemy (database access): one class describes both the **table** and the **data shape**. The server should also stay responsive while it waits for the database, so this lesson uses the **async** flavour (the `async` / `await` idea from the [previous lesson](09_02_Async_API_Client.md#async--await-in-one-minute)).

```bash
pip install fastapi uvicorn sqlmodel
# Async drivers: SQLite and PostgreSQL
pip install aiosqlite asyncpg
# For PostgreSQL with the synchronous driver instead:
pip install psycopg2-binary
```

The design uses **three classes**, a pattern you will meet again in the next lessons:

| Class | Purpose |
|-------|---------|
| `TaskBase` | The fields shared by everything (`title`, `completed`) |
| `Task(TaskBase, table=True)` | The **database table**, adding the `id` primary key |
| `TaskCreate(TaskBase)` | What a client may **send** when creating a task (no `id`: the database assigns it) |

Save as `async_main.py`:

```python
from contextlib import asynccontextmanager
from typing import Annotated, Optional

from fastapi import Depends, FastAPI, HTTPException
from sqlalchemy.ext.asyncio import async_sessionmaker, create_async_engine
from sqlmodel import Field, SQLModel, select
from sqlmodel.ext.asyncio.session import AsyncSession


class TaskBase(SQLModel):
    title: str = Field(index=True)
    completed: bool = Field(default=False)


class Task(TaskBase, table=True):
    id: Optional[int] = Field(default=None, primary_key=True)


class TaskCreate(TaskBase):
    pass


# SQLite Async:
DATABASE_URL = "sqlite+aiosqlite:///./async_tasks.db"
# PostgreSQL Async:
# DATABASE_URL = "postgresql+asyncpg://user:password@localhost:5432/dbname"

async_engine = create_async_engine(DATABASE_URL, echo=False)
async_session_factory = async_sessionmaker(
    async_engine, class_=AsyncSession, expire_on_commit=False
)


@asynccontextmanager
async def lifespan(app: FastAPI):
    # Runs once at start-up: create the tables if they do not exist yet
    async with async_engine.begin() as conn:
        await conn.run_sync(SQLModel.metadata.create_all)
    yield


async def get_session():
    async with async_session_factory() as session:
        yield session


AsyncSessionDep = Annotated[AsyncSession, Depends(get_session)]
app = FastAPI(title="Async Task API", lifespan=lifespan)


@app.post("/tasks", response_model=Task, status_code=201)
async def create_task(task: TaskCreate, session: AsyncSessionDep):
    db_task = Task.model_validate(task)
    session.add(db_task)
    await session.commit()
    await session.refresh(db_task)
    return db_task


@app.get("/tasks", response_model=list[Task])
async def read_tasks(session: AsyncSessionDep, offset: int = 0, limit: int = 100):
    result = await session.exec(select(Task).offset(offset).limit(limit))
    return result.all()


@app.get("/tasks/{task_id}", response_model=Task)
async def read_task(task_id: int, session: AsyncSessionDep):
    task = await session.get(Task, task_id)
    if not task:
        raise HTTPException(status_code=404, detail="Task not found")
    return task


@app.delete("/tasks/{task_id}")
async def delete_task(task_id: int, session: AsyncSessionDep):
    task = await session.get(Task, task_id)
    if not task:
        raise HTTPException(status_code=404, detail="Task not found")
    await session.delete(task)
    await session.commit()
    return {"message": "Task deleted"}
```

Three ideas in this file are worth knowing by name:

- **`lifespan`**: code before `yield` runs once at start-up (here: create the tables), code after it at shutdown.
- **Dependency injection (`Depends`)**: FastAPI calls `get_session()` for every request, hands the session to your function, and closes it afterwards. `Annotated[AsyncSession, Depends(get_session)]` is saved as the alias `AsyncSessionDep`, so every route declares it in one short word.
- **`response_model`**: filters and documents what the route returns.
- **`offset` / `limit`** are plain function parameters with defaults, so FastAPI treats them as **query parameters**: `GET /tasks?offset=1&limit=2` (the same paging idea as in [09_01](09_01_REST_APIs.md#handling-api-pagination)).


```python
BASE = "http://127.0.0.1:8001"

for title in ("Buy milk", "Write code", "Go running"):
    res = requests.post(f"{BASE}/tasks", json={"title": title}, timeout=10)
    print(res.status_code, res.json())

print("\nPage 2 (offset=1, limit=2):", requests.get(f"{BASE}/tasks", params={"offset": 1, "limit": 2}, timeout=10).json())
print("One task                  :", requests.get(f"{BASE}/tasks/1", timeout=10).json())

print("\nDELETE:", requests.delete(f"{BASE}/tasks/1", timeout=10).json())
res = requests.get(f"{BASE}/tasks/1", timeout=10)
print("Again :", res.status_code, res.json())
```

**Output:**

```text
201 {'completed': False, 'id': 1, 'title': 'Buy milk'}
201 {'completed': False, 'id': 2, 'title': 'Write code'}
201 {'completed': False, 'id': 3, 'title': 'Go running'}

Page 2 (offset=1, limit=2): [{'completed': False, 'id': 2, 'title': 'Write code'}, {'completed': False, 'id': 3, 'title': 'Go running'}]
One task                  : {'completed': False, 'id': 1, 'title': 'Buy milk'}

DELETE: {'message': 'Task deleted'}
Again : 404 {'detail': 'Task not found'}
```


Because the data now lives in `async_tasks.db`, it **survives a restart**. To switch to PostgreSQL, only `DATABASE_URL` changes.

### Critical Async Gotchas

* **Set `expire_on_commit=False`** (as in `async_sessionmaker` above). By default SQLAlchemy marks every object as "expired" after `commit()` and silently reloads it from the database on the next attribute access. In async code that hidden reload is not allowed and raises a **`MissingGreenlet`** error.
* **Eager-load relationships.** The same hidden loading happens when you read a relationship such as `user.tasks`. Load it explicitly in the query instead: `select(User).options(selectinload(User.tasks))`.

## Database Migrations with Alembic

`create_all()` only creates tables that are **missing**; it never changes an existing table. As soon as you add a column to a model, you need a **migration**: a small versioned script that alters the real database. **Alembic** writes these scripts by comparing your models with the database and applies them in order, so every environment can be brought to the same version.

```bash
pip install alembic
alembic init migrations
```

The demo below lives in its own folder (`alembic_demo/`) and uses a model module, `app/models.py`. Alembic must be able to **import your models**, so in real projects they go in a module like this (the next lesson uses exactly this layout).


```python
from typing import Optional
from sqlmodel import Field, SQLModel


class Task(SQLModel, table=True):
    id: Optional[int] = Field(default=None, primary_key=True)
    title: str = Field(index=True)
    completed: bool = Field(default=False)
```


Three one-time edits connect Alembic to your project:

**1.** In `alembic.ini`, point it at the database. Alembic uses a **synchronous** URL, so this is the same SQLite file the async app opens as `sqlite+aiosqlite:///...`:

```ini
sqlalchemy.url = sqlite:///./tasks.db
```

**2.** In `migrations/env.py`, hand Alembic your models' metadata (import **every** `table=True` class so that it is registered):

```python
from sqlmodel import SQLModel
from app.models import Task          # import all table=True models

target_metadata = SQLModel.metadata
```

*(Add `render_as_batch=True` inside `context.configure(...)` if you alter columns on SQLite, because SQLite cannot modify a column in place.)*

**3.** In `migrations/script.py.mako` (the template for new migration files), add `import sqlmodel` below `import sqlalchemy as sa`. SQLModel columns are written as `sqlmodel.sql.sqltypes.AutoString()`, and without that import every generated migration crashes with `NameError: name 'sqlmodel' is not defined`.


Now generate the first migration from the model, apply it, and check where the database stands. (The revision IDs, the hexadecimal names, are random, so yours will differ.)

```python
sh("alembic", "revision", "--autogenerate", "-m", "create task table")
sh("alembic", "upgrade", "head")
sh("alembic", "current")
```

**Output:**

```text
$ alembic revision --autogenerate -m "create task table"
INFO  [alembic.autogenerate.compare.tables] Detected added table 'task'
INFO  [alembic.autogenerate.compare.constraints] Detected added index 'ix_task_title' on '('title',)'
Generating ./migrations/versions/10749cb5f40b_create_task_table.py ...  done
$ alembic upgrade head
INFO  [alembic.runtime.migration] Running upgrade  -> 10749cb5f40b, create task table
$ alembic current
10749cb5f40b (head)
```

Open the generated file in `migrations/versions/` to see what Alembic wrote. Every migration has an `upgrade()` that applies the change and a `downgrade()` that undoes it:

```python
script = next((ROOT / "migrations" / "versions").glob("*.py")).read_text()
print(script[script.index("def upgrade"):].strip())
```

**Output:**

```text
def upgrade() -> None:
    """Upgrade schema."""
    # ### commands auto generated by Alembic - please adjust! ###
    op.create_table('task',
    sa.Column('id', sa.Integer(), nullable=False),
    sa.Column('title', sqlmodel.sql.sqltypes.AutoString(), nullable=False),
    sa.Column('completed', sa.Boolean(), nullable=False),
    sa.PrimaryKeyConstraint('id')
    )
    op.create_index(op.f('ix_task_title'), 'task', ['title'], unique=False)
    # ### end Alembic commands ###


def downgrade() -> None:
    """Downgrade schema."""
    # ### commands auto generated by Alembic - please adjust! ###
    op.drop_index(op.f('ix_task_title'), table_name='task')
    op.drop_table('task')
    # ### end Alembic commands ###
```

Now change the model by adding a `priority` column and migrate again. The existing data stays in place; only the new column is added.

```python
from typing import Optional
from sqlmodel import Field, SQLModel


class Task(SQLModel, table=True):
    id: Optional[int] = Field(default=None, primary_key=True)
    title: str = Field(index=True)
    completed: bool = Field(default=False)
    priority: int = Field(default=0)          # <- new column
```

```python
sh("alembic", "revision", "--autogenerate", "-m", "add priority")
sh("alembic", "upgrade", "head")
sh("alembic", "history")
sh("alembic", "downgrade", "-1")
sh("alembic", "current")
```

**Output:**

```text
$ alembic revision --autogenerate -m "add priority"
INFO  [alembic.autogenerate.compare.tables] Detected added column 'task.priority'
Generating ./migrations/versions/1c3d153bc970_add_priority.py ...  done
$ alembic upgrade head
INFO  [alembic.runtime.migration] Running upgrade 10749cb5f40b -> 1c3d153bc970, add priority
$ alembic history
10749cb5f40b -> 1c3d153bc970 (head), add priority
<base> -> 10749cb5f40b, create task table
$ alembic downgrade -1
INFO  [alembic.runtime.migration] Running downgrade 1c3d153bc970 -> 10749cb5f40b, add priority
$ alembic current
10749cb5f40b
```

### Commands Cheat Sheet

| Command | Description |
| :--- | :--- |
| `alembic revision --autogenerate -m "msg"` | Generates a migration script from model changes |
| `alembic upgrade head` | Applies all pending migrations |
| `alembic downgrade -1` | Rolls back the last migration |
| `alembic current` | Shows the current database revision |
| `alembic history` | Lists all migration revisions |

> ⚠️ **Always read the generated script before applying it.** Autogenerate compares models with the database and can misread a *renamed* column as "drop the old one, add a new one", which would delete data.

## Clean Up & Key Takeaways

1. A FastAPI route is a function decorated with the HTTP method and path; **type hints** decide where each value comes from (path, query string or JSON body) and are validated automatically (`422` on failure).
2. `/docs` gives you free, interactive documentation; `uvicorn main:app --reload` runs the app in development.
3. Use the **three-class pattern**: a shared base, a `table=True` class for the database and a separate model for what clients send.
4. Provide the database session with `Depends()`, create tables in `lifespan`, and in async code set **`expire_on_commit=False`** and eager-load relationships.
5. `create_all()` never alters existing tables: use **Alembic** migrations (`revision --autogenerate`, then `upgrade head`) and read each generated script first.

> ➡️ **Next:** [Authentication, JWT & Permissions](09_04_Auth_RBAC_and_Permissions.md) protects an API so that only logged-in users can use it.
