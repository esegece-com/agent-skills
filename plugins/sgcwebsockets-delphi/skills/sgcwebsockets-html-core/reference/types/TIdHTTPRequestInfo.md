# TIdHTTPRequestInfo

kind: class
unit: sgcIdCustomHTTPServer

## Properties

| Delphi | Type |
| --- | --- |
| `Session: TIdHTTPSession (read-only)` | [TIdHTTPSession](./TIdHTTPSession.md) |
| `AuthExists: Boolean (read-only)` | `Boolean` |
| `AuthType: string (read-only)` | `string` |
| `AuthPassword: string (read-only)` | `string` |
| `AuthUsername: string (read-only)` | `string` |
| `Command: string (read-only)` | `string` |
| `CommandType: THTTPCommandType (read-only)` | [THTTPCommandType](./THTTPCommandType.md) |
| `Cookies: TIdCookies (read-only)` | [TIdCookies](./TIdCookies.md) |
| `Document: string` | `string` |
| `URI: string (read-only)` | `string` |
| `Params: TStrings (read-only)` | `TStrings` |
| `PostStream: TStream` | `TStream` |
| `RawHTTPCommand: string (read-only)` | `string` |
| `RemoteIP: String (read-only)` | `String` |
| `UnparsedParams: string` | `string` |
| `FormParams: string` | `string` |
| `QueryParams: string` | `string` |
| `Version: string (read-only)` | `string` |
| `VersionMajor: Integer (read-only)` | `Integer` |
| `VersionMinor: Integer (read-only)` | `Integer` |
| `Authentication: TIdAuthentication` | [TIdAuthentication](./TIdAuthentication.md) |
| `Accept: String` | `String` |
| `AcceptCharSet: String` | `String` |
| `AcceptEncoding: String` | `String` |
| `AcceptLanguage: String` | `String` |
| `BasicAuthentication: boolean` | `boolean` |
| `Host: String` | `String` |
| `From: String` | `String` |
| `Password: String` | `String` |
| `Referer: String` | `String` |
| `UserAgent: String` | `String` |
| `Username: String` | `String` |
| `ProxyConnection: String` | `String` |
| `Range: String` | `String` |
| `Ranges: TIdEntityRanges` | [TIdEntityRanges](./TIdEntityRanges.md) |
| `MethodOverride: String` | `String` |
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
function IsVersionAtLeast(const AMajor, AMinor: Integer): Boolean;
procedure Clear;
procedure AfterConstruction;
```

