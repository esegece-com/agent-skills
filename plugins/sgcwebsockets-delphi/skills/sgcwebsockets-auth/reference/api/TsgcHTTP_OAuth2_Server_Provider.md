# TsgcHTTP_OAuth2_Server_Provider

unit: sgcHTTP
Edition: Standard

Add `sgcHTTP` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OAuth2Options` |  | `__property OAuth2Options;` | Resource-server configuration: outbound HTTP client tuning, server-side cookie store and list of private endpoints that require a valid Bearer token. |
| `Version` |  | `__property Version;` | Read-only string exposing the sgcWebSockets library version. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnOAuth2BeforeRequest: TsgcHTTPOAuth2BeforeRequestEvent` | [TsgcHTTPOAuth2BeforeRequestEvent](../types/TsgcHTTPOAuth2BeforeRequestEvent.md) | `__property TsgcHTTPOAuth2BeforeRequestEvent OnOAuth2BeforeRequest;` | Fires before the Resource Server processes any inbound HTTP request; lets the application inspect, rewrite or cancel the request before Bearer-token validation runs. |
| `OnOAuth2ProviderTokenValid: TsgcHTTPOAuth2ProviderTokenValidEvent` | [TsgcHTTPOAuth2ProviderTokenValidEvent](../types/TsgcHTTPOAuth2ProviderTokenValidEvent.md) | `__property TsgcHTTPOAuth2ProviderTokenValidEvent OnOAuth2ProviderTokenValid;` | Fires after the Resource Server successfully validates an inbound Bearer token, giving the application a chance to inspect the token and customize the response. |
| `OnOAuth2ProviderTokenUnknown: TsgcHTTPOAuth2ProviderTokenUnknownEvent` | [TsgcHTTPOAuth2ProviderTokenUnknownEvent](../types/TsgcHTTPOAuth2ProviderTokenUnknownEvent.md) | `__property TsgcHTTPOAuth2ProviderTokenUnknownEvent OnOAuth2ProviderTokenUnknown;` | Fires after Bearer-token validation fails (missing, unknown or expired token), giving the application a chance to shape the 401 response sent back to the client. |
| `OnOAuth2IsPrivateEndpoint: TsgcHTTPOAuth2IsPrivateEndpointEvent` | [TsgcHTTPOAuth2IsPrivateEndpointEvent](../types/TsgcHTTPOAuth2IsPrivateEndpointEvent.md) | `__property TsgcHTTPOAuth2IsPrivateEndpointEvent OnOAuth2IsPrivateEndpoint;` | Fires when the Resource Server needs to decide whether a URL requires Bearer-token authentication; lets the application answer with a dynamic pattern match. |

