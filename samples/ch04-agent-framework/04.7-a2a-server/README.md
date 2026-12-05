# Chapter 4.7 -- Exposing an Agent over A2A

Companion code for **Generative AI in .NET**, Chapter 4 section 4.7.3 ("Exposing Your Agents via A2A").

Hosts a `ChatClientAgent` behind `MapA2A("/a2a")` so any A2A-compatible client (Python, .NET, TypeScript) can call it over HTTP using the agent card protocol.

> **Preview packages**: this sample depends on `Microsoft.Agents.AI.A2A` and `A2A.AspNetCore`, which are published only as **previews** on NuGet. The pins are `1.28.0-preview.261106.1` and `1.0.0-preview4`. They are set in `Directory.Packages.props` and repeated as `VersionOverride` attributes in `A2AServer.csproj`, because central package management won't restore these previews from the central pins alone. Bump them together as new previews ship: each `Microsoft.Agents.AI.A2A` preview depends on a specific `A2A` preview.

## Run it

```bash
ollama pull phi4-mini
dotnet run --project samples/ch04-agent-framework/04.7-a2a-server
```

The agent card is served at `http://localhost:5182/a2a/.well-known/agent-card.json`. Discover it from a remote agent or curl it directly:

```bash
curl http://localhost:5182/a2a/.well-known/agent-card.json
```

To call it from a separate program, wrap an `A2AClient` as an agent:

```csharp
AIAgent remote = new A2AClient(new Uri("http://localhost:5182/a2a"), httpClient).AsAIAgent();
```

Chapter 4.7.2 covers the consumer side, but the client API printed there has changed; see the [errata](../../../docs/errata.md#section-47-a2a-agents).

## Manuscript reference

- `Manuscript/Chapter-04.md`, section 4.7.3.
- Figure 4.9 ("A2A Multi-Agent Architecture").

## Prerequisites

- .NET 10 SDK, Ollama with `phi4-mini`.
