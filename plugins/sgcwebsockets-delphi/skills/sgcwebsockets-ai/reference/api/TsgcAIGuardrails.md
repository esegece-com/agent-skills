# TsgcAIGuardrails

unit: sgcAI
Edition: Enterprise

Add `sgcAI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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
function DoValidateAnswer(const aAnswer: string; var aError: string) : Boolean;
function DoIsToolAllowed(const aToolName: string): Boolean;
function DoToolNeedsApproval(const aToolName: string; aReadOnly: Boolean) : Boolean;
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

