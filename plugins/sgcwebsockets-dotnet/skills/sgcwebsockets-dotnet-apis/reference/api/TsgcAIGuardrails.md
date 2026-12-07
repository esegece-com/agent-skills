# TsgcAIGuardrails

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

TsgcAIGuardrails redacts personal data, controls which tools an agent may use and validates structured answers.

TsgcAIGuardrails puts rules between your application and the AI provider. Assign it to the Guardrails property of TsgcAIChat, and the agent that uses that chat follows the same rules.

- **PII redaction**: e-mails, phone numbers, card numbers, IBANs, IP addresses and your own patterns are replaced by placeholders before the request leaves the application, and the originals are put back in the answer.
- **Tool rules**: lists of allowed and denied tools with wildcards, and which tools need the approval of the user before an agent runs them.
- **Answer schema validation**: structured answers are checked against a JSON Schema, and an answer that does not match is rejected.

Every feature is off until you enable it, and a TsgcAIChat without guardrails works exactly as before.

### Quick Start

```csharp
var guard = new TsgcAIGuardrails();
guard.PII.Enabled = true;
guard.PII.CustomPatterns.Add("EmployeeId=EMP-####");
guard.AllowedTools.Add("read_*");
guard.AllowedTools.Add("search_*");
guard.DeniedTools.Add("*delete*");
guard.ToolApproval = TsgcAIGuardrailsApproval.aigaNotReadOnly;
guard.Schema.Enabled = true;
guard.Schema.JSONSchema = schema;

chat.Guardrails = guard;
```

### PII Redaction

What is detected, the placeholders, how the answers are restored and the syntax of the custom patterns are described in PII Redaction.

### Tool Rules and Approval

How AllowedTools, DeniedTools and ToolApproval decide which tools an agent may offer and run, and when it asks the user, is described in Tool Rules and Approval.

### Answer Schema Validation

The supported JSON Schema keywords, the error texts and what happens to a rejected answer are described in Answer Schema Validation.

### Threads

The component is thread safe and one instance can serve several chats. The redaction placeholders are shared by every chat that uses the instance, so use one TsgcAIGuardrails per user when users must not see the data of each other (see PII Redaction).

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `List<string> AllowedTools { get; set; }` | `List<string>` | Tools an agent may use. Empty allows every tool that is not denied. |
| `List<string> DeniedTools { get; set; }` | `List<string>` | Tools an agent may never use. |
| `TsgcAIGuardrailsPII PII { get; set; }` | [TsgcAIGuardrailsPII](../types/TsgcAIGuardrailsPII.md) | Redaction of personal data in the requests and restore in the answers. |
| `TsgcAIGuardrailsSchema Schema { get; set; }` | [TsgcAIGuardrailsSchema](../types/TsgcAIGuardrailsSchema.md) | Validation of the structured answers. |
| `TsgcAIGuardrailsApproval ToolApproval { get; set; }` | [TsgcAIGuardrailsApproval](../types/TsgcAIGuardrailsApproval.md) | Which tools need the approval of the user before an agent runs them. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnSchemaViolation` | [TsgcAIGuardrailsSchemaViolationEvent](../types/TsgcAIGuardrailsSchemaViolationEvent.md) | Raised when a structured answer is rejected. |
| `OnToolBlocked` | [TsgcAIGuardrailsToolBlockedEvent](../types/TsgcAIGuardrailsToolBlockedEvent.md) | Raised when the agent finds a tool that the tool lists block. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void ClearRedactions()` | `void` | Forgets every placeholder issued by the component. |
| `bool DoIsToolAllowed(string aToolName)` | `bool` | |
| `string DoRedact(string aText)` | `string` | |
| `string DoRestore(string aText)` | `string` | |
| `bool DoToolNeedsApproval(string aToolName, bool aReadOnly)` | `bool` | |
| `bool DoValidateAnswer(string aAnswer, ref string aError)` | `bool` | |
| `bool IsToolAllowed(string aToolName)` | `bool` | Tells whether AllowedTools and DeniedTools allow a tool. |
| `string Redact(string aText)` | `string` | Replaces the personal data of a text by placeholders. |
| `string Restore(string aText)` | `string` | Replaces the placeholders of a text by the original values. |
| `bool ValidateJSON(string aJSON, string aSchema, out string aError)` | `bool` | Checks a JSON document against a JSON Schema. |

## Method details

### ClearRedactions

Forgets every placeholder issued by the component.

```csharp
void ClearRedactions();
```

**Remarks**

After the call the counters start again at 1 and the stored originals are released. Placeholders issued before can no longer be restored, so call it when a conversation ends, not while an answer is still expected.

### IsToolAllowed

Tells whether AllowedTools and DeniedTools allow a tool.

```csharp
bool IsToolAllowed(string aToolName);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aToolName` | `string` | Name of the tool. |

**Returns:** True when the tool may be used. (`bool`)

**Remarks**

False when the name matches DeniedTools, or when AllowedTools has entries and none matches. Unlike the check made by the agent, it never raises **OnToolBlocked**. Use it in your own tool loop with ChatWithTools.

### Redact

Replaces the personal data of a text by placeholders.

```csharp
string Redact(string aText);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `string` | Text to redact. |

**Returns:** The text with placeholders. (`string`)

**Remarks**

Uses PII.Kinds and PII.CustomPatterns. It works even when PII.Enabled is False, which only controls the automatic redaction of the chat requests. The same original always gets the same placeholder until ClearRedactions, and placeholders already issued are not redacted again.

### Restore

Replaces the placeholders of a text by the original values.

```csharp
string Restore(string aText);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `string` | Text with placeholders. |

**Returns:** The text with the original values. (`string`)

**Remarks**

Replaces only the placeholders this instance issued, in one pass and ignoring case. Other text, unknown placeholders included, is left as it is. It works whatever the value of PII.RestoreInAnswers, which only controls the automatic restore of the chat answers.

### ValidateJSON

Checks a JSON document against a JSON Schema.

```csharp
bool ValidateJSON(string aJSON, string aSchema, out string aError);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aJSON` | `string` | The JSON document. |
| `aSchema` | `string` | The JSON Schema, or empty. |
| `aError` | `out string` | The first error, starting with its JSON path, for example `$.items[2].price: expected number`. Empty when the document is valid. |

**Returns:** True when the document is valid. (`bool`)

**Remarks**

The document must be one JSON value of any type with nothing after it. With aSchema empty only that is checked. The supported keywords are type, properties, required, additionalProperties false, items, enum, const, minimum, maximum, minLength, maxLength, minItems and maxItems; the others are ignored. It works whatever the value of Schema.Enabled and does not raise OnSchemaViolation. See Answer Schema Validation.

