# TIdSMTP

unit: IdSMTP

Add `IdSMTP` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `DidAuthenticate: Boolean (read-only)` | `Boolean` | `__property bool DidAuthenticate /* read-only */;` |
| `AuthType: TIdSMTPAuthenticationType` | [TIdSMTPAuthenticationType](../types/TIdSMTPAuthenticationType.md) | `__property TIdSMTPAuthenticationType AuthType;` |
| `Host: string` | `string` | `__property UnicodeString Host;` |
| `Password: string` | `string` | `__property UnicodeString Password;` |
| `Port: TIdPort` | `TIdPort` | `__property TIdPort Port;` |
| `SASLMechanisms: TIdSASLEntries` | [TIdSASLEntries](../types/TIdSASLEntries.md) | `__property TIdSASLEntries * SASLMechanisms;` |
| `UseTLS: TIdUseTLS` | [TIdUseTLS](../types/TIdUseTLS.md) | `__property TIdUseTLS UseTLS;` |
| `Username: string` | `string` | `__property UnicodeString Username;` |
| `ValidateAuthLoginCapability: Boolean` | `Boolean` | `__property bool ValidateAuthLoginCapability;` |
| `MailAgent: string` | `string` | `__property UnicodeString MailAgent;` |
| `HeloName: string` | `string` | `__property UnicodeString HeloName;` |
| `UseEhlo: Boolean` | `Boolean` | `__property bool UseEhlo;` |
| `PipeLine: Boolean` | `Boolean` | `__property bool PipeLine;` |
| `UseVerp: Boolean` | `Boolean` | `__property bool UseVerp;` |
| `VerpDelims: string` | `string` | `__property UnicodeString VerpDelims;` |
| `DSNNotify: TIdSMTPDSNNotify` | `TIdSMTPDSNNotify` | `__property TIdSMTPDSNNotify DSNNotify;` |
| `DSNReturn: TIdSMTPDSNReturn` | [TIdSMTPDSNReturn](../types/TIdSMTPDSNReturn.md) | `__property TIdSMTPDSNReturn DSNReturn;` |
| `DSNEnvelopeID: string` | `string` | `__property UnicodeString DSNEnvelopeID;` |
| `MsgLineLength: integer` | `integer` | `__property int MsgLineLength;` |
| `MsgLineFold: string` | `string` | `__property UnicodeString MsgLineFold;` |
| `SupportsTLS: boolean (read-only)` | `boolean` | `__property bool SupportsTLS /* read-only */;` |
| `Capabilities: TStrings (read-only)` | `TStrings` | `__property TStrings * Capabilities /* read-only */;` |
| `BoundIP: string` | `string` | `__property UnicodeString BoundIP;` |
| `BoundPort: TIdPort` | `TIdPort` | `__property TIdPort BoundPort;` |
| `BoundPortMax: TIdPort` | `TIdPort` | `__property TIdPort BoundPortMax;` |
| `BoundPortMin: TIdPort` | `TIdPort` | `__property TIdPort BoundPortMin;` |
| `ConnectTimeout: Integer` | `Integer` | `__property int ConnectTimeout;` |
| `ReadTimeout: Integer` | `Integer` | `__property int ReadTimeout;` |
| `ReuseSocket: TIdReuseSocket` | [TIdReuseSocket](../types/TIdReuseSocket.md) | `__property TIdReuseSocket ReuseSocket;` |
| `UseNagle: Boolean` | `Boolean` | `__property bool UseNagle;` |
| `LingerState: Integer` | `Integer` | `__property int LingerState;` |
| `Greeting: TIdReply` | [TIdReply](../types/TIdReply.md) | `__property TIdReply * Greeting;` |
| `LastCmdResult: TIdReply (read-only)` | [TIdReply](../types/TIdReply.md) | `__property TIdReply * LastCmdResult /* read-only */;` |
| `ManagedIOHandler: Boolean` | `Boolean` | `__property bool ManagedIOHandler;` |
| `Socket: TIdIOHandlerSocket (read-only)` | [TIdIOHandlerSocket](../types/TIdIOHandlerSocket.md) | `__property TIdIOHandlerSocket * Socket /* read-only */;` |
| `Intercept: TIdConnectionIntercept` | [TIdConnectionIntercept](../types/TIdConnectionIntercept.md) | `__property TIdConnectionIntercept * Intercept;` |
| `IOHandler: TIdIOHandler` | [TIdIOHandler](../types/TIdIOHandler.md) | `__property TIdIOHandler * IOHandler;` |
| `WorkTarget: TIdComponent` | [TIdComponent](../types/TIdComponent.md) | `__property TIdComponent * WorkTarget;` |
| `Version: string (read-only)` | `string` | `__property UnicodeString Version /* read-only */;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnTLSNotAvailable: TIdOnTLSNegotiationFailure` | [TIdOnTLSNegotiationFailure](../types/TIdOnTLSNegotiationFailure.md) | `__property TIdOnTLSNegotiationFailure OnTLSNotAvailable;` |
| `OnFailedRecipient: TIdSMTPFailedRecipient` | [TIdSMTPFailedRecipient](../types/TIdSMTPFailedRecipient.md) | `__property TIdSMTPFailedRecipient OnFailedRecipient;` |
| `OnFailedEHLO: TIdSMTPFailedEHLO` | [TIdSMTPFailedEHLO](../types/TIdSMTPFailedEHLO.md) | `__property TIdSMTPFailedEHLO OnFailedEHLO;` |
| `OnTLSHandShakeFailed: TIdOnTLSNegotiationFailure` | [TIdOnTLSNegotiationFailure](../types/TIdOnTLSNegotiationFailure.md) | `__property TIdOnTLSNegotiationFailure OnTLSHandShakeFailed;` |
| `OnTLSNegCmdFailed: TIdOnTLSNegotiationFailure` | [TIdOnTLSNegotiationFailure](../types/TIdOnTLSNegotiationFailure.md) | `__property TIdOnTLSNegotiationFailure OnTLSNegCmdFailed;` |
| `OnBeforeBind: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnBeforeBind;` |
| `OnAfterBind: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnAfterBind;` |
| `OnSocketAllocated: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnSocketAllocated;` |
| `OnConnected: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnConnected;` |
| `OnDisconnected: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDisconnected;` |
| `OnWork: TWorkEvent` | [TWorkEvent](../types/TWorkEvent.md) | `__property TWorkEvent OnWork;` |
| `OnWorkBegin: TWorkBeginEvent` | [TWorkBeginEvent](../types/TWorkBeginEvent.md) | `__property TWorkBeginEvent OnWorkBegin;` |
| `OnWorkEnd: TWorkEndEvent` | [TWorkEndEvent](../types/TWorkEndEvent.md) | `__property TWorkEndEvent OnWorkEnd;` |
| `OnStatus: TIdStatusEvent` | [TIdStatusEvent](../types/TIdStatusEvent.md) | `__property TIdStatusEvent OnStatus;` |

