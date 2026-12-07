# TsgcHTTPServer_Tenancy

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcHTTP_REST_Server_Tenancy

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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

| Property | Type | Description |
| --- | --- | --- |
| `string ClaimName { get; set; }` | `string` | Name of the claim read from the bearer JWT payload when Resolution is trJWTClaim. |
| `string DefaultTenant { get; set; }` | `string` | Tenant returned when the configured resolution yields nothing. |
| `string HeaderName { get; set; }` | `string` | Name of the request header read when Resolution is trHeader. |
| `string HostSuffix { get; set; }` | `string` | Part of the host name that is not the tenant, removed from the right of the host when Resolution is trHost. |
| `string LastError { get; }` | `string` | |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `int PathSegmentIndex { get; set; }` | `int` | Zero based index of the path segment that holds the tenant when Resolution is trPath. |
| `bool QueueMessages { get; set; }` | `bool` | |
| `TsgcHTTPTenantResolution Resolution { get; set; }` | [TsgcHTTPTenantResolution](../types/TsgcHTTPTenantResolution.md) | Selects how the tenant of every request is resolved: from the host name, the request path, a request header or a JWT claim. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnResolveTenant` | [TsgcHTTPTenantOnResolveTenant](../types/TsgcHTTPTenantOnResolveTenant.md) | Fires after the built-in resolution has run so the application can replace the resolved tenant with its own value. |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Dispose()` | `void` | |
| `bool Enabled()` | `bool` | Returns True when the resolver has something to do, that is when Resolution is not trNone. |
| `void QueueClear()` | `void` | |
| `string ResolveTenant(string aHost, string aPath, string aHeaderValue, string aJWTPayload)` | `string` | Returns the tenant of a request from its host name, path, header value and bearer JWT payload. |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |

## Method details

### Enabled

Returns True when the resolver has something to do, that is when Resolution is not trNone.

```csharp
bool Enabled();
```

**Returns:** `True` when Resolution is not `trNone`, `False` otherwise (`bool`)

**Remarks**

On this component `Enabled` is a **public function, not a property**: it is never published, it does not appear in the Object Inspector and it cannot be assigned. It is a read-only test whose result is simply `Resolution <> trNone`, so the only way to enable or disable the resolver is to set Resolution.

The server calls `Enabled` first, before it collects the host, the path, the header value and the JWT payload of the request, so an attached but unconfigured component costs a single pointer test per request and nothing else. Call it from your own code when you need to know whether tenant resolution is active, for example to decide whether an endpoint has to be scoped to a tenant.

**Example**

```csharp
oTenancy = new TsgcHTTPServer_Tenancy();
oTenancy.Resolution = TsgcHTTPTenantResolution.trHeader;
if (oTenancy.Enabled())
  oServer.Tenancy = oTenancy;
```

### ResolveTenant

Returns the tenant of a request from its host name, path, header value and bearer JWT payload.

```csharp
string ResolveTenant(string aHost, string aPath, string aHeaderValue, string aJWTPayload);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aHost` | `string` | Host name of the request. A port and an IPv6 bracket are handled, so the raw Host header can be passed as it is. Read when Resolution is `trHost`. |
| `aPath` | `string` | Decoded request path, for example `/acme/api/orders`. Read when Resolution is `trPath`. |
| `aHeaderValue` | `string` | Value of the request header named by HeaderName. Read when Resolution is `trHeader`. |
| `aJWTPayload` | `string` | Decoded JSON payload of the bearer token. Read when Resolution is `trJWTClaim`, which looks up the claim named by ClaimName. |

**Returns:** The tenant of the request, DefaultTenant when the configured resolution yields nothing, and always an empty string when Resolution is `trNone` (`string`)

**Remarks**

`ResolveTenant` is the whole component in one call: it selects the source that matches `Resolution`, extracts the tenant from it, raises OnResolveTenant so the application can replace the value, and finally falls back to `DefaultTenant` when the result is still empty. It has no dependency on Indy, on sockets or on the server, which makes it easy to unit test with plain strings.

You normally do not call it yourself. Assign the component to the Tenancy property of a TsgcHTTPRESTServer and the server calls `ResolveTenant` once per request, before any user code runs, storing the result in its read-only Tenant property. Tenant is thread local and valid inside OnBeforeCommand, OnCommandGet and OnCommandOther. The method is `virtual`, so a descendant can override it to implement a resolution rule that none of the five modes covers.

**Example**

```csharp
TsgcHTTPServer_Tenancy oTenancy = new TsgcHTTPServer_Tenancy();
oTenancy.Resolution = TsgcHTTPTenantResolution.trPath;
oTenancy.PathSegmentIndex = 0;
// shows "acme"
Console.WriteLine(oTenancy.ResolveTenant("", "/acme/api/orders", "", ""));
```

