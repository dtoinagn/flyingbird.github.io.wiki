## ✅ Core Language Features
- **PEP** – Python Enhancement Proposals (e.g., PEP 8, PEP 484)
- **GIL (Global Interpreter Lock)** – Important for CPython concurrency
- **Duck Typing** – Type inferred by behavior, not class
- **Generators & `yield`** – Lazy iterators, memory-efficient
- **Decorators** – Modify function/class behavior using `@`
- **Context Managers (`with`)** – Automatic setup/cleanup (`__enter__`, `__exit__`)
- **Comprehensions** – List, dict, set, generator expressions
- **F-Strings** – `f"Hello, {name}"`
- **Walrus Operator (`:=`)** – Assignment in expressions
- **Unpacking** – `a, b = some_tuple`
- **Enums** – Symbolic constants (`Enum` class)
- **Data Classes** – Simplified class boilerplate (`@dataclass`)
- **`__slots__`** – Memory optimization for class attributes
- **Abstract Base Classes (ABC)** – Interfaces in Python

---

## 🔁 Control Flow & Iteration
- **`for`, `while`, `break`, `continue`, `else` on loops**
- **Iterators vs Iterables** – Implements `__iter__` and `__next__`
- **`zip()`, `map()`, `filter()`** – Functional tools
- **`any()`, `all()`, `enumerate()`**

---

## 🧰 OOP and Functional Programming
- **MRO (Method Resolution Order)** – Lookup order in inheritance
- **Descriptors** – `__get__`, `__set__`, `__delete__`
- **`@property`** – Attribute access control
- **Closures** – Functions capturing enclosing scope
- **Higher-Order Functions** – Functions that take/return functions
- **`functools.partial`** – Pre-fill arguments
- **Callable Classes** – Implement `__call__`

---

## 🔢 Data Structures
- **Built-ins** – `list`, `tuple`, `dict`, `set`, `frozenset`
- **collections module**:
  - `Counter`, `deque`, `defaultdict`, `OrderedDict`, `namedtuple`, `ChainMap`
- **`heapq`** – Heap/priority queue
- **`bisect`** – Binary search helpers

---

## 🧵 Concurrency & Parallelism
- **Threading vs Multiprocessing**
- **`asyncio`, `async def`, `await`**
- **Futures / Executors / Event Loop**
- **Coroutines / Tasks**
- **GIL implications**
- **Libraries**: `aiohttp`, `Trio`, `Curio`

---

## 🧪 Testing and Debugging
- **Testing**: `unittest`, `pytest`, `doctest`
- **Mocking**: `unittest.mock`
- **Fixtures, Assertions**
- **Coverage tools**: `coverage.py`
- **Debuggers**: `pdb`, `ipdb`

---

## 📦 Packaging & Environments
- **Virtual Environments**: `venv`, `virtualenv`, `pipenv`, `poetry`
- **Project Setup**: `setup.py`, `pyproject.toml`
- **Editable Installs**: `pip install -e .`
- **Namespaces & `__init__.py`**
- **Wheel vs Source Distribution**
- **Entry Points**

---

## 🛠️ Tooling & DevOps
- **Linters**: `flake8`, `pylint`
- **Formatters**: `black`, `autopep8`
- **Type Checkers**: `mypy`, `pyright`
- **Import Sorters**: `isort`
- **Security Audits**: `bandit`
- **Task Automation**: `tox`, `nox`
- **Docker / CI/CD**

---

## 🔐 Typing & Static Analysis
- **Type Hints** – `def f(x: int) -> str`
- **`typing` Module**:
  - `List`, `Dict`, `Union`, `Optional`, `Literal`, `Callable`, `Protocol`, `Final`
- **Generics & TypeVar**
- **`TypedDict`, `NewType`**
- **Structural vs Nominal Typing**

---

## 📊 Performance & Memory
- **Profiling**: `cProfile`, `line_profiler`, `memory_profiler`
- **Big-O Notation**
- **`functools.lru_cache`** – Memoization
- **MemoryView / Buffer Protocol**
- **Reference Counting & Garbage Collection (GC)**

---

## 🔄 Serialization & Data Handling
- **Built-in**: `json`, `pickle`, `marshal`, `csv`, `xml`
- **3rd Party**: `PyYAML`, `ujson`
- **Structured Formats**: Avro, Protobuf
- **S3 / Pandas / NumPy / HDF5**

---

## 🌐 Networking & Web
- **HTTP Clients**: `requests`, `httpx`, `aiohttp`
- **Frameworks**: Flask, FastAPI, Django
- **WSGI / ASGI**
- **Sockets / WebSockets**

---

## 📈 Data Science / ML (Optional)
- **Pandas, NumPy, Matplotlib, Seaborn**
- **Scikit-learn**
- **PyTorch / TensorFlow**
- **SageMaker SDK, Feature Store**
- **Glue / PySpark**

---

## 🔁 Design Patterns
- **Factory, Singleton, Observer, Decorator, Strategy**
- **Command, Repository**
- **Context Object**

---
