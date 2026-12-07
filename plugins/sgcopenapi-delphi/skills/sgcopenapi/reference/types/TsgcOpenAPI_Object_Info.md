# TsgcOpenAPI_Object_Info

kind: class
unit: sgcOpenAPI_Classes

## Properties

| Delphi | Type |
| --- | --- |
| `Title: string` | `string` |
| `Summary: string` | `string` |
| `Description: string` | `string` |
| `TermsOfService: string` | `string` |
| `Contact: TsgcOpenAPI_Object_Contact` | [TsgcOpenAPI_Object_Contact](./TsgcOpenAPI_Object_Contact.md) |
| `License: TsgcOpenAPI_Object_License` | [TsgcOpenAPI_Object_License](./TsgcOpenAPI_Object_License.md) |
| `Version: string` | `string` |
| `Initialized: Boolean` | `Boolean` |
| `_Ref: string` | `string` |
| `Extensions: TStringList (read-only)` | `TStringList` |

## Methods

```pascal
function Clone: TsgcOpenAPI_Object;
procedure Read(const aObject: TJSONObject);
```

