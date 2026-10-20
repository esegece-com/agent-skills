# TsgcWpfSmartPaste

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore.Wpf
host: Wpf
delphi: TsgcVCLSmartPaste, TsgcFMXSmartPaste (unit sgcUICore_SmartPaste_VCL)

Add `using esegece.sgcUICore;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool AutoDiscover { get; set; }` | `bool` |
| `bool Busy { get; }` | `bool` |
| `bool CanUndo { get; }` | `bool` |
| `FrameworkElement Container { get; set; }` | `FrameworkElement` |
| `List<TsgcUISmartPasteField> Fields { get; }` | `List<TsgcUISmartPasteField>` |
| `string Language { get; set; }` | `string` |
| `string LastError { get; }` | `string` |
| `IDictionary<string, string> LastValues { get; }` | `IDictionary<string, string>` |
| `TsgcUIAIProvider Provider { get; set; }` | [TsgcUIAIProvider](../types/TsgcUIAIProvider.md) |
| `bool UseRuleBasedFallback { get; set; }` | `bool` |

## Events

| Event | Handler |
| --- | --- |
| `OnBeforeAsk` | [TsgcUIAIBeforeAskEvent](../types/TsgcUIAIBeforeAskEvent.md) |
| `OnError` | [TsgcUIAIErrorEvent](../types/TsgcUIAIErrorEvent.md) |
| `OnFilled` | `EventHandler` |
| `OnGetValue` | [TsgcUISmartPasteGetValueEvent](../types/TsgcUISmartPasteGetValueEvent.md) |
| `OnSetValue` | [TsgcUISmartPasteSetValueEvent](../types/TsgcUISmartPasteSetValueEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Cancel()` | `void` |
| `void DiscoverFields(IList<TsgcUISmartPasteField> aFields)` | `void` |
| `bool Paste(string aText)` | `bool` |
| `Task<bool> PasteAsync(string aText, CancellationToken aToken)` | `Task<bool>` |
| `Task<bool> PasteFromClipboardAsync()` | `Task<bool>` |
| `void Undo()` | `void` |

