# Chapter 1.3 -- Hello, IChatClient

Companion code for **Generative AI in .NET**, Chapter 1 sections 1.3.2 -- 1.3.3.

A console hello-world that calls `IChatClient` with a small recipe-assistant system prompt, then streams a follow-up turn. Provider is selectable at run time -- Ollama (default, offline) or OpenAI direct.

> **GitHub Models was retired** by GitHub on 2026-07-30, and its endpoint no longer exists, so the `github` provider from the first print has been removed. See [`docs/errata.md`](../../../docs/errata.md#github-models-has-been-retired).

## Run it

```bash
# Default: Ollama with phi4-mini on localhost:11434
dotnet run --project samples/ch01-foundations/01.3-hello-chat

# OpenAI direct
export OPENAI_API_KEY=sk-...
dotnet run --project samples/ch01-foundations/01.3-hello-chat -- openai
```

## What it shows

- Constructing `IChatClient` from two different providers behind a single interface.
- Building a `List<ChatMessage>` with system + user turns.
- Calling both `GetResponseAsync` (full response) and `GetStreamingResponseAsync` (token stream).
- Using `AddMessages` to grow the history correctly between turns.

## Manuscript reference

- `Manuscript/Chapter-01.md`, sections 1.3.2 (project setup) and 1.3.3 (the IChatClient contract).

## Prerequisites

- .NET 10 SDK.
- Optional: Ollama running locally with `phi4-mini` pulled (`ollama pull phi4-mini`).
- Optional: `OPENAI_API_KEY` for the OpenAI provider.
