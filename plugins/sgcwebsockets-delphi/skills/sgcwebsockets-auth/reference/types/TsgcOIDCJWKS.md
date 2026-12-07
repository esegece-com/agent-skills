# TsgcOIDCJWKS

kind: class
unit: sgcAuth_OIDC_Client

## Properties

| Delphi | Type |
| --- | --- |
| `Count: Integer (read-only)` | `Integer` |
| `JWKSURL: string` | `string` |
| `RefetchInterval: Integer` | `Integer` |
| `TLSOptions: TsgcHTTPTLS_Options` | [TsgcHTTPTLS_Options](./TsgcHTTPTLS_Options.md) |

## Methods

```pascal
procedure Clear;
function LoadFromJSON(const aJSON: string): Integer;
function FetchFromURL(const aURL: string = ''): Integer;
function FindKey(const aKid, aAlg: string; out aPEM: string): Boolean;
function GetKeyPEM(const aKid, aAlg: string; out aPEM: string; out aError: string): Boolean;
```

