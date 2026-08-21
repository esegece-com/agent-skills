# TsgcWebTransportSessions

kind: class
unit: sgcWebTransport

## Properties

| Delphi | Type |
| --- | --- |
| `Count: Integer (read-only)` | `Integer` |

## Methods

```pascal
procedure Add(const aSession: TsgcWebTransportSession);
procedure Remove(const aSession: TsgcWebTransportSession);
function FindBySessionId(aSessionId: Int64): TsgcWebTransportSession;
function FindByQuarterStreamId(aQuarter: Int64): TsgcWebTransportSession;
function FindStreamById(aStreamId: Int64): TsgcWebTransportStream;
function GetPendingStreamData(aStreamId: Int64): TBytes;
procedure SetPendingStreamData(aStreamId: Int64; const aData: TBytes);
procedure ClearPendingStream(aStreamId: Int64);
procedure Clear;
```

