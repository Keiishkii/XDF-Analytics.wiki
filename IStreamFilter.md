# IStreamFilter Overview

The **`IStreamFilter`** class defines the base interface for all stream‑filtering operations used within the XDF-Analytics library. It provides a consistent structure that allows different filtering options to be applied to a `SessionAnalytics` object without requiring additional logic.

At its core, an `IStreamFilter`:

- Acts as an abstract filter definition.
- Exposes a single method, `evaluate(analytics)`, which receives a `SessionAnalytics` instance.
- Returns either the original analytics object or a modified copy, depending on the filter’s implementation.

Custom filters can inherit from `IStreamFilter` and override `evaluate()` to implement specialised filtering logic while remaining compatible with the broader analytics pipeline.

---

<details>
<summary><strong>Show Source Code</strong></summary>

```python
class IStreamFilter:
    def __init__(self): pass
    def evaluate(self, analytics: SessionAnalytics) -> SessionAnalytics:
        return analytics
