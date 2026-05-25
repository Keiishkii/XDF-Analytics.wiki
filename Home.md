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