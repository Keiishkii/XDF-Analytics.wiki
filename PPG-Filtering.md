The **Butterworth Filter** stream processor cleans and recenters raw PPG data. It reads an **input stream**, applies a series of preprocessing and filtering steps, and writes the result to a new **output stream**.

### Processors Overview
 - Copying the input streams for non-destructive modification
 - Calculating row index for the data closest to 10 seconds. 
 - Re-centering the data by sampling the value at this 10 second mark by subtracting its value from the rest of the DataFrame - localising this to the new zero.
 - Clearing all input data between start and 10 seconds, replacing the samples with the 0 second value.
 - Creating a 'scipi' signal class object using the classes butter function.
   - With an order 5 band filter of 1 to 12hz and sampling rate of 25hz
 - Applying this filter to the dataset using the class 'filtfilt' function.   
 - Finally constructing the output DataFrame and adding it to the inputted 'SessionAnalytics' object. 

---

## Parameters
| Name | Type | Description |
|------|------|-------------|
| `session` | 'SessionAnalytics' | The session data in which the streams will be read from and written too. |
| `input_stream` | 'string' | The name of the stream that the filter will process. |
| `output_stream` | 'string' | The name assigned to the returned output stream. |

## Returns
| Name | Type | Description |
|------|------|-------------|
| | | |

---

```mermaid
flowchart LR

    subgraph Inputs
        direction TB
        I1[[Raw PPG Data]]
    end

    P[Stream Processor]

    subgraph Outputs
        direction TB
        O1[[Filtered and Centered PPG Data]]
    end

    I1 --> P
    P --> O1
```
---

<details>
<summary><strong>Show Source Code</strong></summary>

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