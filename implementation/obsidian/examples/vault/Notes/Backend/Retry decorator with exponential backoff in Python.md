---
type: snippet
status: settled
origin: human_generated
up:
  - "[[Backend MOC]]"
tags: [python]
created: 2026-12-02
---

# Retry decorator with exponential backoff in Python

## What it does

retries a function on the given exceptions, waiting 0.5s, 1s, 2s… plus a little jitter.

## Code

```python
import random, time
from functools import wraps

def retry(times=3, base=0.5, on=(Exception,)):
    def deco(fn):
        @wraps(fn)
        def wrapper(*args, **kwargs):
            for attempt in range(times):
                try:
                    return fn(*args, **kwargs)
                except on:
                    if attempt == times - 1:
                        raise
                    time.sleep(base * 2 ** attempt + random.uniform(0, 0.1))
        return wrapper
    return deco
```

## Usage

`@retry(times=5, on=(TimeoutError,))`. never on non-idempotent calls.
