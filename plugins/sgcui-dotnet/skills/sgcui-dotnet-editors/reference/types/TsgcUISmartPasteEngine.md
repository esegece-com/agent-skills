# TsgcUISmartPasteEngine

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore

## Properties

| Property | Type |
| --- | --- |
| `bool Busy { get; }` | `bool` |
| `string Language { get; set; }` | `string` |
| `string LastError { get; }` | `string` |
| `TsgcUIAIProvider Provider { get; set; }` | [TsgcUIAIProvider](TsgcUIAIProvider.md) |
| `bool UseRuleBasedFallback { get; set; }` | `bool` |

## Events

| Event | Handler |
| --- | --- |
| `OnBeforeAsk` | `TsgcUIAIBeforeAskEvent` |
| `OnError` | `TsgcUIAIErrorEvent` |

## Methods

| Method | Returns |
| --- | --- |
| `string BuildPrompt(string aText, IList<TsgcUISmartPasteField> aFields)` | `string` |
| `string BuildSchema(IList<TsgcUISmartPasteField> aFields)` | `string` |
| `void Cancel()` | `void` |
| `bool Extract(string aText, IList<TsgcUISmartPasteField> aFields, IDictionary<string, string> aValues)` | `bool` |
| `Task<IDictionary<string, string>> ExtractAsync(string aText, IList<TsgcUISmartPasteField> aFields, CancellationToken aToken)` | `Task<IDictionary<string, string>>` |
| `bool RuleBasedParse(string aText, IList<TsgcUISmartPasteField> aFields, IDictionary<string, string> aValues)` | `bool` |
| `bool ValidateAnswerJSON(string aJSON, IList<TsgcUISmartPasteField> aFields, IDictionary<string, string> aValues)` | `bool` |

