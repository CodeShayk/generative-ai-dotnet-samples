# Chapter 4.6.3 -- Text Processing Workflow Walkthrough

Companion code for **Generative AI in .NET**, Chapter 4 section 4.6.3 ("Building Your First Workflow").

A minimal `Microsoft.Agents.AI.Workflows` pipeline: input -> uppercase -> reverse -> output. Demonstrates `FunctionExecutor<TInput, TOutput>` (an executor built from a lambda), `WorkflowBuilder` (which takes the start executor in its constructor), `AddEdge` and `WithOutputFrom`. It runs the workflow once with `InProcessExecution.RunAsync`, then streams its events with `InProcessExecution.RunStreamingAsync` and `WatchStreamAsync`.

## Run it

```bash
dotnet run --project samples/ch04-agent-framework/04.6.3-text-processing-walkthrough
```

Expected output:

```
Result: !TNEGA ,OLLEH

Streaming events:
  executor done: uppercase
  executor done: reverse
  output: OMED GNIMAERTS
```

## Manuscript reference

- `Manuscript/Chapter-04.md`, section 4.6.3
- The walkthrough uses `Microsoft.Agents.AI.Workflows`. No model provider, no API key required.

## Prerequisites

- .NET 10 SDK
