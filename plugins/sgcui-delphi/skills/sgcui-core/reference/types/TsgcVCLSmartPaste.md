# TsgcVCLSmartPaste

kind: class
unit: sgcUICore_SmartPaste_VCL

## Properties

| Delphi | Type |
| --- | --- |
| `Busy: Boolean (read-only)` | `Boolean` |
| `LastValues: TStrings (read-only)` | `TStrings` |
| `LastError: string (read-only)` | `string` |
| `Provider: TsgcUIAIProvider` | [TsgcUIAIProvider](./TsgcUIAIProvider.md) |
| `Container: TWinControl` | `TWinControl` |
| `Fields: TsgcUISmartPasteFields` | [TsgcUISmartPasteFields](./TsgcUISmartPasteFields.md) |
| `AutoDiscover: Boolean` | `Boolean` |
| `Language: string` | `string` |
| `UseRuleBasedFallback: Boolean` | `Boolean` |

## Events

| Delphi | Type |
| --- | --- |
| `OnBeforeAsk: TsgcUIAIBeforeAskEvent` | [TsgcUIAIBeforeAskEvent](./TsgcUIAIBeforeAskEvent.md) |
| `OnGetValue: TsgcUISmartPasteGetValueEvent` | [TsgcUISmartPasteGetValueEvent](./TsgcUISmartPasteGetValueEvent.md) |
| `OnSetValue: TsgcUISmartPasteSetValueEvent` | [TsgcUISmartPasteSetValueEvent](./TsgcUISmartPasteSetValueEvent.md) |
| `OnFilled: TNotifyEvent` | `TNotifyEvent` |
| `OnError: TsgcUIAIErrorEvent` | [TsgcUIAIErrorEvent](./TsgcUIAIErrorEvent.md) |

## Methods

```pascal
function Paste(const aText: string): Boolean;
function PasteAsync(const aText: string): Boolean;
function PasteFromClipboard: Boolean;
procedure Cancel;
procedure Undo;
function CanUndo: Boolean;
procedure DiscoverFields(aFields: TsgcUISmartPasteFields);
```

