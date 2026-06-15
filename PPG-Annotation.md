The Butterworth Filter stream process is used to filter and recenter raw PPG data. This takes in an intput stream and outputs the resulting output stream. 

The Processors can be broken down too:
 - Copying the input streams for non-destructive modification
 - Calculating row index for the data closest to 10 seconds. 
 - Re-centering the data by sampling the value at this 10 second mark by subtracting its value from the rest of the DataFrame - localising this to the new zero.
 - Clearing all input data between start and 10 seconds, replacing the samples with the 0 second value.
 - Creating a 'scipi' signal class object using the classes butter function.
 - - With an order 5 band filter of 1 to 12hz and sampling rate of 25hz
 - Applying this filter to the dataset using the class 'filtfilt' function.   
 - Finally constructing the output DataFrame with the newly filtered data and returning it to the caller. 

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