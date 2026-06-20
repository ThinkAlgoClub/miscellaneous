# Complete hierarchy of Python’s built‑in exceptions (Python 3.12).  
All exceptions derive from `BaseException`. The tree shows indentation; subclasses are listed under their parent.

```
BaseException
 ├── SystemExit
 ├── KeyboardInterrupt
 ├── GeneratorExit
 └── Exception
      ├── StopIteration
      ├── StopAsyncIteration
      ├── ArithmeticError
      │    ├── FloatingPointError
      │    ├── OverflowError
      │    └── ZeroDivisionError
      ├── AssertionError
      ├── AttributeError
      ├── BufferError
      ├── EOFError
      ├── ImportError
      │    └── ModuleNotFoundError
      ├── LookupError
      │    ├── IndexError
      │    └── KeyError
      ├── MemoryError
      ├── NameError
      │    └── UnboundLocalError
      ├── OSError
      │    ├── BlockingIOError
      │    ├── ChildProcessError
      │    ├── ConnectionError
      │    │    ├── BrokenPipeError
      │    │    ├── ConnectionAbortedError
      │    │    ├── ConnectionRefusedError
      │    │    └── ConnectionResetError
      │    ├── FileExistsError
      │    ├── FileNotFoundError
      │    ├── InterruptedError
      │    ├── IsADirectoryError
      │    ├── NotADirectoryError
      │    ├── PermissionError
      │    ├── ProcessLookupError
      │    └── TimeoutError
      ├── ReferenceError
      ├── RuntimeError
      │    ├── NotImplementedError
      │    └── RecursionError
      ├── SyntaxError
      │    └── IndentationError
      │         └── TabError
      ├── SystemError
      ├── TypeError
      ├── ValueError
      │    └── UnicodeError
      │         ├── UnicodeDecodeError
      │         ├── UnicodeEncodeError
      │         └── UnicodeTranslateError
      └── Warning
           ├── DeprecationWarning
           ├── PendingDeprecationWarning
           ├── RuntimeWarning
           ├── SyntaxWarning
           ├── UserWarning
           ├── FutureWarning
           ├── ImportWarning
           ├── UnicodeWarning
           ├── BytesWarning
           └── ResourceWarning
```

---

## 1. BaseException – Root of the Hierarchy

- **`BaseException`**  
  The base class for **all** built‑in exceptions. It is not meant to be directly inherited by user‑defined exceptions; use `Exception` instead.

### Direct children of `BaseException`

- **`SystemExit`**  
  Raised by `sys.exit()`. Inherits from `BaseException` (not `Exception`) so that it is not accidentally caught by code that catches `Exception`. This allows the interpreter to exit cleanly.

- **`KeyboardInterrupt`**  
  Raised when the user hits the interrupt key (usually **Ctrl+C**). Also a direct child of `BaseException` to prevent a generic `except Exception` from blocking a deliberate interruption.

- **`GeneratorExit`**  
  Raised when a generator or coroutine is closed (e.g., by its `close()` method). It directly inherits from `BaseException` for the same reason: it signals a normal, non‑error termination of a generator.

---

## 2. Exception – Base for All “Error” Exceptions

**`Exception`**  
All built‑in, non‑system‑exiting exceptions are derived from this class. All user‑defined exceptions should inherit from `Exception` (or one of its subclasses).

### 2.1 Iterator‑Related

- **`StopIteration`**  
  Raised by an iterator’s `__next__()` method to signal that there are no further items. In generators it is raised automatically on return; in `for` loops it is caught implicitly.

- **`StopAsyncIteration`**  
  The async equivalent of `StopIteration`. Raised by `__anext__()` of an asynchronous iterator to stop an `async for` loop.

### 2.2 Arithmetic Errors (`ArithmeticError`)

Base class for errors occurring during numeric calculations.

- **`FloatingPointError`**  
  Raised when a floating‑point operation fails. Not raised by default in CPython because Python relies on the hardware/software floating‑point handling; it can be enabled by configuring the fpectl module or by using `math.fp_exceptions()` in some builds.

- **`OverflowError`**  
  Raised when an arithmetic operation exceeds the maximum limit for a numeric type (e.g., `10.0 ** 309` would raise an overflow, or converting a huge float to int).

- **`ZeroDivisionError`**  
  Raised when the second operand of a division or modulo operation is zero.

### 2.3 Assertion & Attribute Errors

- **`AssertionError`**  
  Raised by an `assert` statement when its expression evaluates to `False`. Typically used for debugging and testing.

- **`AttributeError`**  
  Raised when an attribute reference (e.g., `obj.name`) or assignment fails because the object does not have that attribute.

### 2.4 Buffer & I/O Errors

- **`BufferError`**  
  Raised when a buffer‑related operation cannot be performed (e.g., a `memoryview` can’t be written to because the underlying object is not writable).

- **`EOFError`**  
  Raised by `input()` (or `raw_input()` in Python 2) when it hits an end‑of‑file condition before reading any data (e.g., Ctrl+D on Unix or Ctrl+Z on Windows).

### 2.5 Import Errors

- **`ImportError`**  
  Raised when an `import` statement fails to find the module or when a name cannot be imported from a module.

  - **`ModuleNotFoundError`**  
    A subclass of `ImportError`. Raised when a module cannot be located (e.g., `import nonexistent`). It provides a clearer description of the “not found” case.

### 2.6 Lookup Errors (`LookupError`)

Base for indexing and key errors.

- **`IndexError`**  
  Raised when a sequence subscript is out of range (e.g., `list[99]` on a list of 5 elements).

- **`KeyError`**  
  Raised when a dictionary (or other mapping) key is not found in the set of existing keys.

