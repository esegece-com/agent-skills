# TsgcAIGuardrails

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `List<string> AllowedTools { get; set; }` | `List<string>` |
| `List<string> DeniedTools { get; set; }` | `List<string>` |
| `TsgcAIGuardrailsPII PII { get; set; }` | [TsgcAIGuardrailsPII](../types/TsgcAIGuardrailsPII.md) |
| `TsgcAIGuardrailsSchema Schema { get; set; }` | [TsgcAIGuardrailsSchema](../types/TsgcAIGuardrailsSchema.md) |
| `TsgcAIGuardrailsApproval ToolApproval { get; set; }` | [TsgcAIGuardrailsApproval](../types/TsgcAIGuardrailsApproval.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnSchemaViolation` | [TsgcAIGuardrailsSchemaViolationEvent](../types/TsgcAIGuardrailsSchemaViolationEvent.md) |
| `OnToolBlocked` | [TsgcAIGuardrailsToolBlockedEvent](../types/TsgcAIGuardrailsToolBlockedEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void ClearRedactions()` | `void` |
| `bool DoIsToolAllowed(string aToolName)` | `bool` |
| `string DoRedact(string aText)` | `string` |
| `string DoRestore(string aText)` | `string` |
| `bool DoToolNeedsApproval(string aToolName, bool aReadOnly)` | `bool` |
| `bool DoValidateAnswer(string aAnswer, ref string aError)` | `bool` |
| `bool IsToolAllowed(string aToolName)` | `bool` |
| `string Redact(string aText)` | `string` |
| `string Restore(string aText)` | `string` |
| `bool ValidateJSON(string aJSON, string aSchema, out string aError)` | `bool` |

