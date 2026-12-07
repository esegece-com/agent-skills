# Editions and Features

Components grouped by the minimum sgcWebSockets edition that includes them. Each edition is a superset of the ones above it: Standard < Professional < Enterprise < All-Access. A component listed under an edition is available in that edition and every higher one (All-Access components are the exception: they ship only in All-Access). Editions are derived from the library's `sgcVer.inc`.

## Indy dependency

sgcWebSockets is built on Indy, and which Indy it uses depends on the edition:

- **Standard** and **Professional** editions use the **standard Indy version that ships with Delphi**. Indy is included with Delphi and must be available in your IDE as usual.
- **Enterprise** and **All-Access** editions include and use **eSeGeCe's own custom Indy version**, bundled with the library and selected by the `SGC_CUSTOM_INDY` define. No separate Indy installation is needed for these editions.

This matters when resolving the `Id*` / `sgcId*` units in your `uses` clause and when troubleshooting Indy-related build issues: confirm which Indy your edition links against before changing Indy settings.

## Standard

Available in Standard and higher.

| Component | unit |
| --- | --- |
| [TsgcWebView2](../reference/api/TsgcWebView2.md) | sgcWebView2 |
| [TsgcSSEClient](../reference/api/TsgcSSEClient.md) | sgcHTTP_SSE_Client |
| [TsgcTCPClient](../reference/api/TsgcTCPClient.md) | sgcTCP_Client_WS |
| [TsgcUDPCLient](../reference/api/TsgcUDPCLient.md) | sgcP2P |

## Professional

Available in Professional and higher.

| Component | unit |
| --- | --- |
| [TsgcHTTPRESTServer](../reference/api/TsgcHTTPRESTServer.md) | sgcHTTP_REST_Server |
| [TsgcHTTPServer_Users](../reference/api/TsgcHTTPServer_Users.md) | sgcHTTP_REST_Server_Users |
| [TsgcHTTPServer_Tenancy](../reference/api/TsgcHTTPServer_Tenancy.md) | sgcHTTP_REST_Server_Tenancy |
| [TsgcHTTPServerStats](../reference/api/TsgcHTTPServerStats.md) | sgcHTTP_REST_Server_Stats |
| [TsgcUDPServer](../reference/api/TsgcUDPServer.md) | sgcP2P |

## Enterprise

Available in Enterprise and higher.

| Component | unit |
| --- | --- |
| [TsgcHTTP2Client](../reference/api/TsgcHTTP2Client.md) | sgcHTTP |
| [TsgcGRPCClient](../reference/api/TsgcGRPCClient.md) | sgcHTTP |
| [TsgcWSAPIServer_OpenAPI](../reference/api/TsgcWSAPIServer_OpenAPI.md) | sgcWebSocket_Server_API_OpenAPI |

## All-Access

Available only in the All-Access edition.

| Component | unit |
| --- | --- |
| [TsgcQUICClient](../reference/api/TsgcQUICClient.md) | sgcQUIC |
| [TsgcQUICServer](../reference/api/TsgcQUICServer.md) | sgcQUIC |
| [TsgcHTTP3Client](../reference/api/TsgcHTTP3Client.md) | sgcQUIC |
| [TsgcHTTP3Server](../reference/api/TsgcHTTP3Server.md) | sgcQUIC |

