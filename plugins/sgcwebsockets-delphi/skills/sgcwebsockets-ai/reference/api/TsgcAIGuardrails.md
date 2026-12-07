# TsgcAIGuardrails

unit: sgcAI
Edition: Enterprise

Add `sgcAI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

TsgcAIGuardrails redacts personal data, controls which tools an agent may use and validates structured answers.

TsgcAIGuardrails puts rules between your application and the AI provider. Assign it to the Guardrails property of TsgcAIChat, and the agent that uses that chat follows the same rules.

- **PII redaction**: e-mails, phone numbers, card numbers, IBANs, IP addresses and your own patterns are replaced by placeholders before the request leaves the application, and the originals are put back in the answer.
- **Tool rules**: lists of allowed and denied tools with wildcards, and which tools need the approval of the user before an agent runs them.
- **Answer schema validation**: structured answers are checked against a JSON Schema, and an answer that does not match is rejected.

Every feature is off until you enable it, and a TsgcAIChat without guardrails works exactly as before.

### Quick Start

```pascal
oGuard := TsgcAIGuardrails.Create(nil);
// personal data never leaves the application
oGuard.PII.Enabled := True;
oGuard.PII.CustomPatterns.Add('EmployeeId=EMP-####');
// tools: reading is allowed, deleting never
oGuard.AllowedTools.Add('read_*');
oGuard.AllowedTools.Add('search_*');
oGuard.DeniedTools.Add('*delete*');
oGuard.ToolApproval := aigaNotReadOnly;
// structured answers must match the schema
oGuard.Schema.Enabled := True;
oGuard.Schema.JSONSchema := '{"type":"object","properties":' +
  '{"price":{"type":"number","minimum":0}},"required":["price"]}';

oChat.Guardrails := oGuard;
```

```cpp
TsgcAIGuardrails *oGuard = new TsgcAIGuardrails(this);
oGuard->PII->Enabled = true;
oGuard->PII->CustomPatterns->Add("EmployeeId=EMP-####");
oGuard->AllowedTools->Add("read_*");
oGuard->AllowedTools->Add("search_*");
oGuard->DeniedTools->Add("*delete*");
oGuard->ToolApproval = aigaNotReadOnly;
oGuard->Schema->Enabled = true;
oGuard->Schema->JSONSchema = vSchema;

oChat->Guardrails = oGuard;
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

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `AllowedTools: TStringList` | `TStringList` | `__property TStringList * AllowedTools;` | Tools an agent may use. Empty allows every tool that is not denied. |
| `DeniedTools: TStringList` | `TStringList` | `__property TStringList * DeniedTools;` | Tools an agent may never use. |
| `ToolApproval: TsgcAIGuardrailsApproval` | [TsgcAIGuardrailsApproval](../types/TsgcAIGuardrailsApproval.md) | `__property TsgcAIGuardrailsApproval ToolApproval;` | Which tools need the approval of the user before an agent runs them. |
| `PII: TsgcAIGuardrailsPII` | [TsgcAIGuardrailsPII](../types/TsgcAIGuardrailsPII.md) | `__property TsgcAIGuardrailsPII * PII;` | Redaction of personal data in the requests and restore in the answers. |
| `Schema: TsgcAIGuardrailsSchema` | [TsgcAIGuardrailsSchema](../types/TsgcAIGuardrailsSchema.md) | `__property TsgcAIGuardrailsSchema * Schema;` | Validation of the structured answers. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnToolBlocked: TsgcAIGuardrailsToolBlockedEvent` | [TsgcAIGuardrailsToolBlockedEvent](../types/TsgcAIGuardrailsToolBlockedEvent.md) | `__property TsgcAIGuardrailsToolBlockedEvent OnToolBlocked;` | Raised when the agent finds a tool that the tool lists block. |
| `OnSchemaViolation: TsgcAIGuardrailsSchemaViolationEvent` | [TsgcAIGuardrailsSchemaViolationEvent](../types/TsgcAIGuardrailsSchemaViolationEvent.md) | `__property TsgcAIGuardrailsSchemaViolationEvent OnSchemaViolation;` | Raised when a structured answer is rejected. |

## Methods

Delphi

```pascal
function DoRedact(const aText: string): string;
function DoRestore(const aText: string): string;
function DoValidateAnswer(const aAnswer: string; var aError: string): Boolean;
function DoIsToolAllowed(const aToolName: string): Boolean;
function DoToolNeedsApproval(const aToolName: string; aReadOnly: Boolean): Boolean;
function Redact(const aText: string): string;
function Restore(const aText: string): string;
procedure ClearRedactions;
function ValidateJSON(const aJSON, aSchema: string; out aError: string): Boolean;
function IsToolAllowed(const aToolName: string): Boolean;
```

C++Builder

```cpp
UnicodeString __fastcall DoRedact(const UnicodeString aText);
UnicodeString __fastcall DoRestore(const UnicodeString aText);
bool __fastcall DoValidateAnswer(const UnicodeString aAnswer, UnicodeString &aError);
bool __fastcall DoIsToolAllowed(const UnicodeString aToolName);
bool __fastcall DoToolNeedsApproval(const UnicodeString aToolName, bool aReadOnly);
UnicodeString __fastcall Redact(const UnicodeString aText);
UnicodeString __fastcall Restore(const UnicodeString aText);
void __fastcall ClearRedactions();
bool __fastcall ValidateJSON(const UnicodeString aJSON, const UnicodeString aSchema, UnicodeString &aError);
bool __fastcall IsToolAllowed(const UnicodeString aToolName);
```

| Methods | Description |
| --- | --- |
| `Redact` | Replaces the personal data of a text by placeholders. |
| `Restore` | Replaces the placeholders of a text by the original values. |
| `ClearRedactions` | Forgets every placeholder issued by the component. |
| `ValidateJSON` | Checks a JSON document against a JSON Schema. |
| `IsToolAllowed` | Tells whether AllowedTools and DeniedTools allow a tool. |

## Method details

### Redact

Replaces the personal data of a text by placeholders.

```pascal
function Redact(const aText: string): string;
```

```cpp
UnicodeString __fastcall Redact(const UnicodeString aText);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `const string` | Text to redact. |

