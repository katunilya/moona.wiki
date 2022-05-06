## What is monad?

Programmatically monad is a combination of 2 things:

- Container
- Binding function (`mona` uses `>>` operator override for it)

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