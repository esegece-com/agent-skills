# TsgcDiagramWSStatusSource

unit: sgcDiagramWS_Status

Add `sgcDiagramWS_Status` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
| `Binding: TsgcDiagramStatusBinding` | [TsgcDiagramStatusBinding](../types/TsgcDiagramStatusBinding.md) | `__property TsgcDiagramStatusBinding * Binding;` |
| `Client: TComponent` | `TComponent` | `__property TComponent * Client;` |
| `FieldPath: string` | `string` | `__property UnicodeString FieldPath;` |
| `KeyPath: string` | `string` | `__property UnicodeString KeyPath;` |
| `Mode: TsgcDiagramWSStatusMode` | [TsgcDiagramWSStatusMode](../types/TsgcDiagramWSStatusMode.md) | `__property TsgcDiagramWSStatusMode Mode;` |
| `Topic: string` | `string` | `__property UnicodeString Topic;` |
| `ValuePath: string` | `string` | `__property UnicodeString ValuePath;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnMessage: TsgcDiagramWSStatusMessageEvent` | [TsgcDiagramWSStatusMessageEvent](../types/TsgcDiagramWSStatusMessageEvent.md) | `__property TsgcDiagramWSStatusMessageEvent OnMessage;` |

## Methods

Delphi

```pascal
function ProcessMessage(const aText: string): Boolean;
function ProcessPublish(const aTopic, aText: string): Boolean;
function ProcessChunk(const aText: string): Integer;
procedure ResetStream;
```

C++Builder

```cpp
bool __fastcall ProcessMessage(const UnicodeString aText);
bool __fastcall ProcessPublish(const UnicodeString aTopic, const UnicodeString aText);
int __fastcall ProcessChunk(const UnicodeString aText);
void __fastcall ResetStream();
```