### 2.7 Memory & Name Errors

- **`MemoryError`**  
  Raised when an operation runs out of memory. This may be a symptom of a memory leak or simply asking for a too‑large allocation.

- **`NameError`**  
  Raised when a local or global name is not found.

  - **`UnboundLocalError`**  
    A subclass of `NameError`. Raised when a local variable is referenced before it has been assigned a value inside a function.

### 2.8 Operating System Errors (`OSError`)

Base class for errors coming from the operating system (system‑call failures).  
*Note:* The aliases `EnvironmentError`, `IOError`, and (on Windows) `WindowsError` are kept for compatibility; all of them are now the same as `OSError`.

- **`BlockingIOError`**  
  Raised when an operation would block on a non‑blocking socket (or file descriptor).

- **`ChildProcessError`**  
  Raised when an operation on a child process fails (e.g., `os.waitpid()` on a non‑existent child).

- **`ConnectionError`**  
  Base class for network connection‑related issues.

  - **`BrokenPipeError`** – Writing to a pipe/socket whose reading end has been closed.
  - **`ConnectionAbortedError`** – Connection aborted by the peer.
  - **`ConnectionRefusedError`** – Connection refused by the peer (e.g., no server listening).
  - **`ConnectionResetError`** – Connection reset by the peer.

- **`FileExistsError`**  
  Raised when trying to create a file or directory that already exists.

- **`FileNotFoundError`**  
  Raised when a file or directory is requested but does not exist.

- **`InterruptedError`**  
  Raised when a system call is interrupted by an incoming signal (e.g., pressing Ctrl+C during `time.sleep()` on Unix).

- **`IsADirectoryError`**  
  Raised when a file operation (like `open()`) is requested on a directory.

- **`NotADirectoryError`**  
  Raised when a directory operation is requested on something that is not a directory.

- **`PermissionError`**  
  Raised when a process does not have sufficient privileges to perform the operation (e.g., trying to write to a read‑only file).

- **`ProcessLookupError`**  
  Raised when a process does not exist (e.g., `os.kill()` on a nonexistent PID).

- **`TimeoutError`**  
  Raised when a system function times out at the OS level (e.g., a socket timeout).

### 2.9 Reference & Runtime Errors

- **`ReferenceError`**  
  Raised when a weak reference proxy is used after the referent has been garbage collected.

- **`RuntimeError`**  
  A generic error that does not fall into any other category. Used when the problem does not fit a more specific exception.

  - **`NotImplementedError`**  
    Raised by abstract methods that are meant to be overridden in a subclass. Also used to signal that a specific feature is not supported by a platform/library.

  - **`RecursionError`**  
    Derived from `RuntimeError`. Raised when the maximum recursion depth is exceeded (commonly by infinite recursion).

### 2.10 Syntax & System Errors

- **`SyntaxError`**  
  Raised when the parser encounters a syntax error. The error includes attributes like `filename`, `lineno`, `offset`, and `text` for detailed diagnostic.

  - **`IndentationError`**  
    Base class for incorrect indentation. Subclass of `SyntaxError`.

    - **`TabError`** – Raised when inconsistent use of tabs and spaces in indentation.

- **`SystemError`**  
  Raised when the interpreter detects an internal error. The message usually asks you to report this to the Python core team. If you see one, it’s a bug in the interpreter itself.

### 2.11 Type & Value Errors

- **`TypeError`**  
  Raised when an operation or function is applied to an object of inappropriate type (e.g., `1 + "2"`).

- **`ValueError`**  
  Raised when a function receives an argument of correct type but an invalid value (e.g., `int("xyz")`).

  - **`UnicodeError`**  
    Base class for Unicode‑related encoding/decoding errors.

    - **`UnicodeDecodeError`** – Raised when a Unicode‑related error occurs during **decoding** (bytes → string).
    - **`UnicodeEncodeError`** – Raised when a Unicode‑related error occurs during **encoding** (string → bytes).
    - **`UnicodeTranslateError`** – Raised during translation (e.g., using `str.translate()`) when a character cannot be mapped.

---

## 3. Warning – Base for Warning Categories

*Warnings are technically exceptions, but they are not “errors” and are typically handled by the `warnings` module, not by `try`/`except` flow.*

- **`Warning`** – Base class for all warning categories.

  - **`UserWarning`** – Default category for `warnings.warn()`.
  - **`DeprecationWarning`** – Base for warnings about deprecated features (aimed at developers).
  - **`PendingDeprecationWarning`** – For features that are obsolete and expected to be deprecated in the future.
  - **`SyntaxWarning`** – Warns about dubious syntactic features.
  - **`RuntimeWarning`** – Warns about dubious runtime behavior (e.g., overflow encountered in `math.log(0)`).
  - **`FutureWarning`** – Warns about changes in semantics that will occur in the future (aimed at end users).
  - **`ImportWarning`** – Warns about problems in module imports (e.g., missing `__init__.py` in a package).
  - **`UnicodeWarning`** – Warns about Unicode‑related problems.
  - **`BytesWarning`** – Warns about operations on `bytes` and `bytearray` that might be a mistake (e.g., comparing bytes and strings).
  - **`ResourceWarning`** – Warns about resource usage (e.g., unclosed file or socket). Enabled by default only in Python’s debug builds or via `PYTHONWARNINGS`.

---

### Legacy Aliases (for reference)

| Old name            | Current class |
|---------------------|----------------|
| `EnvironmentError`  | `OSError`      |
| `IOError`           | `OSError`      |
| `WindowsError`      | `OSError` (Windows only) |
| `socket.error`      | `OSError`      |

All user‑defined exceptions should inherit from `Exception` or one of its subclasses, never directly from `BaseException`.
