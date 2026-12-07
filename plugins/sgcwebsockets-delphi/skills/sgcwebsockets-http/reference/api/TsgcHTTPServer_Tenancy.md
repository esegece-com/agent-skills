# TsgcHTTPServer_Tenancy

unit: sgcHTTP_REST_Server_Tenancy
Edition: Professional

Add `sgcHTTP_REST_Server_Tenancy` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

Multi-tenancy resolver component — maps the host name, the request path, a request header or a JWT claim of every request to a tenant name.

TsgcHTTPServer_Tenancy is a pure tenant resolver: it knows nothing about Indy, sockets or the server, it only maps the four inputs of a request (the host name, the request path, the value of a request header and the payload of the bearer JWT) to a tenant name. Multi-tenancy means that a single server process serves several customers, the tenants, which share the same endpoints but never the same data. The component answers one question only, which tenant does this request belong to, and leaves the routing, the data isolation and the validation to the application.

Attach the component to the Tenancy property of a TsgcHTTPRESTServer and the server resolves the tenant of every request before any user code runs. The wiring is a single line:

oRESTServer.Tenancy := oTenancy;

The resolved value is then read back from the read-only Tenant property of the server. Tenant is thread local, so every request thread sees its own value, and it is valid inside OnBeforeCommand, OnCommandGet and OnCommandOther.

Resolution returns immediately when Resolution is trNone, so an unused Tenancy costs a single pointer test per request. These are the five resolution modes:

| Mode | Source | Configured with |
| --- | --- | --- |
| `trNone` | Resolution is off, the server request path is untouched. | — |
| `trHost` | From the host name. | HostSuffix |
| `trPath` | From the request path. | PathSegmentIndex |
| `trHeader` | From a request header. | HeaderName |
| `trJWTClaim` | From a claim of the bearer JWT payload. | ClaimName |

Follow the steps below to configure this component:

**1.** Drop a TsgcHTTPServer_Tenancy component in the form.

**2.** Set Resolution to the mode you need. The default is trNone, which is a hard off switch: no built-in resolution, no event and no default tenant, so an attached component changes nothing at all.

**3.** Configure the property that belongs to the selected mode: HostSuffix for trHost, PathSegmentIndex for trPath, HeaderName for trHeader (default `X-Tenant-Id`) or ClaimName for trJWTClaim (default `tenant`).

**4.** Optionally set DefaultTenant, which is returned when the configured resolution yields nothing, and handle OnResolveTenant when you want to override the built-in resolution with your own rule.

**5.** Assign the component to the Tenancy property of a TsgcHTTPRESTServer and read the resolved value from the server Tenant property inside OnBeforeCommand, OnCommandGet or OnCommandOther.

With trHost and HostSuffix `.example.com`, a request to `acme.example.com` resolves to `acme`. With trPath and PathSegmentIndex `0`, a request to `/acme/api/orders` resolves to `acme`.

