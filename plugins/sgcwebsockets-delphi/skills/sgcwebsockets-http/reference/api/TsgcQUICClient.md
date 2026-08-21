# TsgcQUICClient

unit: sgcQUIC
Edition: All-Access

Add `sgcQUIC` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
| `Host: String` | `String` | `__property UnicodeString Host;` |
| `Port: Integer` | `Integer` | `__property int Port;` |
| `QUICOptions: TsgcQUICClient_Options` | [TsgcQUICClient_Options](../types/TsgcQUICClient_Options.md) | `__property TsgcQUICClient_Options * QUICOptions;` |
| `SSLQUIC: Boolean` | `Boolean` | `__property bool SSLQUIC;` |
| `SSLQUICOptions: TsgcSSLQUICClient_Options` | [TsgcSSLQUICClient_Options](../types/TsgcSSLQUICClient_Options.md) | `__property TsgcSSLQUICClient_Options * SSLQUICOptions;` |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |
| `Proxy: TsgcUDPProxy_Options` | [TsgcUDPProxy_Options](../types/TsgcUDPProxy_Options.md) | `__property TsgcUDPProxy_Options * Proxy;` |
| `LogFile: TsgcUDPLogFile` | [TsgcUDPLogFile](../types/TsgcUDPLogFile.md) | `__property TsgcUDPLogFile * LogFile;` |
| `IPVersion: TIdIPVersion` | [TIdIPVersion](../types/TIdIPVersion.md) | `__property TIdIPVersion * IPVersion;` |
| `DTLS: Boolean` | `Boolean` | `__property bool DTLS;` |
| `DTLSOptions: TsgcUDPDTLSClient_Options` | [TsgcUDPDTLSClient_Options](../types/TsgcUDPDTLSClient_Options.md) | `__property TsgcUDPDTLSClient_Options * DTLSOptions;` |
| `UseNagle: Boolean` | `Boolean` | `__property bool UseNagle;` |
| `UDPMode: TsgcUDPMode` | [TsgcUDPMode](../types/TsgcUDPMode.md) | `__property TsgcUDPMode * UDPMode;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnQUICConnect: TsgcQUICConnectEvent` | [TsgcQUICConnectEvent](../types/TsgcQUICConnectEvent.md) | `__property TsgcQUICConnectEvent OnQUICConnect;` |
| `OnQUICDisconnect: TsgcQUICDisconnectEvent` | [TsgcQUICDisconnectEvent](../types/TsgcQUICDisconnectEvent.md) | `__property TsgcQUICDisconnectEvent OnQUICDisconnect;` |
| `OnQUICException: TsgcQUICExceptionEvent` | [TsgcQUICExceptionEvent](../types/TsgcQUICExceptionEvent.md) | `__property TsgcQUICExceptionEvent OnQUICException;` |
| `OnQUICStreamData: TsgcQUICClientStreamDataEvent` | [TsgcQUICClientStreamDataEvent](../types/TsgcQUICClientStreamDataEvent.md) | `__property TsgcQUICClientStreamDataEvent OnQUICStreamData;` |

## Methods

Delphi

```pascal
function Connect(const aTimeout: Integer = 10000): Boolean;
function Disconnect(const aTimeout: Integer = 10000): Boolean;
function Connected: Boolean;
procedure Start;
procedure Stop;
procedure ClearSSLQUIC;
procedure WriteData(const aValue: String);
procedure EnableMultiStream;
function OpenStream(aUnidirectional: Boolean = False): TsgcQUICClientStream;
procedure WriteStreamData(const aStream: TsgcQUICClientStream; const aData: TBytes);
procedure AddCommand(const aCommand: TsgcUDPCommands);
procedure AddBytes(const ABytes: TIdBytes);
procedure ClearDTLS;
procedure EnterCS;
procedure LeaveCS;
```

C++Builder

```cpp
bool __fastcall Connect(const int aTimeout = 10000);
bool __fastcall Disconnect(const int aTimeout = 10000);
bool __fastcall Connected();
void __fastcall Start();
void __fastcall Stop();
void __fastcall ClearSSLQUIC();
void __fastcall WriteData(const UnicodeString aValue);
void __fastcall EnableMultiStream();
TsgcQUICClientStream * __fastcall OpenStream(bool aUnidirectional = False);
void __fastcall WriteStreamData(const TsgcQUICClientStream * aStream, const System::DynamicArray<System::Byte> aData);
void __fastcall AddCommand(const TsgcUDPCommands * aCommand);
void __fastcall AddBytes(const TIdBytes * ABytes);
void __fastcall ClearDTLS();
void __fastcall EnterCS();
void __fastcall LeaveCS();
```

