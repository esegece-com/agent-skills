# TIdSysLogMessage

kind: class
unit: IdSysLogMessage

## Properties

| Delphi | Type |
| --- | --- |
| `RawMessage: string` | `string` |
| `Peer: string` | `string` |
| `TimeStamp: TDateTime` | `TDateTime` |
| `Pri: TIdSyslogPRI` | `TIdSyslogPRI` |
| `Facility: TidSyslogFacility` | [TidSyslogFacility](./TIdSyslogFacility.md) |
| `Severity: TIdSyslogSeverity` | [TIdSyslogSeverity](./TIdSyslogSeverity.md) |
| `Hostname: string` | `string` |
| `Msg: TIdSysLogMsgPart` | [TIdSysLogMsgPart](./TIdSysLogMsgPart.md) |
| `Version: string (read-only)` | `string` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function EncodeMessage: String;
procedure ReadFromBytes(const ASrc: TIdBytes; const APeer : String);
procedure SendToHost(const Dest: String);
procedure RemoveFreeNotification(AComponent: TComponent);
```

