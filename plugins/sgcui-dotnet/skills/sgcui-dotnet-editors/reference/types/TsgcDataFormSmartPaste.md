# TsgcDataFormSmartPaste

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors

## Properties

| Property | Type |
| --- | --- |
| `string Badge { get; set; }` | `string` |
| `TsgcDataFormBinder Binder { get; }` | [TsgcDataFormBinder](TsgcDataFormBinder.md) |
| `bool Busy { get; }` | `bool` |
| `bool CanUndo { get; }` | `bool` |
| `TsgcUISmartPasteEngine Engine { get; }` | [TsgcUISmartPasteEngine](TsgcUISmartPasteEngine.md) |
| `TsgcDataFormFields Fields { get; }` | [TsgcDataFormFields](TsgcDataFormFields.md) |
| `string Language { get; set; }` | `string` |
| `string LastError { get; }` | `string` |
| `IDictionary<string, string> LastValues { get; }` | `IDictionary<string, string>` |
| `TsgcUIAIProvider Provider { get; set; }` | [TsgcUIAIProvider](TsgcUIAIProvider.md) |
| `bool UseRuleBasedFallback { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `int Apply(IDictionary<string, string> aValues)` | `int` |
| `List<TsgcUISmartPasteField> BuildFields()` | `List<TsgcUISmartPasteField>` |
| `void Cancel()` | `void` |
| `void ClearAIFilled()` | `void` |
| `bool Paste(string aText)` | `bool` |
| `Task<bool> PasteAsync(string aText, CancellationToken aToken)` | `Task<bool>` |
| `bool Undo()` | `bool` |

