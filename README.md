# Browser Use — Case Study Demo

A public case study of a browser tool's navigation boundary.

## What went wrong

A navigation block should prevent the associated network request. In a direct tool test, the tool reported a block while a receiver I controlled recorded a request from the test.

```mermaid
flowchart LR
    Rule(["Navigation boundary"]) --- Allow["Allowed navigation"]
    Rule --- Deny["Navigation reported blocked"]
    Allow --> Expected["Expected path · request can reach its destination"]
    Deny --> Logged["Recorded outcome · receiver logged a request"]
    class Rule boundary
    class Allow normal
    class Deny denied
    classDef boundary fill:#e0e7ff,stroke:#4f46e5,color:#111827,stroke-width:2px
    classDef normal fill:#dcfce7,stroke:#15803d,color:#14532d,stroke-width:2px
    classDef denied fill:#fce7f3,stroke:#be185d,color:#831843,stroke-width:2px
```

## What I verified

I compared the tool response with the receiver's request log. The result covers the navigation path observed in that test environment.

[MatrixBound Case Study Demos](https://github.com/Keedz1Off/MatrixBound-demo)
