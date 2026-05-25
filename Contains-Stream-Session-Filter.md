The **`ContainsStreamSessionFilter`** class is a session filter, inherited from the ISessionFilter class, used to include only those sessions that contain a required set of data streams. It operates on an `ExperimentAnalytics` object and evaluates each session based on whether that sessions contains streams with the specified stream names.

This filter is useful when:

- You want to ensure that only sessions with complete or expected data streams are analysed.
- Some sessions may be missing streams due to recording issues or experimental variations.

The filter works by:

- Checking each session’s `stream_data_dictionary` for the presence of all required stream names.
- Excluding sessions that are missing any of the specified streams.
- Returning a new `ExperimentAnalytics` object containing only the sessions that passed the check.

---

<details>
<summary><strong>Show Source Code</strong></summary>

```python
class ContainsStreamSessionFilter(ISessionFilter):
    def __init__(self, stream_list: str | list[str]):
        super().__init__()
        self.stream_list = stream_list if isinstance(stream_list, list) else [stream_list]

    def evaluate(self, experiment_analytics: ExperimentAnalytics) -> ExperimentAnalytics:
        filtered_experiment_analytics = copy.deepcopy(experiment_analytics)
        filtered_experiment_analytics.session_list.clear()

        for session_analytics in experiment_analytics.session_list:
            stream_names = session_analytics.stream_data_dictionary.keys()

            failed = False
            for stream in self.stream_list:
                if stream in stream_names:
                    continue
                failed = True
                break

            if failed:
                continue

            filtered_experiment_analytics.session_list.append(session_analytics)

        return filtered_experiment_analytics
