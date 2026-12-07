# TIdFTP

kind: class
unit: IdFTP

## Properties

| Delphi | Type |
| --- | --- |
| `IsCompressionSupported: Boolean (read-only)` | `Boolean` |
| `SupportsVerification: Boolean (read-only)` | `Boolean` |
| `CanResume: Boolean (read-only)` | `Boolean` |
| `CanUseMLS: Boolean (read-only)` | `Boolean` |
| `DirectoryListing: TIdFTPListItems (read-only)` | [TIdFTPListItems](./TIdFTPListItems.md) |
| `DirFormat: String (read-only)` | `String` |
| `LangsSupported: TStrings (read-only)` | `TStrings` |
| `ListParserClass: TIdFTPListParseClass` | [TIdFTPListParseClass](./TIdFTPListParseClass.md) |
| `LoginMsg: TIdReplyFTP (read-only)` | [TIdReplyFTP](./TIdReplyFTP.md) |
| `ListResult: TStrings (read-only)` | `TStrings` |
| `SystemDesc: string (read-only)` | `string` |
| `TZInfo: TIdFTPTZInfo` | [TIdFTPTZInfo](./TIdFTPTZInfo.md) |
| `UsingExtDataPort: Boolean (read-only)` | `Boolean` |
| `UsingNATFastTrack: Boolean (read-only)` | `Boolean` |
| `UsingSFTP: Boolean (read-only)` | `Boolean` |
| `CurrentTransferMode: TIdFTPTransferMode` | [TIdFTPTransferMode](./TIdFTPTransferMode.md) |
| `DefStringEncoding: IIdTextEncoding` | [IIdTextEncoding](./IIdTextEncoding.md) |
| `ServerInfo: TIdFTPServerIdentifier (read-only)` | [TIdFTPServerIdentifier](./TIdFTPServerIdentifier.md) |
| `IPVersion: TIdIPVersion` | [TIdIPVersion](./TIdIPVersion.md) |
| `AutoIssueFEAT: Boolean` | `Boolean` |
| `AutoLogin: Boolean` | `Boolean` |
| `Compressor: TIdZLibCompressorBase` | [TIdZLibCompressorBase](./TIdZLibCompressorBase.md) |
| `Host: string` | `string` |
| `UseCCC: Boolean` | `Boolean` |
| `Passive: boolean` | `boolean` |
| `PassiveUseControlHost: Boolean` | `Boolean` |
| `DataPortProtection: TIdFTPDataPortSecurity` | [TIdFTPDataPortSecurity](./TIdFTPDataPortSecurity.md) |
| `AUTHCmd: TAuthCmd` | [TAuthCmd](./TAuthCmd.md) |
| `ConnectTimeout: Integer` | `Integer` |
| `DataPort: TIdPort` | `TIdPort` |
| `DataPortMin: TIdPort` | `TIdPort` |
| `DataPortMax: TIdPort` | `TIdPort` |
| `ExternalIP: String` | `String` |
| `Password: string` | `string` |
| `TransferType: TIdFTPTransferType` | [TIdFTPTransferType](./TIdFTPTransferType.md) |
| `TransferTimeout: Integer` | `Integer` |
| `ListenTimeout: Integer` | `Integer` |
| `Username: string` | `string` |
| `Port: TIdPort` | `TIdPort` |
| `UseExtensionDataPort: Boolean` | `Boolean` |
| `UseMLIS: Boolean` | `Boolean` |
| `TryNATFastTrack: Boolean` | `Boolean` |
| `NATKeepAlive: TIdFTPKeepAlive` | [TIdFTPKeepAlive](./TIdFTPKeepAlive.md) |
| `ProxySettings: TIdFtpProxySettings` | [TIdFtpProxySettings](./TIdFtpProxySettings.md) |
| `Account: string` | `string` |
| `ClientInfo: TIdFTPClientIdentifier` | [TIdFTPClientIdentifier](./TIdFTPClientIdentifier.md) |
| `UseHOST: Boolean` | `Boolean` |
| `ServerHOST: String` | `String` |
| `UseTLS: TIdUseTLS` | [TIdUseTLS](./TIdUseTLS.md) |
| `ReadTimeout: Integer` | `Integer` |
| `SupportsTLS: boolean (read-only)` | `boolean` |
| `Capabilities: TStrings (read-only)` | `TStrings` |
| `BoundIP: string` | `string` |
| `BoundPort: TIdPort` | `TIdPort` |
| `BoundPortMax: TIdPort` | `TIdPort` |
| `BoundPortMin: TIdPort` | `TIdPort` |
| `ReuseSocket: TIdReuseSocket` | [TIdReuseSocket](./TIdReuseSocket.md) |
| `UseNagle: Boolean` | `Boolean` |
| `LingerState: Integer` | `Integer` |
| `Greeting: TIdReply` | [TIdReply](./TIdReply.md) |
| `LastCmdResult: TIdReply (read-only)` | [TIdReply](./TIdReply.md) |
| `ManagedIOHandler: Boolean` | `Boolean` |
| `Socket: TIdIOHandlerSocket (read-only)` | [TIdIOHandlerSocket](./TIdIOHandlerSocket.md) |
| `Intercept: TIdConnectionIntercept` | [TIdConnectionIntercept](./TIdConnectionIntercept.md) |
| `IOHandler: TIdIOHandler` | [TIdIOHandler](./TIdIOHandler.md) |
| `WorkTarget: TIdComponent` | [TIdComponent](./TIdComponent.md) |
| `Version: string (read-only)` | `string` |