* The resolved value comes from the request and is therefore attacker controlled. Never use it directly as a file name, a directory or an SQL identifier without validating it against the list of tenants the application knows.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `ClaimName: string` | `string` | `__property UnicodeString ClaimName;` | Name of the claim read from the bearer JWT payload when Resolution is trJWTClaim. |
| `DefaultTenant: string` | `string` | `__property UnicodeString DefaultTenant;` | Tenant returned when the configured resolution yields nothing. |
| `HeaderName: string` | `string` | `__property UnicodeString HeaderName;` | Name of the request header read when Resolution is trHeader. |
| `HostSuffix: string` | `string` | `__property UnicodeString HostSuffix;` | Part of the host name that is not the tenant, removed from the right of the host when Resolution is trHost. |
| `PathSegmentIndex: Integer` | `Integer` | `__property int PathSegmentIndex;` | Zero based index of the path segment that holds the tenant when Resolution is trPath. |
| `Resolution: TsgcHTTPTenantResolution` | [TsgcHTTPTenantResolution](../types/TsgcHTTPTenantResolution.md) | `__property TsgcHTTPTenantResolution Resolution;` | Selects how the tenant of every request is resolved: from the host name, the request path, a request header or a JWT claim. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnResolveTenant: TsgcHTTPTenantOnResolveTenant` | [TsgcHTTPTenantOnResolveTenant](../types/TsgcHTTPTenantOnResolveTenant.md) | `__property TsgcHTTPTenantOnResolveTenant OnResolveTenant;` | Fires after the built-in resolution has run so the application can replace the resolved tenant with its own value. |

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

## Method details

### ResolveTenant

Returns the tenant of a request from its host name, path, header value and bearer JWT payload.

```pascal
function ResolveTenant(const aHost, aPath, aHeaderValue, aJWTPayload: string): string;
```

```cpp
UnicodeString __fastcall ResolveTenant(const UnicodeString aHost, const UnicodeString aPath, const UnicodeString aHeaderValue, const UnicodeString aJWTPayload);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aHost` | `const string` | Host name of the request. A port and an IPv6 bracket are handled, so the raw Host header can be passed as it is. Read when Resolution is `trHost`. |
| `aPath` | `const string` | Decoded request path, for example `/acme/api/orders`. Read when Resolution is `trPath`. |
| `aHeaderValue` | `const string` | Value of the request header named by HeaderName. Read when Resolution is `trHeader`. |
| `aJWTPayload` | `const string` | Decoded JSON payload of the bearer token. Read when Resolution is `trJWTClaim`, which looks up the claim named by ClaimName. |

**Returns:** The tenant of the request, DefaultTenant when the configured resolution yields nothing, and always an empty string when Resolution is `trNone`

**Remarks**

`ResolveTenant` is the whole component in one call: it selects the source that matches `Resolution`, extracts the tenant from it, raises OnResolveTenant so the application can replace the value, and finally falls back to `DefaultTenant` when the result is still empty. It has no dependency on Indy, on sockets or on the server, which makes it easy to unit test with plain strings.

You normally do not call it yourself. Assign the component to the Tenancy property of a TsgcHTTPRESTServer and the server calls `ResolveTenant` once per request, before any user code runs, storing the result in its read-only Tenant property. Tenant is thread local and valid inside OnBeforeCommand, OnCommandGet and OnCommandOther. The method is `virtual`, so a descendant can override it to implement a resolution rule that none of the five modes covers.

**Example**

```pascal
oTenancy := TsgcHTTPServer_Tenancy.Create(nil);
try
  oTenancy.Resolution := trPath;
  oTenancy.PathSegmentIndex := 0;
  // ... shows 'acme'
  ShowMessage(oTenancy.ResolveTenant('', '/acme/api/orders', '', ''));
finally
  oTenancy.Free;
end;
```

```cpp
TsgcHTTPServer_Tenancy *oTenancy = new TsgcHTTPServer_Tenancy(NULL);
try
{
  oTenancy->Resolution = trPath;
  oTenancy->PathSegmentIndex = 0;
  // shows "acme"
  ShowMessage(oTenancy->ResolveTenant("", "/acme/api/orders", "", ""));
}
__finally
{
  delete oTenancy;
}
```

### Enabled

Returns True when the resolver has something to do, that is when Resolution is not trNone.

```pascal
function Enabled: Boolean;
```

```cpp
bool __fastcall Enabled();
```

**Returns:** `True` when Resolution is not `trNone`, `False` otherwise

**Remarks**

On this component `Enabled` is a **public function, not a property**: it is never published, it does not appear in the Object Inspector and it cannot be assigned. It is a read-only test whose result is simply `Resolution <> trNone`, so the only way to enable or disable the resolver is to set Resolution.

The server calls `Enabled` first, before it collects the host, the path, the header value and the JWT payload of the request, so an attached but unconfigured component costs a single pointer test per request and nothing else. Call it from your own code when you need to know whether tenant resolution is active, for example to decide whether an endpoint has to be scoped to a tenant.

**Example**

```pascal
oTenancy := TsgcHTTPServer_Tenancy.Create(nil);
oTenancy.Resolution := trHeader;
if oTenancy.Enabled then
  oServer.Tenancy := oTenancy;
```

```cpp
oTenancy = new TsgcHTTPServer_Tenancy(this);
oTenancy->Resolution = trHeader;
if (oTenancy->Enabled())
  oServer->Tenancy = oTenancy;
```