## Methods

Delphi

```pascal
procedure Assign(Source: TPersistent);
function Authenticate: Boolean;
procedure Connect;
procedure Disconnect(ANotifyPeer: Boolean);
procedure DisconnectNotifyPeer;
class procedure QuickSend(const AHost, ASubject, ATo, AFrom, AText: string);
class procedure QuickSend(const AHost, ASubject, ATo, AFrom, AText, AContentType, ACharset, AContentTransferEncoding: string);
procedure Expand(AUserName : String; AResults : TStrings);
function Verify(AUserName : String) : String;
procedure Send(AMsg: TIdMessage);
procedure Send(AMsg: TIdMessage; ARecipients: TIdEMailAddressList);
procedure Send(AMsg: TIdMessage; const AFrom: string);
procedure Send(AMsg: TIdMessage; ARecipients: TIdEMailAddressList; const AFrom: string);
procedure ProcessMessage(AMsg: TIdMessage; AHeaderOnly: Boolean = False);
procedure ProcessMessage(AMsg: TIdMessage; AStream: TStream; AHeaderOnly: Boolean = False);
procedure ProcessMessage(AMsg: TIdMessage; const AFilename: string; AHeaderOnly: Boolean = False);
procedure SendMsg(AMsg: TIdMessage; AHeadersOnly: Boolean = False);
procedure Connect(const AHost: string);
procedure Connect(const AHost: string; const APort: TIdPort);
function ConnectAndGetAll: string;
procedure CreateIOHandler(ABaseType: TIdIOHandlerClass = nil);
procedure CheckForGracefulDisconnect(ARaiseExceptionIfDisconnected: Boolean = True);
function CheckResponse(const AResponse: Int16; const AAllowedResponses: array of Int16): Int16;
function CheckResponse(const AResponse, AAllowedResponse: string): string;
function Connected: Boolean;
procedure Disconnect;
procedure GetInternalResponse(AEncoding: IIdTextEncoding = nil);
function GetResponse(const AAllowedResponse: Int16 = -1; AEncoding: IIdTextEncoding = nil): Int16;
function GetResponse(const AAllowedResponses: array of Int16; AEncoding: IIdTextEncoding = nil): Int16;
function GetResponse(const AAllowedResponse: string; AEncoding: IIdTextEncoding = nil): string;
procedure RaiseExceptionForLastCmdResult;
procedure RaiseExceptionForLastCmdResult(AException: TClassIdException);
function SendCmd(AOut: string; const AResponse: Int16 = -1; AEncoding: IIdTextEncoding = nil): Int16;
function SendCmd(AOut: string; const AResponse: array of Int16; AEncoding: IIdTextEncoding = nil): Int16;
function SendCmd(AOut: string; const AResponse: string; AEncoding: IIdTextEncoding = nil): string;
procedure WriteHeader(AHeader: TStrings);
procedure WriteRFCStrings(AStrings: TStrings);
procedure BeginWork(AWorkMode: TWorkMode; const ASize: Int64 = 0);
procedure DoWork(AWorkMode: TWorkMode; const ACount: Int64);
procedure EndWork(AWorkMode: TWorkMode);
procedure RemoveFreeNotification(AComponent: TComponent);
```

