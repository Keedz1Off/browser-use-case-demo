# Browser Use — Case Study Demo

A public case study of a browser tool's navigation boundary.

## What went wrong

A navigation block should prevent the associated network request. In a direct tool test, the tool reported a block while a receiver I controlled recorded a request from the test.

```mermaid
flowchart LR
    Test["Controlled tool call"] --> Response["Tool reports a block"]
    Test --> Network["Receiver records a request"]
    Response --> Result["The observations disagree"]
    Network --> Result
```

## What I verified

I compared the tool response with the receiver's request log. The result covers the navigation path observed in that test environment.

[MatrixBound Case Study Demos](https://github.com/Keedz1Off/MatrixBound-demo)