## Events

| Delphi | Type |
| --- | --- |
| `OnTLSNotAvailable: TIdOnTLSNegotiationFailure` | [TIdOnTLSNegotiationFailure](./TIdOnTLSNegotiationFailure.md) |
| `OnBannerBeforeLogin: TIdFTPBannerEvent` | [TIdFTPBannerEvent](./TIdFTPBannerEvent.md) |
| `OnBannerAfterLogin: TIdFTPBannerEvent` | [TIdFTPBannerEvent](./TIdFTPBannerEvent.md) |
| `OnBannerWarning: TIdFTPBannerEvent` | [TIdFTPBannerEvent](./TIdFTPBannerEvent.md) |
| `OnBeforeGet: TNotifyEvent` | `TNotifyEvent` |
| `OnBeforePut: TIdFtpAfterGet` | [TIdFtpAfterGet](./TIdFtpAfterGet.md) |
| `OnAfterClientLogin: TOnAfterClientLogin` | `TOnAfterClientLogin` |
| `OnCreateFTPList: TIdCreateFTPList` | [TIdCreateFTPList](./TIdCreateFTPList.md) |
| `OnAfterGet: TIdFtpAfterGet` | [TIdFtpAfterGet](./TIdFtpAfterGet.md) |
| `OnAfterPut: TNotifyEvent` | `TNotifyEvent` |
| `OnNeedAccount: TIdNeedAccountEvent` | [TIdNeedAccountEvent](./TIdNeedAccountEvent.md) |
| `OnCustomFTPProxy: TNotifyEvent` | `TNotifyEvent` |
| `OnDataChannelCreate: TIdOnDataChannelCreate` | [TIdOnDataChannelCreate](./TIdOnDataChannelCreate.md) |
| `OnDataChannelDestroy: TIdOnDataChannelDestroy` | [TIdOnDataChannelDestroy](./TIdOnDataChannelDestroy.md) |
| `OnRetrievedDir: TNotifyEvent` | `TNotifyEvent` |
| `OnDirParseStart: TNotifyEvent` | `TNotifyEvent` |
| `OnDirParseEnd: TNotifyEvent` | `TNotifyEvent` |
| `OnTLSHandShakeFailed: TIdOnTLSNegotiationFailure` | [TIdOnTLSNegotiationFailure](./TIdOnTLSNegotiationFailure.md) |
| `OnTLSNegCmdFailed: TIdOnTLSNegotiationFailure` | [TIdOnTLSNegotiationFailure](./TIdOnTLSNegotiationFailure.md) |
| `OnBeforeBind: TNotifyEvent` | `TNotifyEvent` |
| `OnAfterBind: TNotifyEvent` | `TNotifyEvent` |
| `OnSocketAllocated: TNotifyEvent` | `TNotifyEvent` |
| `OnConnected: TNotifyEvent` | `TNotifyEvent` |
| `OnDisconnected: TNotifyEvent` | `TNotifyEvent` |
| `OnWork: TWorkEvent` | [TWorkEvent](./TWorkEvent.md) |
| `OnWorkBegin: TWorkBeginEvent` | [TWorkBeginEvent](./TWorkBeginEvent.md) |
| `OnWorkEnd: TWorkEndEvent` | [TWorkEndEvent](./TWorkEndEvent.md) |
| `OnStatus: TIdStatusEvent` | [TIdStatusEvent](./TIdStatusEvent.md) |

## Methods

