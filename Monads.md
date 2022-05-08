## What is monad?

Programmatically monad is a combination of 2 things:

- Container
- Binding function

Container is some shell for value that provides additional meta-information about how we should process this value. Binding function is actual implementation of this processing. Generally it can be completely anything, but there are a few common and useful abstractions that we are going to discuss.

## `Result` monad

Let's look at some common problem in Python (and actually any language). Specifically let's talk about Python `dict`. Widely used way of extracting value from `dict` is []:

```python
dct = {
   "name": "John Doe",
   "age": 33,
}

name = dct["name"]
```

This is ok as far as we ask for values with keys that are present in the dictionary, but when we'll try to extract `"city"` for example we are going to get `KeyError`. This actually means that this function interface is not `TKey -> TValue`, but `TKey -> TValue | Exception`. Thus whenever we call it we need to consider both of this outputs all the time. This leads to so called Pyramid of Doom. This specific case leads us to additional `try-except` block that makes code more complex as it is just shallow `if-else` construction.

### How monads can solve this situation?

Let's think what this 2 outputs mean. If we got some actual value than we do something else next. On the other hand if we bump into `Exception` than we need to handle it, but commonly just do nothing and return or raise it next. We have 2 roads we can go - success road and failure road. How we can handle it?

Let's write a simple function, that would execute passed function on passed value only in case one is not Exception (Python 3.10):

```python
def bind(f, cnt):
   match cnt:
      case Exception():
         return cnt
      case value:
         return f(cnt)
```

With this bind function we can stop raising exception all the time and instead return them and explicitly mark that this function can fail for some reason. Like this:

```python
from pathlib import Path
import numpy as np


def read_image(path: Path) -> np.ndarray | Exception:
   ...

def convert_to_grayscale(image: np.ndarray) -> np.ndarray:
   ...

p: Path = ...
bind(convert_to_grayscale, read_image(p))
```

However this syntax is not really good-looking and it's hard to read what is going on here. This is why we need pipelines for story-telling style of programs.

---

## Monads API

- `Pipe` for executing sync functions as some pipeline
   - Binding functions
      - `then: (pipe, f) -> pipe)`
      - `then_future: (pipe, f) -> future`
      - `then_result: (pipe, f) -> result`
      - `then_maybe: (pipe, f) -> maybe`
      - `then_future_result: (pipe, f) -> future_result`
      - `then_future_maybe: (pipe, f) -> future_maybe`
- `Future` for executing async (and sync) function as some pipeline style
   - Binding functions
      - `then: (future, f) -> future)`
      - `then_future: (future, f) -> future`
- `Result` for handling sync functions that might raise or return exception 
   - Containers
      - `Success`
      - `Failure`
   - Binding functions
      - `then: (success, f) -> result`
      - `otherwise: (failure, f) -> result`
      - `then_future: (success, f) -> future_result`
      - `otherwise_future: (failure, f) -> future_result`
- `FutureResult` for handling async (and sync) function that might raise of return exception
   - Containers
      - `FutureSuccess`
      - `FutureFailure`
   - Binding functions
      - `then: (future_success, f) -> future_result`
      - `otherwise: (future_failure, f) -> future_result`
      - `then_future: (future_success, f) -> future_result`
      - `otherwise_future: (future_failure, f) -> future_result`
- `Maybe` for handling sync functions that might return `None`
   - Containers
      - `Some`
      - `Nothing`
   - Binding functions
      - `then: (some, f) -> maybe`
      - `otherwise: (nothing, f) -> maybe`
      - `then_future: (some, f) -> future_maybe`
      - `otherwise_future: (nothing, f) -> future_maybe`
- `FutureMaybe` for handling async (and sync) functions that might return `None`
   - Containers
      - `FutureSome`
      - `FutureNothing`
   - Binding functions
      - `then: (future_some, f) -> future_maybe`
      - `otherwise: (future_nothing, f) -> future_maybe`
      - `then_future: (future_some, f) -> future_maybe`
      - `otherwise_future: (future_nothing, f) -> future_maybe`
