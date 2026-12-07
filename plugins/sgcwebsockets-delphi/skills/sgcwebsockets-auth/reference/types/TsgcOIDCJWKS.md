# TsgcOIDCJWKS

kind: class
unit: sgcAuth_OIDC_Client

## Overview

Thread safe cache of the signing keys (JWKS) of an OpenID Connect issuer.

Thread safe cache of the public signing keys of an OpenID Connect issuer (JSON Web Key Set, RFC 7517). It is used by TsgcHTTP_OIDC_Client (property **JWKS**) and by the function sgcOIDC_ValidateIDToken. The class is declared in the unit `sgcAuth_OIDC_Client` and is available in sgcWebSockets Enterprise and in the sgcAuth pack.

RSA keys (2048 bits or more) and EC keys on the P-256 and P-384 curves are loaded. Keys whose `use` is not `sig`, symmetric keys and other key types are ignored. When a token arrives with a `kid` that is not in the cache, the key set is downloaded again, so the cache follows the key rotation of the provider without a restart.

**Properties**

| Name | Type | Description |
| --- | --- | --- |
| `JWKSURL` | `string` | URL of the JSON Web Key Set. Set by **TsgcHTTP_OIDC_Client.Discover** or by the application. It must use https (http only for loopback addresses). |
| `RefetchInterval` | `Integer` | Minimum time in seconds between two downloads caused by an unknown `kid`. Default 60. A negative value downloads the keys only once. |
| `TLSOptions` | `TsgcHTTPTLS_Options` | TLS settings of the download, for example the OpenSSL version. It is a reference, the object is not owned by the cache. Nil uses the defaults of the HTTP client, which verify the server certificate; set **RootCertFile** to a PEM CA bundle, or use SChannel on Windows, see TLS and certificate verification. |
| `Count` | `Integer` | Number of usable keys in the cache. Read only. |

**Methods**

| Declaration | Description |
| --- | --- |
| `function FetchFromURL(const aURL: string = ''): Integer;` | Downloads the key set from `aURL` (which becomes the new **JWKSURL**) or from **JWKSURL**, replaces the cached keys and returns their number. The server certificate is verified by default, raises an exception when the download fails, the certificate cannot be verified, or the document has no `keys` array. |
| `function LoadFromJSON(const aJSON: string): Integer;` | Replaces the cached keys with the keys of a JWKS document and returns their number. |
| `function FindKey(const aKid, aAlg: string; out aPEM: string): Boolean;` | Looks for a cached key that matches the `kid` and the algorithm and returns it as a PEM public key. It never downloads. |
| `function GetKeyPEM(const aKid, aAlg: string; out aPEM: string; out aError: string): Boolean;` | Like **FindKey**, but downloads the key set again when the `kid` is unknown (respecting **RefetchInterval**) and returns the reason in `aError` when no key matches. |
| `procedure Clear;` | Removes every key, the next validation downloads the key set again. |

#### Example

```pascal
// ... one shared instance per issuer, created at startup
FJWKS := TsgcOIDCJWKS.Create;
FJWKS.JWKSURL := 'https://www.googleapis.com/oauth2/v3/certs';
FJWKS.RefetchInterval := 300;

// ... any thread: keys are downloaded on first use and on key rotation
if sgcOIDC_ValidateIDToken(vToken, FJWKS, 'https://accounts.google.com',
  'your-client-id', '', vClaims, vError) then
  ...

// ... or load a key set you already have
FJWKS.LoadFromJSON(vJWKSDocument);
```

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

