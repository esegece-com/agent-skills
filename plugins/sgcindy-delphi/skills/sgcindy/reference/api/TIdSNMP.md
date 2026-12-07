# TIdSNMP

unit: IdSNMP

Add `IdSNMP` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Port: TIdPort` | `TIdPort` | `__property TIdPort Port;` |
| `TrapPort: TIdPort` | `TIdPort` | `__property TIdPort TrapPort;` |
| `Community: string` | `string` | `__property UnicodeString Community;` |
| `BoundIP: string` | `string` | `__property UnicodeString BoundIP;` |
| `BoundPort: TIdPort` | `TIdPort` | `__property TIdPort BoundPort;` |
| `BoundPortMin: TIdPort` | `TIdPort` | `__property TIdPort BoundPortMin;` |
| `BoundPortMax: TIdPort` | `TIdPort` | `__property TIdPort BoundPortMax;` |
| `IPVersion: TIdIPVersion` | [TIdIPVersion](../types/TIdIPVersion.md) | `__property TIdIPVersion IPVersion;` |
| `Host: string` | `string` | `__property UnicodeString Host;` |
| `ReceiveTimeout: Integer` | `Integer` | `__property int ReceiveTimeout;` |
| `ReuseSocket: TIdReuseSocket` | [TIdReuseSocket](../types/TIdReuseSocket.md) | `__property TIdReuseSocket ReuseSocket;` |
| `TransparentProxy: TIdCustomTransparentProxy` | [TIdCustomTransparentProxy](../types/TIdCustomTransparentProxy.md) | `__property TIdCustomTransparentProxy * TransparentProxy;` |
| `Binding: TIdSocketHandle (read-only)` | [TIdSocketHandle](../types/TIdSocketHandle.md) | `__property TIdSocketHandle * Binding /* read-only */;` |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
| `BufferSize: Integer` | `Integer` | `__property int BufferSize;` |
| `BroadcastEnabled: Boolean` | `Boolean` | `__property bool BroadcastEnabled;` |
| `WorkTarget: TIdComponent` | [TIdComponent](../types/TIdComponent.md) | `__property TIdComponent * WorkTarget;` |
| `Version: string (read-only)` | `string` | `__property UnicodeString Version /* read-only */;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnConnected: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnConnected;` |
| `OnDisconnected: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDisconnected;` |
| `OnStatus: TIdStatusEvent` | [TIdStatusEvent](../types/TIdStatusEvent.md) | `__property TIdStatusEvent OnStatus;` |

## Methods

Delphi

```pascal
function SendQuery : Boolean;
function QuickSend(const Mib, DestCommunity, DestHost: string; var Value: string):Boolean;
function QuickSendTrap(const DestHost, Enterprise, DestCommunity: string; DestPort: TIdPort; Generic, Specific: integer; MIBValues: TIdMIBValueList): Boolean;
function QuickReceiveTrap(var SrcHost, Enterprise, SrcCommunity: string; var SrcPort: TIdPort; var Generic, Specific, Seconds: integer; MIBValues: TIdMIBValueList): Boolean;
function SendTrap: Boolean;
function ReceiveTrap: Boolean;
procedure OpenProxy;
procedure CloseProxy;
procedure Connect;
procedure Disconnect;
function Connected: Boolean;
function ReceiveBuffer(var ABuffer : TIdBytes; const AMSec: Integer = IdTimeoutDefault): Integer;
function ReceiveBuffer(var ABuffer : TIdBytes; var VPeerIP: string; var VPeerPort: TIdPort; AMSec: Integer = IdTimeoutDefault): integer;
function ReceiveBuffer(var ABuffer : TIdBytes; var VPeerIP: string; var VPeerPort: TIdPort; var VIPVersion: TIdIPVersion; const AMSec: Integer = IdTimeoutDefault): integer;
procedure Send(const AData: string; AByteEncoding: IIdTextEncoding = nil; ASrcEncoding: IIdTextEncoding = nil);
procedure SendBuffer(const AHost: string; const APort: TIdPort; const ABuffer : TIdBytes);
procedure SendBuffer(const ABuffer: TIdBytes);
procedure SendBuffer(const AHost: string; const APort: TIdPort; const AIPVersion: TIdIPVersion; const ABuffer: TIdBytes);
procedure Broadcast(const AData: string; const APort: TIdPort; const AIP: String = ''; AByteEncoding: IIdTextEncoding = nil; ASrcEncoding: IIdTextEncoding = nil);
procedure Broadcast(const AData: TIdBytes; const APort: TIdPort; const AIP: String = '');
function ReceiveString(const AMSec: Integer = IdTimeoutDefault; AByteEncoding: IIdTextEncoding = nil; ADestEncoding: IIdTextEncoding = nil): string;
function ReceiveString(var VPeerIP: string; var VPeerPort: TIdPort; const AMSec: Integer = IdTimeoutDefault; AByteEncoding: IIdTextEncoding = nil; ADestEncoding: IIdTextEncoding = nil): string;
procedure Send(const AHost: string; const APort: TIdPort; const AData: string; AByteEncoding: IIdTextEncoding = nil; ASrcEncoding: IIdTextEncoding = nil);
procedure BeginWork(AWorkMode: TWorkMode; const ASize: Int64 = 0);
procedure DoWork(AWorkMode: TWorkMode; const ACount: Int64);
procedure EndWork(AWorkMode: TWorkMode);
procedure RemoveFreeNotification(AComponent: TComponent);
```

C++Builder

```cpp
bool __fastcall SendQuery();
bool __fastcall QuickSend(const UnicodeString Mib, const UnicodeString DestCommunity, const UnicodeString DestHost, UnicodeString &Value);
bool __fastcall QuickSendTrap(const UnicodeString DestHost, const UnicodeString Enterprise, const UnicodeString DestCommunity, TIdPort DestPort, int Generic, int Specific, TIdMIBValueList * MIBValues);
bool __fastcall QuickReceiveTrap(UnicodeString &SrcHost, UnicodeString &Enterprise, UnicodeString &SrcCommunity, TIdPort &SrcPort, int &Generic, int &Specific, int &Seconds, TIdMIBValueList * MIBValues);
bool __fastcall SendTrap();
bool __fastcall ReceiveTrap();
void __fastcall OpenProxy();
void __fastcall CloseProxy();
void __fastcall Connect();
void __fastcall Disconnect();
bool __fastcall Connected();
int __fastcall ReceiveBuffer(TIdBytes &ABuffer, const int AMSec = IdTimeoutDefault);
int __fastcall ReceiveBuffer(TIdBytes &ABuffer, UnicodeString &VPeerIP, TIdPort &VPeerPort, int AMSec = IdTimeoutDefault);
int __fastcall ReceiveBuffer(TIdBytes &ABuffer, UnicodeString &VPeerIP, TIdPort &VPeerPort, TIdIPVersion &VIPVersion, const int AMSec = IdTimeoutDefault);
void __fastcall Send(const UnicodeString AData, _di_IIdTextEncoding AByteEncoding = nil, _di_IIdTextEncoding ASrcEncoding = nil);
void __fastcall SendBuffer(const UnicodeString AHost, const TIdPort APort, const TIdBytes ABuffer);
void __fastcall SendBuffer(const TIdBytes ABuffer);
void __fastcall SendBuffer(const UnicodeString AHost, const TIdPort APort, const TIdIPVersion AIPVersion, const TIdBytes ABuffer);
void __fastcall Broadcast(const UnicodeString AData, const TIdPort APort, const UnicodeString AIP = '', _di_IIdTextEncoding AByteEncoding = nil, _di_IIdTextEncoding ASrcEncoding = nil);
void __fastcall Broadcast(const TIdBytes AData, const TIdPort APort, const UnicodeString AIP = '');
UnicodeString __fastcall ReceiveString(const int AMSec = IdTimeoutDefault, _di_IIdTextEncoding AByteEncoding = nil, _di_IIdTextEncoding ADestEncoding = nil);
UnicodeString __fastcall ReceiveString(UnicodeString &VPeerIP, TIdPort &VPeerPort, const int AMSec = IdTimeoutDefault, _di_IIdTextEncoding AByteEncoding = nil, _di_IIdTextEncoding ADestEncoding = nil);
void __fastcall Send(const UnicodeString AHost, const TIdPort APort, const UnicodeString AData, _di_IIdTextEncoding AByteEncoding = nil, _di_IIdTextEncoding ASrcEncoding = nil);
void __fastcall BeginWork(TWorkMode AWorkMode, const long long ASize = 0);
void __fastcall DoWork(TWorkMode AWorkMode, const long long ACount);
void __fastcall EndWork(TWorkMode AWorkMode);
void __fastcall RemoveFreeNotification(TComponent * AComponent);
```

