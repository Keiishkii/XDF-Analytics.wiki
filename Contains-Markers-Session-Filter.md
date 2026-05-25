# ContainsMarkersSessionFilter Overview

The **`ContainsMarkersSessionFilter`** class is a session filter, inheriting from the ISessionFilter class, used to include only those sessions that contain specific markers within a designated marker stream. It operates on an `ExperimentAnalytics` object, evaluating each session and retaining only the ones that meet the marker criteria.

This filter is useful when:

- You want to analyse only sessions that contain certain experimental events.
- Some sessions may be incomplete, missing markers, or contain empty marker streams.

The filter works by:

- Checking that the required marker stream exists in each session.
- Ensuring the stream is not empty.
- Verifying that **all** specified markers appear at least once.
- Finally, returning a new `ExperimentAnalytics` object containing only the sessions that passed all checks.

---

<details>
<summary><strong>Show Source Code</strong></summary>

```python
class ContainsMarkersSessionFilter(ISessionFilter):
    def __init__(self, marker_stream: str, marker_list: str | list[str]):
        super().__init__()
        self.marker_stream_name = marker_stream
        self.marker_list = marker_list if isinstance(marker_list, list) else [marker_list]

    def evaluate(self, experiment_analytics: ExperimentAnalytics) -> ExperimentAnalytics:
        filtered_experiment_analytics = copy.deepcopy(experiment_analytics)
        filtered_experiment_analytics.session_list.clear()

        for session_analytics in experiment_analytics.session_list:
            if self.marker_stream_name not in session_analytics.stream_data_dictionary:
                continue

            marker_stream = session_analytics.stream_data_dictionary[self.marker_stream_name]
            if marker_stream.empty:
                continue

            failed = False
            for marker in self.marker_list:
                if marker in marker_stream["Value"].str[0].values:
                    continue
                failed = True
                break

            if failed:
                continue

            filtered_experiment_analytics.session_list.append(session_analytics)

        return filtered_experiment_analytics
