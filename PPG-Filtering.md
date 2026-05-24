```python    
    def butterworth_filter(session: SessionAnalytics, input_stream: str, output_stream: str):
        """
        :param session: The session object to read and write to.
        :param input_stream: The name of the input stream.
        :param output_stream: The name of the output stream.
        :return:
        """

        input_stream_data: pd.DataFrame = session.stream_data_dictionary[input_stream]

        # region [ Copy Inputs ]
        timestamps = input_stream_data["Timestamp"].copy()
        values = input_stream_data["Value"].copy()
        # endregion

        first_timestamp: float = timestamps.iloc[0]
        ten_seconds_in = first_timestamp + 10

        # region [ Set Initial 10 Seconds to 0 ]
        ten_second_index: int = timestamps[timestamps > ten_seconds_in].index[0]
        values.iloc[0: ten_second_index - 1] = 0
        # endregion

        # region [ Centre Values Around 0]
        first_value: float = values.iloc[ten_second_index]
        values.iloc[ten_second_index - 1:] = values.iloc[ten_second_index - 1:] - first_value
        # endregion

        # region [ Frequency Band Filter ]
        butterworth_filter_data = signal.butter(5, [1, 12], btype='band', fs=25, output='ba')
        values = signal.filtfilt(butterworth_filter_data[0], butterworth_filter_data[1], values)
        # endregion

        output_stream_data: pd.DataFrame = pd.DataFrame({
            "Value": values,
            "Timestamp": timestamps
        })

        session.stream_data_dictionary[output_stream] = output_stream_data
```