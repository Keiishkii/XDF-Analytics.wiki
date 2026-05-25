The **`TimestampStreamFilter`** class is an implementation of the `IStreamFilter` interface, designed to filter session data based on timestamp boundaries. It allows you to extract a specific temporal window from every stream within a `SessionAnalytics` object.

This filter:

- Accepts a **start timestamp** and **end timestamp**.
- Produces a **new, filtered copy** of the analytics session.
- Removes all samples outside the specified time range.
- Updates stream metadata (such as sample counts) to reflect the filtered results.

It is particularly useful for isolating experimental blocks, trimming recordings, or analysing specific time‑bounded events within a session.

---

<details>
<summary><strong>Show Source Code</strong></summary>

```python
class TimestampStreamFilter(IStreamFilter):
    def __init__(self, start_timestamp: float, end_timestamp: float):
        super().__init__()
        self.start_timestamp = start_timestamp
        self.end_timestamp = end_timestamp

    def evaluate(self, analytics: SessionAnalytics) -> SessionAnalytics:
        filtered_analytics = copy.deepcopy(analytics)

        stream_data_dictionary = filtered_analytics.stream_data_dictionary
        stream_information = filtered_analytics.stream_information

        for stream_name, stream_dataframe in filtered_analytics.stream_data_dictionary.items():
            if stream_dataframe.empty:
                continue

            stream_dataframe = stream_dataframe[self.start_timestamp <= stream_dataframe["Timestamp"]]
            stream_dataframe = stream_dataframe[stream_dataframe["Timestamp"] <= self.end_timestamp]

            stream_data_dictionary[stream_name] = stream_dataframe
            stream_information.loc[
                stream_information["Stream Name"] == stream_name,
                "Samples"
