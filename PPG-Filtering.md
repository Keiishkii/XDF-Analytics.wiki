Stream processor for generating a new filtered PPG stream from an input stream of raw PPG data. 

## Parameters
| Name | Type | Description |
|------|------|-------------|
| `session` | 'SessionAnalytics' | The session data in which the streams will be read from and written too. |
| `input_stream` | 'string' | The name of the stream that the filter will process. |
| `output_stream` | 'string' | The name assigned to the returned output stream. |

## Returns
| Name | Type | Description |
|------|------|-------------|
| `input_stream` | The stream that the filter will process. |
| `output_stream_name` | The name assigned to the returned output stream. |

```python    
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