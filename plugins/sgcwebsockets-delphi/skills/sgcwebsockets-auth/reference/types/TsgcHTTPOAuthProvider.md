# TsgcHTTPOAuthProvider

kind: class
unit: sgcHTTP_OAuth_Server

## Properties

| Delphi | Type |
| --- | --- |
| `ProviderName: string` | `string` |
| `AuthorizeURL: string` | `string` |
| `CallbackQuery: string (read-only)` | `string` |
| `TokenURL: string` | `string` |
| `Scope: string` | `string` |
| `ClientId: string` | `string` |
| `ClientSecret: string` | `string` |
| `URL: string` | `string` |
| `CallbackURL: string` | `string` |
| `ID: String` | `String` |
| `Order: Int64` | `Int64` |

## Methods

```pascal
function GetClient(const aName: string; aCreateIfNotExists: Boolean = False): TObject;
function DeleteProviderClient(const aName: string): Boolean;
```

