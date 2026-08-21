# TsgcHTTPServer_Tenancy

kind: class
unit: sgcHTTP_REST_Server_Tenancy

## Properties

| Delphi | Type |
| --- | --- |
| `ClaimName: string` | `string` |
| `DefaultTenant: string` | `string` |
| `HeaderName: string` | `string` |
| `HostSuffix: string` | `string` |
| `PathSegmentIndex: Integer` | `Integer` |
| `Resolution: TsgcHTTPTenantResolution` | [TsgcHTTPTenantResolution](./TsgcHTTPTenantResolution.md) |
| `Version: String (read-only)` | `String` |

## Events

| Delphi | Type |
| --- | --- |
| `OnResolveTenant: TsgcHTTPTenantOnResolveTenant` | [TsgcHTTPTenantOnResolveTenant](./TsgcHTTPTenantOnResolveTenant.md) |

## Methods

```pascal
function ResolveTenant(const aHost, aPath, aHeaderValue, aJWTPayload: string): string;
function Enabled: Boolean;
```