```pascal
procedure GetInternalResponse(AEncoding: IIdTextEncoding = nil);
function CheckResponse(const AResponse: Int16; const AAllowedResponses: array of Int16): Int16;
function IsExtSupported(const ACmd : String):Boolean;
procedure ExtractFeatFacts(const ACmd : String; AResults : TStrings);
function GetLoginPassword : String;
function GetLoginPassword(const APrompt : String) : String;
procedure Abort;
procedure Allocate(AAllocateBytes: Integer);
procedure ChangeDir(const ADirName: string);
procedure ChangeDirUp;
procedure Connect;
procedure Delete(const AFilename: string);
procedure FileStructure(AStructure: TIdFTPDataStructure);
procedure Get(const ASourceFile: string; ADest: TStream; AResume: Boolean = false);
procedure Get(const ASourceFile, ADestFile: string; const ACanOverwrite: boolean = false; AResume: Boolean = false);
procedure Help(AHelpContents: TStrings; ACommand: String = '');
procedure KillDataChannel;
procedure List;
procedure List(const ASpecifier: string; ADetails: Boolean = True);
procedure List(ADest: TStrings; const ASpecifier: string = ''; ADetails: Boolean = True);
procedure ExtListDir(ADest: TStrings = nil; const ADirectory: string = '');
procedure ExtListItem(ADest: TStrings; AFList : TIdFTPListItems; const AItem: string='');
procedure ExtListItem(ADest: TStrings; const AItem: string = '');
procedure ExtListItem(AFList : TIdFTPListItems; const AItem : String= '');
function FileDate(const AFileName : String; const AsGMT : Boolean = False): TDateTime;
procedure Login;
procedure MakeDir(const ADirName: string);
procedure Noop;
procedure SetCmdOpt(const ACMD, AOptions : String);
procedure Put(const ASource: TStream; const ADestFile: string; const AAppend: Boolean = False; const AStartPos: TIdStreamSize = -1);
procedure Put(const ASourceFile: string; const ADestFile: string = ''; const AAppend: Boolean = False; const AStartPos: TIdStreamSize = -1);
procedure StoreUnique(const ASource: TStream; const AStartPos: TIdStreamSize = -1);
procedure StoreUnique(const ASourceFile: string; const AStartPos: TIdStreamSize = -1);
procedure SiteToSiteUpload(const AToSite : TIdFTP; const ASourceFile : String; const ADestFile : String = '');
procedure SiteToSiteDownload(const AFromSite: TIdFTP; const ASourceFile : String; const ADestFile : String = '');
procedure DisconnectNotifyPeer;
procedure Quit;
function Quote(const ACommand: String): Int16;
procedure RemoveDir(const ADirName: string);
procedure Rename(const ASourceFile, ADestFile: string);
function ResumeSupported: Boolean;
function RetrieveCurrentDir: string;
procedure Site(const ACommand: string);
function Size(const AFileName: String): Int64;
procedure Status(AStatusList: TStrings);
procedure StructureMount(APath: String);
procedure TransferMode(ATransferMode: TIdFTPTransferMode);
procedure ReInitialize(ADelay: UInt32 = 10);
procedure SetLang(const ALangTag : String);
function CRC(const AFIleName : String; const AStartPoint : Int64 = 0; const AEndPoint : Int64=0) : Int64;
function VerifyFile(ALocalFile : TStream; const ARemoteFile : String; const AStartPoint : TIdStreamSize = 0; const AByteCount : TIdStreamSize = 0) : Boolean;
function VerifyFile(const ALocalFile, ARemoteFile : String; const AStartPoint : TIdStreamSize = 0; const AByteCount : TIdStreamSize = 0) : Boolean;
procedure CombineFiles(const ATargetFile : String; AFileParts : TStrings);
procedure SetModTime(const AFileName: String; const ALocalTime: TDateTime);
procedure SetModTimeGMT(const AFileName : String; const AGMTTime: TDateTime);
function IsServerMDTZAndListTForm : Boolean;
procedure Connect(const AHost: string);
procedure Connect(const AHost: string; const APort: TIdPort);
function ConnectAndGetAll: string;
procedure CreateIOHandler(ABaseType: TIdIOHandlerClass = nil);
procedure CheckForGracefulDisconnect(ARaiseExceptionIfDisconnected: Boolean = True);
function CheckResponse(const AResponse, AAllowedResponse: string): string;
function Connected: Boolean;
procedure Disconnect;
procedure Disconnect(ANotifyPeer: Boolean);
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

