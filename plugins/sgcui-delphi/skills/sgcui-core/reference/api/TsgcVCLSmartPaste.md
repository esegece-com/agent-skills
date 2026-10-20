# TsgcVCLSmartPaste

unit: sgcUICore_SmartPaste_VCL

Add `sgcUICore_SmartPaste_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Busy: Boolean (read-only)` | `Boolean` | `__property bool Busy /* read-only */;` |
| `LastValues: TStrings (read-only)` | `TStrings` | `__property TStrings * LastValues /* read-only */;` |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |
| `Provider: TsgcUIAIProvider` | [TsgcUIAIProvider](../types/TsgcUIAIProvider.md) | `__property TsgcUIAIProvider * Provider;` |
| `Container: TWinControl` | `TWinControl` | `__property TWinControl * Container;` |
| `Fields: TsgcUISmartPasteFields` | [TsgcUISmartPasteFields](../types/TsgcUISmartPasteFields.md) | `__property TsgcUISmartPasteFields * Fields;` |
| `AutoDiscover: Boolean` | `Boolean` | `__property bool AutoDiscover;` |
| `Language: string` | `string` | `__property UnicodeString Language;` |
| `UseRuleBasedFallback: Boolean` | `Boolean` | `__property bool UseRuleBasedFallback;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnBeforeAsk: TsgcUIAIBeforeAskEvent` | [TsgcUIAIBeforeAskEvent](../types/TsgcUIAIBeforeAskEvent.md) | `__property TsgcUIAIBeforeAskEvent OnBeforeAsk;` |
| `OnGetValue: TsgcUISmartPasteGetValueEvent` | [TsgcUISmartPasteGetValueEvent](../types/TsgcUISmartPasteGetValueEvent.md) | `__property TsgcUISmartPasteGetValueEvent OnGetValue;` |
| `OnSetValue: TsgcUISmartPasteSetValueEvent` | [TsgcUISmartPasteSetValueEvent](../types/TsgcUISmartPasteSetValueEvent.md) | `__property TsgcUISmartPasteSetValueEvent OnSetValue;` |
| `OnFilled: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnFilled;` |
| `OnError: TsgcUIAIErrorEvent` | [TsgcUIAIErrorEvent](../types/TsgcUIAIErrorEvent.md) | `__property TsgcUIAIErrorEvent OnError;` |

## Methods

Delphi

```pascal
function Paste(const aText: string): Boolean;
function PasteAsync(const aText: string): Boolean;
function PasteFromClipboard: Boolean;
procedure Cancel;
procedure Undo;
function CanUndo: Boolean;
procedure DiscoverFields(aFields: TsgcUISmartPasteFields);
```

C++Builder

```cpp
bool __fastcall Paste(const UnicodeString aText);
bool __fastcall PasteAsync(const UnicodeString aText);
bool __fastcall PasteFromClipboard();
void __fastcall Cancel();
void __fastcall Undo();
bool __fastcall CanUndo();
void __fastcall DiscoverFields(TsgcUISmartPasteFields * aFields);
```

