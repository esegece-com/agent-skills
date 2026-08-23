# TsgcHTTPServer_Tenancy

unit: sgcHTTP_REST_Server_Tenancy
Edition: Standard

Add `sgcHTTP_REST_Server_Tenancy` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `ClaimName: string` | `string` | `__property UnicodeString ClaimName;` | Name of the claim read from the bearer JWT payload when Resolution is trJWTClaim. |
| `DefaultTenant: string` | `string` | `__property UnicodeString DefaultTenant;` | Tenant returned when the configured resolution yields nothing. |
| `HeaderName: string` | `string` | `__property UnicodeString HeaderName;` | Name of the request header read when Resolution is trHeader. |
| `HostSuffix: string` | `string` | `__property UnicodeString HostSuffix;` | Part of the host name that is not the tenant, removed from the right of the host when Resolution is trHost. |
| `PathSegmentIndex: Integer` | `Integer` | `__property int PathSegmentIndex;` | Zero based index of the path segment that holds the tenant when Resolution is trPath. |
| `Resolution: TsgcHTTPTenantResolution` | [TsgcHTTPTenantResolution](../types/TsgcHTTPTenantResolution.md) | `__property TsgcHTTPTenantResolution * Resolution;` | Selects how the tenant of every request is resolved: from the host name, the request path, a request header or a JWT claim. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnResolveTenant: TsgcHTTPTenantOnResolveTenant` | [TsgcHTTPTenantOnResolveTenant](../types/TsgcHTTPTenantOnResolveTenant.md) | `__property TsgcHTTPTenantOnResolveTenant * OnResolveTenant;` | Fires after the built-in resolution has run so the application can replace the resolved tenant with its own value. |

## Methods

Delphi

```pascal
function ResolveTenant(const aHost, aPath, aHeaderValue, aJWTPayload: string): string;
function Enabled: Boolean;
```

C++Builder

```cpp
UnicodeString __fastcall ResolveTenant(const UnicodeString aHost, const UnicodeString aPath, const UnicodeString aHeaderValue, const UnicodeString aJWTPayload);
bool __fastcall Enabled();
```

| Methods | Description |
| --- | --- |
| `ResolveTenant` | Returns the tenant of a request from its host name, path, header value and bearer JWT payload. |
| `Enabled` | Returns True when the resolver has something to do, that is when Resolution is not trNone. |

