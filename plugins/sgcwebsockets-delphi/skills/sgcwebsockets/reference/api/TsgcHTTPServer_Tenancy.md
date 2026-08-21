# TsgcHTTPServer_Tenancy

unit: sgcHTTP_REST_Server_Tenancy
Edition: Standard

Add `sgcHTTP_REST_Server_Tenancy` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `ClaimName: string` | `string` | `__property UnicodeString ClaimName;` |
| `DefaultTenant: string` | `string` | `__property UnicodeString DefaultTenant;` |
| `HeaderName: string` | `string` | `__property UnicodeString HeaderName;` |
| `HostSuffix: string` | `string` | `__property UnicodeString HostSuffix;` |
| `PathSegmentIndex: Integer` | `Integer` | `__property int PathSegmentIndex;` |
| `Resolution: TsgcHTTPTenantResolution` | [TsgcHTTPTenantResolution](../types/TsgcHTTPTenantResolution.md) | `__property TsgcHTTPTenantResolution * Resolution;` |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnResolveTenant: TsgcHTTPTenantOnResolveTenant` | [TsgcHTTPTenantOnResolveTenant](../types/TsgcHTTPTenantOnResolveTenant.md) | `__property TsgcHTTPTenantOnResolveTenant * OnResolveTenant;` |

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

