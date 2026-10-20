# TsgcDashboardSource_SSE

unit: sgcDashboardWS_Source_SSE

Add `sgcDashboardWS_Source_SSE` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Client: TsgcHTTP1Client` | `TsgcHTTP1Client` | `__property TsgcHTTP1Client * Client;` |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
| `Card: TComponent` | `TComponent` | `__property TComponent * Card;` |
| `TitlePath: string` | `string` | `__property UnicodeString TitlePath;` |
| `TrendValuePath: string` | `string` | `__property UnicodeString TrendValuePath;` |
| `ValueFormat: string` | `string` | `__property UnicodeString ValueFormat;` |
| `ValuePath: string` | `string` | `__property UnicodeString ValuePath;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnValue: TsgcDashboardSourceValueEvent` | [TsgcDashboardSourceValueEvent](../types/TsgcDashboardSourceValueEvent.md) | `__property TsgcDashboardSourceValueEvent OnValue;` |

## Methods

Delphi

```pascal
function ProcessChunk(const aText: string): Integer;
procedure ResetStream;
```

C++Builder

```cpp
int __fastcall ProcessChunk(const UnicodeString aText);
void __fastcall ResetStream();
```

