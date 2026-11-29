# Python Tutorial

Study notebooks for the Python course, as GitHub-readable Markdown. In every lesson each topic's **explanation** is followed directly by the **code** that demonstrates it, and the Markdown versions also show the **output** of every snippet.

## Lessons (in learning order)

| Folder | Lesson | What it covers |
| -------- | -------- | ---------------- |
| **01_Python Basics** | [Introduction](01_Python%20Basics/01_01_Introduction.md) | Introduction, setup, comments |
| | [variables](01_Python%20Basics/01_02_variables.md) | Keywords, variables, naming rules, dynamic typing, `del` |
| | [data types](01_Python%20Basics/01_03_data_types.md) | `int`, `float`, `str`, `bool` |
| | [operators](01_Python%20Basics/01_04_operators.md) | arithmetic, comparison, logical |
| | [concatenation](01_Python%20Basics/01_05_concatenation.md) | joining values with `+` |
| | [formatting output](01_Python%20Basics/01_06_formatting%20output.md) | `%`, `format()`, f-strings |
| | [user input](01_Python%20Basics/01_07_user%20input.md) | `input()` |
| | [type casting](01_Python%20Basics/01_08_type%20casting.md) | `int()`, `float()`, `str()` |
| | [Practice Code – Python Basics](01_Python%20Basics/01_09_Practice%20Code%20-%20Python%20Basics.md) | 10 practice problems, each with an explanation and expected output |
| **02_Conditional Statements** | [conditional statements](02_Conditional%20Statements/02_01_conditional%20statements.md) | `if` / `elif` / `else`, ternary, `and` `or` `not`, nested, `pass` |
| | [match and loops](02_Conditional%20Statements/02_02_match%20and%20loops.md) | `match`, `range()`, `while`, `for`, `break`, `continue` |
| | [Practice Exercises - conditional statements](02_Conditional%20Statements/02_03_Practice%20Exercises%20-%20conditional%20statements.md) | Assignments with solutions |
| | [Practice Code – Conditional Statements & Loops](02_Conditional%20Statements/02_04_Practice%20Exercises%20-%20Conditional%20Statements%20and%20Loops.md) | 18 practice problems, each with an explanation and expected output |
| **03_Strings** | [strings](03_Strings/03_01_strings.md) | slicing, f-strings, immutability, string methods |
| | [Practice Exercises - strings](03_Strings/03_02_Practice%20Exercises%20-%20strings.md) | Assignments with solutions |
| | [Practice Code – Strings](03_Strings/03_03_Practice%20Code%20-%20Strings.md) | 21 practice problems, each with an explanation and expected output |
| **04_Collections** | [list](04_Collections/04_01_Python_Collections_List.md) | lists |
| | [set](04_Collections/04_02_Python_Collections_Set.md) | sets |
| | [tuple](04_Collections/04_03_Python_Collections_Tuple.md) | tuples |
| | [dictionary](04_Collections/04_04_Python_Collections_Dictionary.md) | dictionaries |
| | [Practice code - Collections](04_Collections/04_05_Practice%20code%20-%20Collections.md) | Assignments with solutions |
| | [Practice Code – Collections (Lists, Tuples, Sets & Dictionaries)](04_Collections/04_06_Practice%20Code%20-%20Collections.md) | 23 practice problems, each with an explanation and expected output |
| **05_OOPS** | [classes and objects](05_OOPS/05_01_Class_Object_Methods_Constructor.md) | classes, objects, constructors, static methods |
| | [encapsulation and abstraction](05_OOPS/05_02_Encapsulation_and_Abstraction.md) | access modifiers, getters/setters, abstract classes |
| | [inheritance and polymorphism](05_OOPS/05_03_Inheritance_and_Polymorphism.md) | inheritance types, `super()`, overriding, overloading |
| | [Practice Exercises OOP](05_OOPS/05_04_Practice_Exercises_OOP.md) | OOP exercises |
| | [Practice Code – Object-Oriented Programming](05_OOPS/05_05_Practice%20Code%20-%20OOP.md) | 16 practice problems, each with an explanation and expected output |
| **06_Functions** | [functions](06_Functions/06_01_Functions.md) | arguments, `*args`, return values, scope |
| | [Practice Code – Functions](06_Functions/06_02_Practice%20Code%20-%20Functions.md) | 20 practice problems, each with an explanation and expected output |
| **07_Modules and Packages** | [modules](07_Modules%20and%20Packages/07_01_Modules.md) | importing modules and classes |
| | [packages](07_Modules%20and%20Packages/07_01_Packages.md) | packages, nested packages, `sys.path` |
| | [Practice Code – Modules and Packages](07_Modules%20and%20Packages/07_02_Practice%20Code%20-%20Modules%20and%20Packages.md) | 18 practice problems, each with an explanation and expected output |
| **08_JSON** | [JSON](08_JSON/08_01_JSON.md) | `loads` / `dumps` / `load` / `dump`, type mapping, custom classes, nested data, Pydantic & `jsonschema`, `JSONDecodeError` |
| | [Practice Code – JSON](08_JSON/08_02_Practice%20Code%20-%20JSON.md) | 6 practice problems, each with an explanation and expected output |
| **09_REST APIs** | [REST APIs](09_REST%20APIs/09_01_REST_APIs.md) | `requests`: CRUD, error handling & status codes, `Session` & authentication (Bearer, Basic, cookie, API key, OAuth), `.env` secrets, automatic retries, pagination |
| | [Async API Client](09_REST%20APIs/09_02_Async_API_Client.md) | `async` / `await`, `httpx.AsyncClient`, `tenacity` retries, `Retry-After`, `gather()` + `Semaphore` |
| | [Building APIs with FastAPI](09_REST%20APIs/09_03_Building_APIs_with_FastAPI.md) | routes, automatic validation, async SQLModel (SQLite / PostgreSQL), Alembic migrations |
| | [Authentication, JWT & Permissions](09_REST%20APIs/09_04_Auth_RBAC_and_Permissions.md) | Argon2 password hashing, JWT access tokens, `OAuth2PasswordBearer`, protected routes |
| | [Production FastAPI Project](09_REST%20APIs/09_05_Production_FastAPI_Project.md) | modular project layout, refresh-token rotation, per-user ownership, admin RBAC |
| | [Practice Code – REST APIs](09_REST%20APIs/09_06_Practice%20Code%20-%20REST%20APIs.md) | 19 practice problems, each with an explanation and expected output |
| **10_File Handling** | [file handling](10_File%20Handling/10_01_File_Handling.md) | read / write / append, files and folders |
| | [Practice Code – File Handling](10_File%20Handling/10_02_Practice%20Code%20-%20File%20Handling.md) | 19 practice problems, each with an explanation and expected output |
| **11_Exceptions** | [exceptions](11_Exceptions/11_02_Exceptions.md) | `try` / `except` / `else` / `finally`, `raise`, custom exceptions |
| | [Practice Code – Exceptions](11_Exceptions/11_03_Practice%20Code%20-%20Exceptions.md) | 21 practice problems, each with an explanation and expected output |
| **12_Practice_Codes** | [Practice Codes index](12_Practice_Codes/README.md) | 104 interview-style problems organised by topic (see below) |

