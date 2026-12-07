# TIdURI

kind: class
unit: sgcIdURI

## Properties

| Delphi | Type |
| --- | --- |
| `Bookmark: string` | `string` |
| `Document: string` | `string` |
| `Host: string` | `string` |
| `Password: string` | `string` |
| `Path: string` | `string` |
| `Params: string` | `string` |
| `Port: string` | `string` |
| `Protocol: string` | `string` |
| `URI: string` | `string` |
| `Username: string` | `string` |
| `IPVersion: TIdIPVersion` | [TIdIPVersion](./TIdIPVersion.md) |

## Methods

```pascal
function GetFullURI(const AOptionalFields: TIdURIOptionalFieldsSet = [ofAuthInfo, ofBookmark]): String;
function GetPathAndParams: String;
class procedure NormalizePath(var APath: string);
class function URLDecode(ASrc: string; AByteEncoding: IIdTextEncoding = nil ; ADestEncoding: IIdTextEncoding = nil ): string;
class function URLEncode(const ASrc: string; AByteEncoding: IIdTextEncoding = nil ; ASrcEncoding: IIdTextEncoding = nil ): string;
class function ParamsEncode(const ASrc: string; AByteEncoding: IIdTextEncoding = nil ; ASrcEncoding: IIdTextEncoding = nil ): string;
class function PathEncode(const ASrc: string; AByteEncoding: IIdTextEncoding = nil ; ASrcEncoding: IIdTextEncoding = nil ): string;
```

