https://stackoverflow.com/questions/308999/what-does-functools-wraps-do


```python
from functools import wraps

def logged(func):
    def with_logging(*args, **kwargs):
        print(func.__name__ + "was called")
        return func(*args, **kwargs)
    return with_logging

@logged
def f(x):
    return x + x*x

f(5)
```



```python

F = TypeVar("F", bound=Callable[..., Any])

    @wraps(func)
    def wrapper(self: Any, *args: Any, **kwargs: Any) -> Any:
        if self.read_only:
            raise RuntimeError(
                f"Cannot perform '{func.__name__}' on read-only graph. "
                f"Use ToMemoryTransform to create a writable copy. "
                f"See: https://zozonz.github.io/gnn-data/latest/components/transforms/to_memory/"
            )
        return func(self, *args, **kwargs)

    return wrapper  # type: ignore[return-value]
```