# TIdHTTPResponseInfo

kind: class
unit: sgcIdCustomHTTPServer

## Properties

| Delphi | Type |
| --- | --- |
| `AuthRealm: string` | `string` |
| `CloseConnection: Boolean` | `Boolean` |
| `ContentStream: TStream` | `TStream` |
| `ContentText: string` | `string` |
| `Cookies: TIdCookies` | [TIdCookies](./TIdCookies.md) |
| `FreeContentStream: Boolean` | `Boolean` |
| `HeaderHasBeenWritten: Boolean` | `Boolean` |
| `ResponseNo: Integer` | `Integer` |
| `ResponseText: String` | `String` |
| `HTTPServer: TIdCustomHTTPServer (read-only)` | [TIdCustomHTTPServer](./TIdCustomHTTPServer.md) |
| `ServerSoftware: string` | `string` |
| `Session: TIdHTTPSession (read-only)` | [TIdHTTPSession](./TIdHTTPSession.md) |
| `AcceptPatch: string` | `string` |
| `AcceptRanges: string` | `string` |
| `Location: string` | `string` |
| `ProxyConnection: string` | `string` |
| `ProxyAuthenticate: TIdHeaderList` | [TIdHeaderList](./TIdHeaderList.md) |
| `Server: string` | `string` |
| `WWWAuthenticate: TIdHeaderList` | [TIdHeaderList](./TIdHeaderList.md) |
| `OwnerComponent: TComponent (read-only)` | `TComponent` |
| `HasContentLength: Boolean (read-only)` | `Boolean` |
| `HasContentRange: Boolean (read-only)` | `Boolean` |
| `HasContentRangeInstance: Boolean (read-only)` | `Boolean` |
| `RawHeaders: TIdHeaderList (read-only)` | [TIdHeaderList](./TIdHeaderList.md) |
| `CacheControl: String` | `String` |
| `CharSet: String` | `String` |
| `Connection: string` | `string` |
| `ContentDisposition: string` | `string` |
| `ContentEncoding: string` | `string` |
| `ContentLanguage: string` | `string` |
| `ContentLength: Int64` | `Int64` |
| `ContentRangeEnd: Int64` | `Int64` |
| `ContentRangeStart: Int64` | `Int64` |
| `ContentRangeInstanceLength: Int64` | `Int64` |
| `ContentRangeUnits: String` | `String` |
| `ContentType: string` | `string` |
| `ContentVersion: string` | `string` |
| `CustomHeaders: TIdHeaderList` | [TIdHeaderList](./TIdHeaderList.md) |
| `Date: TDateTime` | `TDateTime` |
| `ETag: string` | `string` |
| `Expires: TDateTime` | `TDateTime` |
| `LastModified: TDateTime` | `TDateTime` |
| `Pragma: string` | `string` |
| `TransferEncoding: string` | `string` |

## Methods

```pascal
function GetServer: string;
procedure SetServer(const Value: string);
procedure CloseSession;
procedure Redirect(const AURL: string);
procedure WriteHeader;
procedure WriteContent;
function ServeFile(AContext: TIdContext; const AFile: String): Int64;
function SmartServeFile(AContext: TIdContext; ARequestInfo: TIdHTTPRequestInfo; const AFile: String): Int64;
procedure Clear;
procedure AfterConstruction;
```

