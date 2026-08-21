# TsgcQUICServer

unit: sgcQUIC
Edition: All-Access

Add `sgcQUIC` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `QUICOptions: TsgcQUICServerOptions` | [TsgcQUICServerOptions](../types/TsgcQUICServerOptions.md) | `__property TsgcQUICServerOptions * QUICOptions;` |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |
| `Connections: TObjectList<TsgcQUICServerConnection> (read-only)` | `TObjectList` | `__property TObjectList<TsgcQUICServerConnection> * Connections /* read-only */;` |
| `AlwaysMultiStream: Boolean` | `Boolean` | `__property bool AlwaysMultiStream;` |
| `LogFile: TsgcUDPLogFile` | [TsgcUDPLogFile](../types/TsgcUDPLogFile.md) | `__property TsgcUDPLogFile * LogFile;` |
| `WatchDog: TsgcUDPWatchDogServer_Options` | [TsgcUDPWatchDogServer_Options](../types/TsgcUDPWatchDogServer_Options.md) | `__property TsgcUDPWatchDogServer_Options * WatchDog;` |
| `Host: String` | `String` | `__property UnicodeString Host;` |
| `Port: Integer` | `Integer` | `__property int Port;` |
| `Bindings: TIdSocketHandles` | [TIdSocketHandles](../types/TIdSocketHandles.md) | `__property TIdSocketHandles * Bindings;` |
| `DTLS: Boolean` | `Boolean` | `__property bool DTLS;` |
| `DTLSOptions: TsgcUDPDTLS_Options` | [TsgcUDPDTLS_Options](../types/TsgcUDPDTLS_Options.md) | `__property TsgcUDPDTLS_Options * DTLSOptions;` |
| `UseNagle: Boolean` | `Boolean` | `__property bool UseNagle;` |
| `IPVersion: TIdIPVersion` | [TIdIPVersion](../types/TIdIPVersion.md) | `__property TIdIPVersion * IPVersion;` |
| `ConnectTimeout: Integer` | `Integer` | `__property int ConnectTimeout;` |
| `WriteTimeout: Integer` | `Integer` | `__property int WriteTimeout;` |
| `ReadTimeout: Integer` | `Integer` | `__property int ReadTimeout;` |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnQUICConnect: TsgcQUICServerConnectEvent` | [TsgcQUICServerConnectEvent](../types/TsgcQUICServerConnectEvent.md) | `__property TsgcQUICServerConnectEvent OnQUICConnect;` |
| `OnQUICDisconnect: TsgcQUICServerDisconnectEvent` | [TsgcQUICServerDisconnectEvent](../types/TsgcQUICServerDisconnectEvent.md) | `__property TsgcQUICServerDisconnectEvent OnQUICDisconnect;` |
| `OnQUICData: TsgcQUICServerDataEvent` | [TsgcQUICServerDataEvent](../types/TsgcQUICServerDataEvent.md) | `__property TsgcQUICServerDataEvent OnQUICData;` |
| `OnQUICException: TsgcQUICServerExceptionEvent` | [TsgcQUICServerExceptionEvent](../types/TsgcQUICServerExceptionEvent.md) | `__property TsgcQUICServerExceptionEvent OnQUICException;` |
| `OnStartup: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnStartup;` |
| `OnShutdown: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnShutdown;` |
| `OnQUICStreamData: TsgcQUICServerStreamDataEvent` | [TsgcQUICServerStreamDataEvent](../types/TsgcQUICServerStreamDataEvent.md) | `__property TsgcQUICServerStreamDataEvent OnQUICStreamData;` |
| `OnBeforeWatchDog: TsgcUDPOnBeforeWatchDogEvent` | [TsgcUDPOnBeforeWatchDogEvent](../types/TsgcUDPOnBeforeWatchDogEvent.md) | `__property TsgcUDPOnBeforeWatchDogEvent OnBeforeWatchDog;` |

## Methods

Delphi

```pascal
function ConnectionCount: Integer;
procedure Start;
procedure Stop;
procedure WriteData(const aConnection: TsgcQUICServerConnection; const aData: TBytes);
function OpenStream(const aConnection: TsgcQUICServerConnection; aUnidirectional: Boolean): TsgcQUICServerStream;
procedure WriteStreamData(const aStream: TsgcQUICServerStream; const aData: TBytes);
procedure ConcludeStream(const aConnection: TsgcQUICServerConnection; const aStream: TsgcQUICServerStream);
procedure ClearDTLS;
function AddBinding(const aIPAddress: string; aPort: Integer; const aName: string = ''): TIdSocketHandle;
function RemoveBinding(const aIPAddress: string; aPort: Integer): Boolean;
function GetBinding(const aIPAddress: string; aPort: Integer) : TIdSocketHandle;
procedure ReStart;
procedure EnterCS;
procedure LeaveCS;
```

C++Builder

```cpp
int __fastcall ConnectionCount();
void __fastcall Start();
void __fastcall Stop();
void __fastcall WriteData(const TsgcQUICServerConnection * aConnection, const System::DynamicArray<System::Byte> aData);
TsgcQUICServerStream * __fastcall OpenStream(const TsgcQUICServerConnection * aConnection, bool aUnidirectional);
void __fastcall WriteStreamData(const TsgcQUICServerStream * aStream, const System::DynamicArray<System::Byte> aData);
void __fastcall ConcludeStream(const TsgcQUICServerConnection * aConnection, const TsgcQUICServerStream * aStream);
void __fastcall ClearDTLS();
TIdSocketHandle * __fastcall AddBinding(const UnicodeString aIPAddress, int aPort, const UnicodeString aName = '');
bool __fastcall RemoveBinding(const UnicodeString aIPAddress, int aPort);
TIdSocketHandle * __fastcall GetBinding(const UnicodeString aIPAddress, int aPort);
void __fastcall ReStart();
void __fastcall EnterCS();
void __fastcall LeaveCS();
```