**Returns:** The text with placeholders. (`string`)

**Remarks**

Uses PII.Kinds and PII.CustomPatterns. It works even when PII.Enabled is False, which only controls the automatic redaction of the chat requests. The same original always gets the same placeholder until ClearRedactions, and placeholders already issued are not redacted again.

**Example**

```pascal
oGuard.PII.Enabled := True;
oGuard.PII.CustomPatterns.Add('EmployeeId=EMP-####');
vText := oGuard.Redact('Mail bob@example.com, call +34 600 111 222, ' +
  'employee EMP-1234');
// Mail [EMAIL_1], call [PHONE_1], employee [EMPLOYEEID_1]
vText := oGuard.Restore(vText);
// Mail bob@example.com, call +34 600 111 222, employee EMP-1234
```

### Restore

Replaces the placeholders of a text by the original values.

```pascal
function Restore(const aText: string): string;
```

```cpp
UnicodeString __fastcall Restore(const UnicodeString aText);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `const string` | Text with placeholders. |

**Returns:** The text with the original values. (`string`)

**Remarks**

Replaces only the placeholders this instance issued, in one pass and ignoring case. Other text, unknown placeholders included, is left as it is. It works whatever the value of PII.RestoreInAnswers, which only controls the automatic restore of the chat answers.

**Example**

```pascal
oGuard.PII.Enabled := True;
oGuard.PII.CustomPatterns.Add('EmployeeId=EMP-####');
vText := oGuard.Redact('Mail bob@example.com, call +34 600 111 222, ' +
  'employee EMP-1234');
// Mail [EMAIL_1], call [PHONE_1], employee [EMPLOYEEID_1]
vText := oGuard.Restore(vText);
// Mail bob@example.com, call +34 600 111 222, employee EMP-1234
```

### ClearRedactions

Forgets every placeholder issued by the component.

```pascal
procedure ClearRedactions;
```

```cpp
void __fastcall ClearRedactions();
```

**Remarks**

After the call the counters start again at 1 and the stored originals are released. Placeholders issued before can no longer be restored, so call it when a conversation ends, not while an answer is still expected.

**Example**

```pascal
// a new conversation: forget the placeholders of the previous one
oChat.ClearHistory;
oGuard.ClearRedactions;
```

### ValidateJSON

Checks a JSON document against a JSON Schema.

```pascal
function ValidateJSON(const aJSON, aSchema: string; out aError: string): Boolean;
```

```cpp
bool __fastcall ValidateJSON(const UnicodeString aJSON, const UnicodeString aSchema, UnicodeString &aError);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aJSON` | `const string` | The JSON document. |
| `aSchema` | `const string` | The JSON Schema, or empty. |
| `aError` | `out string` | The first error, starting with its JSON path, for example `$.items[2].price: expected number`. Empty when the document is valid. |

**Returns:** True when the document is valid. (`Boolean`)

**Remarks**

The document must be one JSON value of any type with nothing after it. With aSchema empty only that is checked. The supported keywords are type, properties, required, additionalProperties false, items, enum, const, minimum, maximum, minLength, maxLength, minItems and maxItems; the others are ignored. It works whatever the value of Schema.Enabled and does not raise OnSchemaViolation. See Answer Schema Validation.

**Example**

```pascal
if not oGuard.ValidateJSON('{"items":[{"price":1},{"price":2},{"price":"3"}]}',
  '{"type":"object","properties":{"items":{"type":"array","items":' +
  '{"type":"object","properties":{"price":{"type":"number"}}}}}}', vError) then
  ShowMessage(vError); // $.items[2].price: expected number
```

### IsToolAllowed

Tells whether AllowedTools and DeniedTools allow a tool.

```pascal
function IsToolAllowed(const aToolName: string): Boolean;
```

```cpp
bool __fastcall IsToolAllowed(const UnicodeString aToolName);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aToolName` | `const string` | Name of the tool. |

**Returns:** True when the tool may be used. (`Boolean`)

**Remarks**

False when the name matches DeniedTools, or when AllowedTools has entries and none matches. Unlike the check made by the agent, it never raises **OnToolBlocked**. Use it in your own tool loop with ChatWithTools.

**Example**

```pascal
oGuard.AllowedTools.Add('read_*');
oGuard.DeniedTools.Add('*delete*');
vRead := oGuard.IsToolAllowed('read_file');          // True
vMixed := oGuard.IsToolAllowed('read_and_delete');   // False, DeniedTools wins
vWrite := oGuard.IsToolAllowed('write_file');        // False, not in AllowedTools
```

