# TsgcHTTP3Client

unit: sgcQUIC
Edition: All-Access

Add `sgcQUIC` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Host: string (read-only)` | `string` | `__property UnicodeString Host /* read-only */;` |
| `Port: Integer (read-only)` | `Integer` | `__property int Port /* read-only */;` |
| `UserAgent: string` | `string` | `__property UnicodeString UserAgent;` |
| `ConnectTimeout: Integer` | `Integer` | `__property int ConnectTimeout;` |
| `ReadTimeout: Integer` | `Integer` | `__property int ReadTimeout;` |
| `MaxResponseSize: Int64` | `Int64` | `__property long long MaxResponseSize;` |
| `TLSOptions: TsgcHTTP3SSLOptions` | [TsgcHTTP3SSLOptions](../types/TsgcHTTP3SSLOptions.md) | `__property TsgcHTTP3SSLOptions * TLSOptions;` |
| `Settings: TsgcHTTP3Settings` | [TsgcHTTP3Settings](../types/TsgcHTTP3Settings.md) | `__property TsgcHTTP3Settings * Settings;` |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |
| `PeerSettings: TsgcHTTP3Settings (read-only)` | [TsgcHTTP3Settings](../types/TsgcHTTP3Settings.md) | `__property TsgcHTTP3Settings * PeerSettings /* read-only */;` |
| `WebTransportSessions: TsgcWebTransportSessions (read-only)` | [TsgcWebTransportSessions](../types/TsgcWebTransportSessions.md) | `__property TsgcWebTransportSessions * WebTransportSessions /* read-only */;` |
| `NextStreamId: Int64 (read-only)` | `Int64` | `__property long long NextStreamId /* read-only */;` |
| `PeerControlStreamId: Int64 (read-only)` | `Int64` | `__property long long PeerControlStreamId /* read-only */;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnResponse: TsgcHTTP3ResponseEvent` | [TsgcHTTP3ResponseEvent](../types/TsgcHTTP3ResponseEvent.md) | `__property TsgcHTTP3ResponseEvent OnResponse;` |
| `OnError: TsgcHTTP3ErrorEvent` | [TsgcHTTP3ErrorEvent](../types/TsgcHTTP3ErrorEvent.md) | `__property TsgcHTTP3ErrorEvent OnError;` |
| `OnConnect: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnConnect;` |
| `OnDisconnect: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDisconnect;` |
| `OnGoAway: TsgcHTTP3GoAwayEvent` | [TsgcHTTP3GoAwayEvent](../types/TsgcHTTP3GoAwayEvent.md) | `__property TsgcHTTP3GoAwayEvent OnGoAway;` |
| `OnPushPromise: TsgcHTTP3PushPromiseEvent` | [TsgcHTTP3PushPromiseEvent](../types/TsgcHTTP3PushPromiseEvent.md) | `__property TsgcHTTP3PushPromiseEvent OnPushPromise;` |
| `OnHTTP3Exception: TsgcHTTP3ExceptionEvent` | [TsgcHTTP3ExceptionEvent](../types/TsgcHTTP3ExceptionEvent.md) | `__property TsgcHTTP3ExceptionEvent OnHTTP3Exception;` |
| `OnHTTP3BeforeRequest: TsgcHTTP3BeforeRequestEvent` | [TsgcHTTP3BeforeRequestEvent](../types/TsgcHTTP3BeforeRequestEvent.md) | `__property TsgcHTTP3BeforeRequestEvent OnHTTP3BeforeRequest;` |
| `OnAltSvc: TsgcAltSvcEvent` | [TsgcAltSvcEvent](../types/TsgcAltSvcEvent.md) | `__property TsgcAltSvcEvent OnAltSvc;` |
| `OnPush: TsgcHTTP3PushEvent` | [TsgcHTTP3PushEvent](../types/TsgcHTTP3PushEvent.md) | `__property TsgcHTTP3PushEvent OnPush;` |
| `OnTunnelData: TsgcHTTP3TunnelDataEvent` | [TsgcHTTP3TunnelDataEvent](../types/TsgcHTTP3TunnelDataEvent.md) | `__property TsgcHTTP3TunnelDataEvent OnTunnelData;` |

## Methods

Delphi

```pascal
procedure Connect(const aHost: string; aPort: Integer = 443);
procedure Disconnect;
function Connected: Boolean;
function Get(const aURL: string): string;
function Post(const aURL: string; const aData: string; const aContentType: string = 'application/x-www-form-urlencoded') : string;
function Put(const aURL: string; const aData: string; const aContentType: string = 'application/json'): string;
function Delete(const aURL: string): string;
function Head(const aURL: string): TsgcHTTP3Response;
function Patch(const aURL: string; const aData: string; const aContentType: string = 'application/json'): string;
function RequestOptions(const aURL: string): string;
function Trace(const aURL: string): string;
function Query(const aURL: string; const aData: string; const aContentType: string = 'application/x-www-form-urlencoded') : string;
procedure GetAsync(const aURL: string);
procedure PostAsync(const aURL: string; const aData: string; const aContentType: string = 'application/x-www-form-urlencoded');
procedure PutAsync(const aURL: string; const aData: string; const aContentType: string = 'application/json');
procedure DeleteAsync(const aURL: string);
procedure PatchAsync(const aURL: string; const aData: string; const aContentType: string = 'application/json');
procedure OptionsAsync(const aURL: string);
procedure TraceAsync(const aURL: string);
procedure ConnectAsync(const aURL: string);
procedure QueryAsync(const aURL: string; const aData: string; const aContentType: string = 'application/x-www-form-urlencoded');
procedure CancelPush(aPushId: Int64);
procedure SetMaxPushId(aMaxPushId: Int64);
function ExtendedConnect(const aURL, aProtocol: string): Boolean;
procedure TunnelSend(const aData: TBytes);
procedure TunnelPump(aTimeoutMs: Integer);
function ServerSupportsWebTransport: Boolean;
function QPACKDynamicInserts: Integer;
function BlockedThenResumedCount: Integer;
function WebTransportConnect(const aURL: string): TsgcWebTransportSession;
procedure WebTransportProcessEvents;
```

C++Builder

```cpp
void __fastcall Connect(const UnicodeString aHost, int aPort = 443);
void __fastcall Disconnect();
bool __fastcall Connected();
UnicodeString __fastcall Get(const UnicodeString aURL);
UnicodeString __fastcall Post(const UnicodeString aURL, const UnicodeString aData, const UnicodeString aContentType = 'application/x-www-form-urlencoded');
UnicodeString __fastcall Put(const UnicodeString aURL, const UnicodeString aData, const UnicodeString aContentType = 'application/json');
UnicodeString __fastcall Delete(const UnicodeString aURL);
TsgcHTTP3Response * __fastcall Head(const UnicodeString aURL);
UnicodeString __fastcall Patch(const UnicodeString aURL, const UnicodeString aData, const UnicodeString aContentType = 'application/json');
UnicodeString __fastcall RequestOptions(const UnicodeString aURL);
UnicodeString __fastcall Trace(const UnicodeString aURL);
UnicodeString __fastcall Query(const UnicodeString aURL, const UnicodeString aData, const UnicodeString aContentType = 'application/x-www-form-urlencoded');
void __fastcall GetAsync(const UnicodeString aURL);
void __fastcall PostAsync(const UnicodeString aURL, const UnicodeString aData, const UnicodeString aContentType = 'application/x-www-form-urlencoded');
void __fastcall PutAsync(const UnicodeString aURL, const UnicodeString aData, const UnicodeString aContentType = 'application/json');
void __fastcall DeleteAsync(const UnicodeString aURL);
void __fastcall PatchAsync(const UnicodeString aURL, const UnicodeString aData, const UnicodeString aContentType = 'application/json');
void __fastcall OptionsAsync(const UnicodeString aURL);
void __fastcall TraceAsync(const UnicodeString aURL);
void __fastcall ConnectAsync(const UnicodeString aURL);
void __fastcall QueryAsync(const UnicodeString aURL, const UnicodeString aData, const UnicodeString aContentType = 'application/x-www-form-urlencoded');
void __fastcall CancelPush(long long aPushId);
void __fastcall SetMaxPushId(long long aMaxPushId);
bool __fastcall ExtendedConnect(const UnicodeString aURL, const UnicodeString aProtocol);
void __fastcall TunnelSend(const System::DynamicArray<System::Byte> aData);
void __fastcall TunnelPump(int aTimeoutMs);
bool __fastcall ServerSupportsWebTransport();
int __fastcall QPACKDynamicInserts();
int __fastcall BlockedThenResumedCount();
TsgcWebTransportSession * __fastcall WebTransportConnect(const UnicodeString aURL);
void __fastcall WebTransportProcessEvents();
```