### 12_Practice_Codes – by topic

| Topic | Covers |
| ------- | -------- |
| [Strings](12_Practice_Codes/12_01_Strings.md) | string manipulation, validation, KMP, text justification |
| [Lists and Arrays](12_Practice_Codes/12_02_Lists_and_Arrays.md) | two pointers, sliding window, prefix sums, intervals |
| [Sets and Dictionaries](12_Practice_Codes/12_03_Sets_and_Dictionaries.md) | hashing, `Counter`, grouping, sorting dicts |
| [Math and Number Logic](12_Practice_Codes/12_04_Math_and_Number_Logic.md) | FizzBuzz, GCD/LCM, primes, Roman numerals |
| [Searching and Sorting](12_Practice_Codes/12_05_Searching_and_Sorting.md) | binary search, sorts, quickselect, binary search on answer |
| [Recursion and Dynamic Programming](12_Practice_Codes/12_06_Recursion_and_Dynamic_Programming.md) | recursion, memoization, DP |
| [Data Structures](12_Practice_Codes/12_07_Data_Structures.md) | stack, queue, linked list, tree, graph, LRU cache |
| [Files, JSON and Regex](12_Practice_Codes/12_08_Files_JSON_and_Regex.md) | CSV/JSON/XML/YAML, logs, diffing, schema validation, regex |

## How to use

1. **Read on GitHub** – open any lesson; code and output are shown together.
2. **Run it yourself** – copy the code blocks into VS Code or JupyterLab (Python 3).
3. Code that calls `input()` asks you to type an answer.

Requirements: **Python 3.10 or newer** (the `match` statement). Lessons 01–07 and 10–11 need nothing else. Lesson 08 (JSON) uses `pydantic` and `jsonschema` in its validation section only (`pip install pydantic jsonschema`), and lesson 09 (REST APIs) needs `requests` and `python-dotenv` in its first lesson (`pip install requests python-dotenv`), then `httpx`, `tenacity`, `fastapi`, `uvicorn`, `sqlmodel`, `aiosqlite`, `alembic`, `pyjwt`, `pwdlib[argon2]`, `python-multipart` and `pydantic-settings` for the async and FastAPI lessons (each lesson lists its own `pip install`). Some Practice Codes topics use extra packages; each file says which.

The *Modules and Packages* lessons create their own small example files, so nothing else has to be kept next to them.

> The outputs shown in the lessons were generated by running the code with Python 3.12. Memory addresses and similar details can differ on your machine.