C++Builder

```cpp
void __fastcall Assign(TPersistent * Source);
bool __fastcall Authenticate();
void __fastcall Connect();
void __fastcall Disconnect(bool ANotifyPeer);
void __fastcall DisconnectNotifyPeer();
static void __fastcall QuickSend(const UnicodeString AHost, const UnicodeString ASubject, const UnicodeString ATo, const UnicodeString AFrom, const UnicodeString AText);
static void __fastcall QuickSend(const UnicodeString AHost, const UnicodeString ASubject, const UnicodeString ATo, const UnicodeString AFrom, const UnicodeString AText, const UnicodeString AContentType, const UnicodeString ACharset, const UnicodeString AContentTransferEncoding);
void __fastcall Expand(UnicodeString AUserName, TStrings * AResults);
UnicodeString __fastcall Verify(UnicodeString AUserName);
void __fastcall Send(TIdMessage * AMsg);
void __fastcall Send(TIdMessage * AMsg, TIdEMailAddressList * ARecipients);
void __fastcall Send(TIdMessage * AMsg, const UnicodeString AFrom);
void __fastcall Send(TIdMessage * AMsg, TIdEMailAddressList * ARecipients, const UnicodeString AFrom);
void __fastcall ProcessMessage(TIdMessage * AMsg, bool AHeaderOnly = False);
void __fastcall ProcessMessage(TIdMessage * AMsg, TStream * AStream, bool AHeaderOnly = False);
void __fastcall ProcessMessage(TIdMessage * AMsg, const UnicodeString AFilename, bool AHeaderOnly = False);
void __fastcall SendMsg(TIdMessage * AMsg, bool AHeadersOnly = False);
void __fastcall Connect(const UnicodeString AHost);
void __fastcall Connect(const UnicodeString AHost, const TIdPort APort);
UnicodeString __fastcall ConnectAndGetAll();
void __fastcall CreateIOHandler(TIdIOHandlerClass ABaseType = nil);
void __fastcall CheckForGracefulDisconnect(bool ARaiseExceptionIfDisconnected = True);
Int16 __fastcall CheckResponse(const Int16 AResponse, const Int16 *AAllowedResponses, const NativeInt AAllowedResponses_High);
UnicodeString __fastcall CheckResponse(const UnicodeString AResponse, const UnicodeString AAllowedResponse);
bool __fastcall Connected();
void __fastcall Disconnect();
void __fastcall GetInternalResponse(_di_IIdTextEncoding AEncoding = nil);
Int16 __fastcall GetResponse(const Int16 AAllowedResponse = -1, _di_IIdTextEncoding AEncoding = nil);
Int16 __fastcall GetResponse(const Int16 *AAllowedResponses, const NativeInt AAllowedResponses_High, _di_IIdTextEncoding AEncoding = nil);
UnicodeString __fastcall GetResponse(const UnicodeString AAllowedResponse, _di_IIdTextEncoding AEncoding = nil);
void __fastcall RaiseExceptionForLastCmdResult();
void __fastcall RaiseExceptionForLastCmdResult(TClassIdException AException);
Int16 __fastcall SendCmd(UnicodeString AOut, const Int16 AResponse = -1, _di_IIdTextEncoding AEncoding = nil);
Int16 __fastcall SendCmd(UnicodeString AOut, const Int16 *AResponse, const NativeInt AResponse_High, _di_IIdTextEncoding AEncoding = nil);
UnicodeString __fastcall SendCmd(UnicodeString AOut, const UnicodeString AResponse, _di_IIdTextEncoding AEncoding = nil);
void __fastcall WriteHeader(TStrings * AHeader);
void __fastcall WriteRFCStrings(TStrings * AStrings);
void __fastcall BeginWork(TWorkMode AWorkMode, const long long ASize = 0);
void __fastcall DoWork(TWorkMode AWorkMode, const long long ACount);
void __fastcall EndWork(TWorkMode AWorkMode);
void __fastcall RemoveFreeNotification(TComponent * AComponent);
```

