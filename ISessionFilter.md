# ISessionFilter Overview

The **`ISessionFilter`** class defines the base interface for all session‑filtering operations used within the XDF-Analytics library. It provides a consistent structure that allows different filtering options to be applied to an `ExperimentAnalytics` object without requiring additional logic.

At its core, an `ISessionFilter`:

- Acts as an abstract filter definition.
- Exposes a single method, `evaluate(analytics)`, which receives a `ExperimentAnalytics` instance.
- Returns either the original analytics object or a modified copy, depending on the filter’s implementation.

Custom filters can inherit from `ISessionFilter` and override `evaluate()` to implement specialised filtering logic while remaining compatible with the broader analytics pipeline.

---

<details>
<summary><strong>Show Source Code</strong></summary>

```python
class ISessionFilter:
    def __init__(self): pass
    def evaluate(self, experiment_analytics: ExperimentAnalytics) -> ExperimentAnalytics:
        return experiment_analytics
