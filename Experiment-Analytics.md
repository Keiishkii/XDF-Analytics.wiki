The **`ExperimentAnalytics`** class serves as a container for all valid sessions associated with a given experiment. It is populated during the initial preparation phase by loading each `.xdf` file from disk using the file paths specified in the experiment’s JSON configuration. For every `.xdf` file, a corresponding **`SessionAnalytics`** object is created and stored in a dictionary, keyed by the anonymised participant/session identifier.

Once all session files have been loaded, the data undergoes a two‑stage validation and cleanup process.

---

## 1. Session Validation (Filters)

Filters are applied to ensure that each session meets the required criteria. These filters interrogate the session data and enforce specific conditions. For example:

- A valid `.xdf` file must contain both the **"Marker"** and **"PPG_GRN"** streams.
- The **"Marker"** stream must include specific markers, such as **"Block A Start"**.

Any session that fails to meet these requirements is removed from the dataset, ensuring that only complete recordings proceed to analysis.

---

## 2. Stream Cleanup

After validation, a second cleanup stage is performed to reduce memory usage. All non‑essential streams are removed from each session, leaving only the streams explicitly defined as required. This is defined by the experimenter in the experiment’s JSON configuration. This ensures that subsequent analysis operates only on relevant data.

Some streams may also have been saved using an incorrect data type during recording, such as a single float being stored as a one‑dimensional float array. These streams can be corrected during the preparation phase to ensure consistent and efficient processing later in the analysis pipeline.

---

<details>
<summary><strong>Show **ExperimentAnalytics** Source Code</strong></summary>

```python
@dataclass
class ExperimentAnalytics:
    """
    The global analysis class for an entire experiment.
    Used to load in several session of XDF files and process them concurrently.
    """

    #region [ Properties ]
    def __init__(self):
        #self.analytics_dataframe: pd.DataFrame | None = None
        self.session_list: list[SessionAnalytics] = []
        self.file_count: int = 0
    #endregion



    #region [ Initialisation ]
    @classmethod
    def create_from_paths(cls, participant_data: list[ParticipantProperties]) -> ExperimentAnalytics:
        """
        :param paths: A data frame representing the participant data, with columns "Participant_ID" and "File_Path" containing the participant ID and path to the xdf file, respectively..
        :return: A Multi-file MINE object containing the organised information for each of the xdf files.
        """

        experiment_analytics = cls()

        for participant in participant_data:
            participant_id = participant.id
            path = participant.file_path

            Log.message(f"Processing: {participant_id}")

            session_analytics = SessionAnalytics.create_from_path(path, f"{participant_id}")
            experiment_analytics.session_list.append(session_analytics)

        experiment_analytics.file_count = len(experiment_analytics.session_list)
        return experiment_analytics
    #endregion

    #region [ Filter ]
    def get_filtered_subset(self, dataframe_filter: ISessionFilter | list[ISessionFilter]) -> ExperimentAnalytics:
        """
        :param dataframe_filter: The filter or filters to be applied to the dataframes.
        :return: Returns a new Analytics object containing the now filtered dataframes.
        """

        filtered_session_analytics = self

        dataframe_filter_list = dataframe_filter if isinstance(dataframe_filter, list) else [dataframe_filter]
        for current_filter in dataframe_filter_list:
            filtered_session_analytics = current_filter.evaluate(filtered_session_analytics)

        filtered_session_analytics.file_count = len(filtered_session_analytics.session_list)
        return filtered_session_analytics
    #endregion

    def remove_all_provided_streams(self, stream_list: list[str]):
        # Remove unnecessary streams from the stream lists.
        for session_analytics in self.session_list:
            for key in list(session_analytics.stream_data_dictionary.keys()):
                if key in stream_list:
                    del session_analytics.stream_data_dictionary[key]
    def remove_all_but_provided_streams(self, stream_list: list[str]):
        # Remove unnecessary streams from the stream lists.
        for session_analytics in self.session_list:
            for key in list(session_analytics.stream_data_dictionary.keys()):
                if key not in stream_list:
                    del session_analytics.stream_data_dictionary[key]

    def convert_streams_to_expected_datatype(self, stream_properties: StreamProperties):
        for session_analytics in self.session_list:
            for stream_property in list(stream_properties):
                stream_name: str = stream_property.name
                if stream_property.type == "float":
                    session_analytics.stream_data_dictionary[stream_name]["Value"] = np.concatenate(session_analytics.stream_data_dictionary[stream_name]["Value"].to_numpy())
```
