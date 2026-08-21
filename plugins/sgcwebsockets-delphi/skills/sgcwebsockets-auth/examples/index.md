# Examples Catalog

Every shipped sgcWebSockets demo, grouped by category. Each entry lists the components it uses (linked to their API page) and the demo `dir` (under `delphi\Demos`).

Total demos: 8

## HTTP Protocol

### OAuth2 Authentication

OAuth2 client and server demonstrating authorization code flow, PKCE, client credentials, token refresh, and DPoP (RFC 9449) with multiple provider presets.

Components: [TsgcHTTP_OAuth2_Client](../reference/api/TsgcHTTP_OAuth2_Client.md), [TsgcHTTP_OAuth2_Server](../reference/api/TsgcHTTP_OAuth2_Server.md), TsgcWebSocketHTTPServer

Demo: `20.HTTP_Protocol/02.OAuth2_Authentication`

### JWT Authentication

JSON Web Token (JWT) server and client demonstrating token-based WebSocket authentication with configurable algorithms, issuer, expiration, and validity windows.

Components: [TsgcHTTP_JWT_Server](../reference/api/TsgcHTTP_JWT_Server.md), [TsgcHTTP_JWT_Client](../reference/api/TsgcHTTP_JWT_Client.md), TsgcWebSocketHTTPServer, TsgcWebSocketClient

Demo: `20.HTTP_Protocol/05.JWT`

### Apple Push Notifications

Send Apple Push Notifications (APNs) via HTTP/2 using either certificate-based or token-based (JWT ES256) authentication with SChannel TLS.

Components: TsgcHTTP2Client, [TsgcHTTP_JWT_Client](../reference/api/TsgcHTTP_JWT_Client.md)

Demo: `20.HTTP_Protocol/07.Apple_Push_Notifications`

### OAuth2 Server Provider

HTTP server acting as an OAuth2 resource server, integrating Azure AD as the identity provider to protect private endpoints with token-based access control.

Components: [TsgcHTTP_OAuth2_Server_Provider](../reference/api/TsgcHTTP_OAuth2_Server_Provider.md), TsgcWebSocketHTTPServer

Demo: `20.HTTP_Protocol/08.OAuth2_ServerProvider`

### WebAuthn

WebAuthn/FIDO2 passwordless authentication server with passkey registration, authentication, and FIDO Metadata Service (MDS) integration.

Components: [TsgcWSAPIServer_WebAuthn](../reference/api/TsgcWSAPIServer_WebAuthn.md), TsgcWebSocketHTTPServer

Demo: `20.HTTP_Protocol/12.WebAuthn`

## DataSnap

### DataSnap Server (HTTP API)

A DataSnap WebBroker Bridge server using the Windows HTTP API (http.sys) with integrated WebSocket and OAuth2 support

Components: TsgcWSServer_HTTPAPI_WebBrokerBridge, [TsgcHTTP_OAuth2_Server](../reference/api/TsgcHTTP_OAuth2_Server.md)

Demo: `40.DataSnap/Server_HTTPAPI`

### DataSnap Server (Indy HTTP)

A DataSnap WebBroker Bridge server using Indy HTTP with configurable SSL/TLS, OpenSSL versions, and OAuth2 authentication

Components: TsgcWSHTTPWebBrokerBridgeServer, [TsgcHTTP_OAuth2_Server](../reference/api/TsgcHTTP_OAuth2_Server.md)

Demo: `40.DataSnap/Server_Indy_HTTP`

### DataSnap Server (Indy HTTP/2)

A DataSnap WebBroker Bridge server using HTTP/2 with SSL/TLS, WebSocket echo, OAuth2, and a companion DataSnap TCP client

Components: TsgcWSHTTP2WebBrokerBridgeServer, [TsgcHTTP_OAuth2_Server](../reference/api/TsgcHTTP_OAuth2_Server.md)

Demo: `40.DataSnap/Server_Indy_HTTP2`

