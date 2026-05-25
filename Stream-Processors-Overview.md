Stream Processors are lightweight processing pipelines designed to take one or more input streams, apply a defined operation, and produce one or more output streams. They provide a flexible mechanism for transforming, combining, or analysing data within the analytics framework.

Stream Processors can be used for tasks such as:

- Filtering or cleaning raw data  
- Combining multiple streams or channels into a unified output  
- Performing analytical operations across streams, including moving‑window calculations or other temporal analyses  

They serve as modular building blocks that allow complex processing behaviour to be composed from simple, reusable components.

---

```mermaid
flowchart LR

    subgraph Inputs
        direction TB
        I1[[Input Streams]]
    end

    P[Stream Processor]

    subgraph Outputs
        direction TB
        O1[[Output Streams]]
    end

    I1 --> P
    P --> O1