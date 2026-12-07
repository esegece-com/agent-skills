# TsgcAIChatGuardrails_Base

kind: class
unit: sgcAI_Chat

## Properties

| Delphi | Type |
| --- | --- |
| `Version: String (read-only)` | `String` |

## Methods

```pascal
function DoRedact(const aText: string): string;
function DoRestore(const aText: string): string;
function DoValidateAnswer(const aAnswer: string; var aError: string) : Boolean;
function DoIsToolAllowed(const aToolName: string): Boolean;
function DoToolNeedsApproval(const aToolName: string; aReadOnly: Boolean) : Boolean;
```

