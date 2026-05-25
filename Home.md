The **XDF Analytics Library** is a modular framework for loading and analysing multi‑stream experimental data stored in `.xdf` files.

## How The Library Works

The library takes:

- A **JSON configuration file** describing where your data is stored  
- One or more **raw `.xdf` files** containing multi‑stream recordings  

and processes them into an **ExperimentAnalytics** object.  
Each experiment contains multiple **SessionAnalytics**, and each session exposes a dictionary of named streams, represented as pandas DataFrames.

## Getting Started

### 1. Configuration
Create a JSON configuration file that defines the dataset the library will load.  
This file specifies three key elements:

- **Directories containing your `.xdf` files**  
  These paths tell the loader where to find the raw session recordings.

- **Required markers for the marker filter**  
  Only sessions containing all specified marker streams will be included.

- **Required streams for the stream filter**  
  Sessions must contain these data streams to pass validation and be processed.

Together, these fields allow the library to automatically locate your data, validate each session, and filter out incomplete or incompatible recordings before analysis begins.

### 2. Data Loading
The library then uses `pyxdf` to read each `.xdf` file into its the python environment. 

### 3. Experiment Analytics
All sessions are then reformatted into an `ExperimentAnalytics` object. This acts as the top‑level container and provides:

- Access to all sessions  
- Global metadata  
- Tools for filtering, processing, and exporting data  

### 4. Session Analytics
Each session is represented as a `SessionAnalytics` object containing:

- A **dictionary of streams**, keyed by stream name  
- Each stream stored as a **DataFrame** with timestamps and values  
- Optional metadata regarding the streams and session recording

### 5. Stream Processing
Once loaded, processing can applied to these objects, spanning:

- **Session filters** to include or exclude sessions, such as required markers  
- **Stream filters** to include or exclude entries in the streams, such as time bounds  
- **Stream processors** to filter, combine, or transform streams  
- **Analytics utilities** for previewing data and exporting results  








The XDF Analystics library is a tool designed for processing streams of data for analysis.

To use the library just install the repository, create a JSON file populated with the directories of your data files, 

---

```mermaid
flowchart LR
    subgraph XDF [" "]
        direction LR
        X1["raw_data_1.xdf"] 
        X2["raw_data_2.xdf"] 
        X3["raw_data_3.xdf"] 
        X4["raw_data_4.xdf"] 
        X5["raw_data_5.xdf"]
    end

    JSON["JSON Configuration File"]

    P["Reading Files: pyxdf"]
    
    subgraph EA1 ["ExperimentAnalytics"]
        direction LR
        SA1["Session Analytics 1"] 
        SA2["Session Analytics 2"] 
        SA3["Session Analytics 3"] 
        SA4["Session Analytics 4"] 
        SA5["Session Analytics 5"]
    end

    F["Marker Filter"]

    subgraph EA2 ["ExperimentAnalytics"]
        direction LR
        SA6["Session Analytics 1"] 
        SA7["Session Analytics 3"] 
        SA8["Session Analytics 4"] 
    end

    XDF --> P
    JSON--> P
    P --> EA1
    JSON --> F
    EA1 --> F
    F --> F
    F --> EA2
```