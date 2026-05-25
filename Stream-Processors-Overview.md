Stream Processors are lightweight processing pipelines designed to take one or more input streams, apply a defined operation, and produce one or more output streams. They provide a flexible mechanism for transforming, combining, or analysing data within the analytics framework.

Stream Processors can be used for tasks such as:

- Filtering or cleaning raw data  
- Combining multiple streams or channels into a unified output  
- Performing analytical operations across streams, including moving‑window calculations or other temporal analyses  

They serve as modular building blocks that allow complex processing behaviour to be composed from simple, reusable components.


```mermaid
flowchart LR
    A[Input Stream 1] --> P[Stream Processor]
    B[Input Stream 2] --> P
    P --> C[Output Stream 1]
    P --> D[Output Stream 2]

    subgraph Processor
        P[Process:\n• Filtering\n• Combining\n• Analytics\n• Moving Windows]
    end