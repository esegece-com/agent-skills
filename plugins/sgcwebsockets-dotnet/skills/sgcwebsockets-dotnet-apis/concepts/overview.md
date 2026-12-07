# Getting started

sgcWebSockets .NET 2026.11.0 is a single assembly, `esegece.sgcWebSockets`.
Reference it from your project and add one `using` line:

```csharp
using esegece.sgcWebSockets;
```

Every type in this library lives in that one namespace, so there is no
per-component import to work out. This is the one place the .NET API is
simpler than the Delphi one, where each component names its own unit.

## Naming

Class names keep the Delphi `Tsgc` prefix, so `TsgcWebSocketClient` is the
same component in both products and what you learn in one transfers to the
other. Properties and events keep their Delphi names too.

## Coverage

This assembly exposes 137 of the 237 components the Delphi library
registers. `concepts/coverage.md` in the `sgcwebsockets-dotnet` skill lists
exactly which, and which are Delphi only. Check it before promising an API
to a .NET caller: the Delphi documentation covers components this assembly
does not carry.
