# TIdFSP

unit: IdFSP

Add `IdFSP` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `SystemDesc: string (read-only)` | `string` | `__property UnicodeString SystemDesc /* read-only */;` |
| `SystemServerLogs: Boolean (read-only)` | `Boolean` | `__property bool SystemServerLogs /* read-only */;` |
| `SystemReadOnly: Boolean (read-only)` | `Boolean` | `__property bool SystemReadOnly /* read-only */;` |
| `SystemReverseLookupRequired: Boolean (read-only)` | `Boolean` | `__property bool SystemReverseLookupRequired /* read-only */;` |
| `SystemPrivateMode: Boolean (read-only)` | `Boolean` | `__property bool SystemPrivateMode /* read-only */;` |
| `SystemAcceptsExtraData: Boolean (read-only)` | `Boolean` | `__property bool SystemAcceptsExtraData /* read-only */;` |
| `ThruputControl: Boolean (read-only)` | `Boolean` | `__property bool ThruputControl /* read-only */;` |
| `ServerMaxThruPut: UInt32 (read-only)` | `UInt32` | `__property UInt32 ServerMaxThruPut /* read-only */;` |
| `ServerMaxPacketSize: Word (read-only)` | `Word` | `__property unsigned short ServerMaxPacketSize /* read-only */;` |
| `ClientMaxPacketSize: Word` | `Word` | `__property unsigned short ClientMaxPacketSize;` |
| `DirectoryListing: TIdFSPListItems (read-only)` | [TIdFSPListItems](../types/TIdFSPListItems.md) | `__property TIdFSPListItems * DirectoryListing /* read-only */;` |
| `DirInfo: TIdFSPDirInfo (read-only)` | [TIdFSPDirInfo](../types/TIdFSPDirInfo.md) | `__property TIdFSPDirInfo * DirInfo /* read-only */;` |
| `StatInfo: TIdFSPStatInfo (read-only)` | [TIdFSPStatInfo](../types/TIdFSPStatInfo.md) | `__property TIdFSPStatInfo * StatInfo /* read-only */;` |
| `Port: TIdPort` | `TIdPort` | `__property TIdPort Port;` |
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
| `OnWork: TWorkEvent` | [TWorkEvent](../types/TWorkEvent.md) | `__property TWorkEvent OnWork;` |
| `OnWorkBegin: TWorkBeginEvent` | [TWorkBeginEvent](../types/TWorkBeginEvent.md) | `__property TWorkBeginEvent OnWorkBegin;` |
| `OnWorkEnd: TWorkEndEvent` | [TWorkEndEvent](../types/TWorkEndEvent.md) | `__property TWorkEndEvent OnWorkEnd;` |
| `OnRecv: TIdFSPLogEvent` | [TIdFSPLogEvent](../types/TIdFSPLogEvent.md) | `__property TIdFSPLogEvent OnRecv;` |
| `OnSend: TIdFSPLogEvent` | [TIdFSPLogEvent](../types/TIdFSPLogEvent.md) | `__property TIdFSPLogEvent OnSend;` |
| `OnConnected: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnConnected;` |
| `OnDisconnected: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDisconnected;` |
| `OnStatus: TIdStatusEvent` | [TIdStatusEvent](../types/TIdStatusEvent.md) | `__property TIdStatusEvent OnStatus;` |

## Methods

Delphi

```pascal
procedure Connect;
procedure Disconnect;
procedure Version;
procedure AbortCmd;
procedure Delete(const AFilename: string);
procedure RemoveDir(const ADirName: string);
procedure Rename(const ASourceFile, ADestFile: string);
procedure MakeDir(const ADirName: string);
procedure List;
procedure List(const ASpecifier: string);
procedure GetDirInfo(const ADIR : String);
procedure GetDirInfo(const ADIR : String; ADirInfo : TIdFSPDirInfo);
procedure GetStatInfo(const APath : String);
procedure Get(const ASourceFile, ADestFile: string; const ACanOverwrite: Boolean = False; AResume: Boolean = False);
procedure Get(const ASourceFile: string; ADest: TStream; AResume: Boolean = False);
procedure Put(const ASource: TStream; const ADestFile: string; const AGMTTime : TDateTime = 0);
procedure Put(const ASourceFile: string; const ADestFile: string='');
procedure OpenProxy;
procedure CloseProxy;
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
void __fastcall Connect();
void __fastcall Disconnect();
void __fastcall Version();
void __fastcall AbortCmd();
void __fastcall Delete(const UnicodeString AFilename);
void __fastcall RemoveDir(const UnicodeString ADirName);
void __fastcall Rename(const UnicodeString ASourceFile, const UnicodeString ADestFile);
void __fastcall MakeDir(const UnicodeString ADirName);
void __fastcall List();
void __fastcall List(const UnicodeString ASpecifier);
void __fastcall GetDirInfo(const UnicodeString ADIR);
void __fastcall GetDirInfo(const UnicodeString ADIR, TIdFSPDirInfo * ADirInfo);
void __fastcall GetStatInfo(const UnicodeString APath);
void __fastcall Get(const UnicodeString ASourceFile, const UnicodeString ADestFile, const bool ACanOverwrite = False, bool AResume = False);
void __fastcall Get(const UnicodeString ASourceFile, TStream * ADest, bool AResume = False);
void __fastcall Put(TStream * const ASource, const UnicodeString ADestFile, const System::TDateTime AGMTTime = 0);
void __fastcall Put(const UnicodeString ASourceFile, const UnicodeString ADestFile = '');
void __fastcall OpenProxy();
void __fastcall CloseProxy();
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

