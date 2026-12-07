# TIdSASL

kind: class
unit: IdSASL

## Properties

| Delphi | Type |
| --- | --- |
| `SecurityLevel: UInt32 (read-only)` | `UInt32` |
| `Version: string (read-only)` | `string` |

## Methods

```pascal
function TryStartAuthenticate(const AHost, AProtocolName : string; var VInitialResponse: string): Boolean;
function StartAuthenticate(const AChallenge, AHost, AProtocolName : string): string;
function ContinueAuthenticate(const ALastResponse, AHost, AProtocolName : string): string;
function TryStartAuthenticate(const AHost: string; const APort: TIdPort; const AProtocolName : string; var VInitialResponse: string): Boolean;
function StartAuthenticate(const AChallenge, AHost: string; const APort: TIdPort; const AProtocolName : string): string;
function ContinueAuthenticate(const ALastResponse, AHost: string; const APort: TIdPort; const AProtocolName : string): string;
procedure FinishAuthenticate;
function IsReadyToStart: Boolean;
function IsAuthProtocolAvailable(AFeatStrings : TStrings) : Boolean;
class function ServiceName: TIdSASLServiceName;
procedure RemoveFreeNotification(AComponent: TComponent);
```

