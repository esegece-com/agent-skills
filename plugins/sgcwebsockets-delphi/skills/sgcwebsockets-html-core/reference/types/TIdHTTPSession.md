# TIdHTTPSession

kind: class
unit: sgcIdCustomHTTPServer

## Properties

| Delphi | Type |
| --- | --- |
| `Content: TStrings` | `TStrings` |
| `LastTimeStamp: TDateTime (read-only)` | `TDateTime` |
| `RemoteHost: string (read-only)` | `string` |
| `SessionID: String (read-only)` | `String` |

## Methods

```pascal
constructor CreateInitialized(AOwner: TIdHTTPCustomSessionList; const SessionID, RemoteIP: string);
procedure Lock;
procedure Unlock;
```

