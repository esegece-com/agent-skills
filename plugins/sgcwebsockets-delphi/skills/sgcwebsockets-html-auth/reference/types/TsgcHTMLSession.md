# TsgcHTMLSession

kind: class
unit: sgcHTML_Session

## Properties

| Delphi | Type |
| --- | --- |
| `ID: string` | `string` |
| `UserID: string` | `string` |
| `DisplayName: string` | `string` |
| `Roles: TStringList` | `TStringList` |
| `Values: TStringList` | `TStringList` |
| `CSRFToken: string` | `string` |
| `CreatedAt: TDateTime` | `TDateTime` |
| `LastSeen: TDateTime` | `TDateTime` |
| `RemoteIP: string` | `string` |
| `UserAgentHash: string` | `string` |
| `RememberSelector: string` | `string` |

## Methods

```pascal
procedure Assign(aSource: TPersistent);
function Clone: TsgcHTMLSession;
function HasRole(const aRole: string): Boolean;
function IsExpired(aNowUTC: TDateTime; aIdleTimeout, aAbsoluteTimeout: Integer): Boolean;
```

