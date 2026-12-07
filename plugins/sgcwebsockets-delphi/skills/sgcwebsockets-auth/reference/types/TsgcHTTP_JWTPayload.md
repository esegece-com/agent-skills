# TsgcHTTP_JWTPayload

kind: class
unit: sgcHTTP_JWT_Classes

## Properties

| Delphi | Type |
| --- | --- |
| `aud: string` | `string` |
| `exp: Int64` | `Int64` |
| `iat: Int64` | `Int64` |
| `nbf: Int64` | `Int64` |
| `iss: string` | `string` |
| `jti: string` | `string` |
| `sub: string` | `string` |
| `JSONText: string (read-only)` | `string` |

## Methods

```pascal
procedure Assign(aSource: TPersistent);
procedure ClearKeyValues;
procedure AddKeyValue(const aKey, aValue: string);
procedure AddKeyValue(const aKey: string; aValue: Boolean);
```

