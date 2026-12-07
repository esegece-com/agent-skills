# TsgcAIChatUsageMeter_Base

kind: class
unit: sgcAI_Chat

## Properties

| Delphi | Type |
| --- | --- |
| `Version: String (read-only)` | `String` |

## Methods

```pascal
function DoBeforeRequest(aSender: TObject; const aProvider, aModel, aUserId, aSessionId: string; var aError: string): Boolean;
procedure DoUsage(aSender: TObject; const aUsage: TsgcAIChatUsage);
```

