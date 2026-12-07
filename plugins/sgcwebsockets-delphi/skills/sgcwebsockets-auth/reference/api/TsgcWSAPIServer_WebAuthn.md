# TsgcWSAPIServer_WebAuthn

unit: sgcWebSocket_Server_APIs
Edition: Enterprise

Add `sgcWebSocket_Server_APIs` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `WebAuthnOptions: TsgcWSWebAuthnServer_Options` | [TsgcWSWebAuthnServer_Options](../types/TsgcWSWebAuthnServer_Options.md) | `__property TsgcWSWebAuthnServer_Options * WebAuthnOptions;` | Relying Party configuration: RPName, RPID, Origins, supported Algorithms, Attestation formats, User Verification, Timeout and AuthenticatorSelection. |
| `EndpointsOptions: TsgcWSWebAuthnEndpoints_Options` | [TsgcWSWebAuthnEndpoints_Options](../types/TsgcWSWebAuthnEndpoints_Options.md) | `__property TsgcWSWebAuthnEndpoints_Options * EndpointsOptions;` | URL routes served by the component for WebAuthn registration, authentication, the bundled JavaScript library and the test page. |
| `Server: TsgcWSComponent_Server` | [TsgcWSComponent_Server](../types/TsgcWSComponent_Server.md) | `__property TsgcWSComponent_Server * Server;` | HTTP server component the WebAuthn API is attached to (TsgcWebSocketHTTPServer or TsgcWebSocketServer_HTTPAPI). |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only string with the sgcWebSockets library version. |
| `RawMessages: Boolean` | `Boolean` | `__property bool RawMessages;` |  |
| `QueueMessages: Boolean` | `Boolean` | `__property bool QueueMessages;` |  |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnWebAuthnException: TsgcWebAuthnOnExceptionEvent` | [TsgcWebAuthnOnExceptionEvent](../types/TsgcWebAuthnOnExceptionEvent.md) | `__property TsgcWebAuthnOnExceptionEvent OnWebAuthnException;` | Fires when an unhandled exception is raised while processing a WebAuthn request; lets the application log the error and override the HTTP response code. |
| `OnWebAuthnHTTPRequest: TsgcWebAuthnOnHTTPRequest` | [TsgcWebAuthnOnHTTPRequest](../types/TsgcWebAuthnOnHTTPRequest.md) | `__property TsgcWebAuthnOnHTTPRequest OnWebAuthnHTTPRequest;` | Fires before a WebAuthn endpoint processes an incoming HTTP request; lets the application inspect headers, apply rate limits, or reject the call. |
| `OnWebAuthnHTTPResponse: TsgcWebAuthnOnHTTPResponse` | [TsgcWebAuthnOnHTTPResponse](../types/TsgcWebAuthnOnHTTPResponse.md) | `__property TsgcWebAuthnOnHTTPResponse OnWebAuthnHTTPResponse;` | Fires after the server has built the HTTP response for a WebAuthn endpoint but before it is sent; useful to audit or decorate the outgoing payload and headers. |
| `OnWebAuthnRegistrationOptionsRequest: TsgcWebAuthnOnRegistrationOptionsRequest` | [TsgcWebAuthnOnRegistrationOptionsRequest](../types/TsgcWebAuthnOnRegistrationOptionsRequest.md) | `__property TsgcWebAuthnOnRegistrationOptionsRequest OnWebAuthnRegistrationOptionsRequest;` | Fires at the start of /register/begin when a client asks for PublicKeyCredentialCreationOptions; lets the application validate the user and approve or reject the ceremony. |
| `OnWebAuthnRegistrationOptionsResponse: TsgcWebAuthnOnRegistrationOptionsResponse` | [TsgcWebAuthnOnRegistrationOptionsResponse](../types/TsgcWebAuthnOnRegistrationOptionsResponse.md) | `__property TsgcWebAuthnOnRegistrationOptionsResponse OnWebAuthnRegistrationOptionsResponse;` | Fires after the server has built the PublicKeyCredentialCreationOptions response for /register/begin; lets the application inspect or persist the generated challenge. |
| `OnWebAuthnRegistrationValidateCredentialId: TsgcWebAuthnOnRegistrationValidateCredentialId` | [TsgcWebAuthnOnRegistrationValidateCredentialId](../types/TsgcWebAuthnOnRegistrationValidateCredentialId.md) | `__property TsgcWebAuthnOnRegistrationValidateCredentialId OnWebAuthnRegistrationValidateCredentialId;` | Fires during /register/verify to let the application check that the new credential id is unique in its user store. |
| `OnWebAuthnRegistrationValidateCertificate: TsgcWebAuthnOnRegistrationValidateCertificate` | [TsgcWebAuthnOnRegistrationValidateCertificate](../types/TsgcWebAuthnOnRegistrationValidateCertificate.md) | `__property TsgcWebAuthnOnRegistrationValidateCertificate OnWebAuthnRegistrationValidateCertificate;` | Fires during /register/verify to let the application validate the attestation certificate chain (for example against a cached FIDO MDS) and override the built-in check. |
| `OnWebAuthnRegistrationSuccessful: TsgcWebAuthnOnRegistrationSuccessful` | [TsgcWebAuthnOnRegistrationSuccessful](../types/TsgcWebAuthnOnRegistrationSuccessful.md) | `__property TsgcWebAuthnOnRegistrationSuccessful OnWebAuthnRegistrationSuccessful;` | Fires at the end of /register/verify when attestation has been accepted; this is where the application must persist the new credential record for the user. |
| `OnWebAuthnRegistrationError: TsgcWebAuthnOnRegistrationError` | [TsgcWebAuthnOnRegistrationError](../types/TsgcWebAuthnOnRegistrationError.md) | `__property TsgcWebAuthnOnRegistrationError OnWebAuthnRegistrationError;` | Fires when /register/verify rejects the attestation; exposes the failing request and the textual reason so the application can log or alert on it. |
| `OnWebAuthnAuthenticationOptionsRequest: TsgcWebAuthnOnAuthenticationOptionsRequest` | [TsgcWebAuthnOnAuthenticationOptionsRequest](../types/TsgcWebAuthnOnAuthenticationOptionsRequest.md) | `__property TsgcWebAuthnOnAuthenticationOptionsRequest OnWebAuthnAuthenticationOptionsRequest;` | Fires at the start of /authenticate/begin; the application must return the list of credentials registered for the user so the server can build PublicKeyCredentialRequestOptions. |
| `OnWebAuthnAuthenticationOptionsResponse: TsgcWebAuthnOnAuthenticationOptionsResponse` | [TsgcWebAuthnOnAuthenticationOptionsResponse](../types/TsgcWebAuthnOnAuthenticationOptionsResponse.md) | `__property TsgcWebAuthnOnAuthenticationOptionsResponse OnWebAuthnAuthenticationOptionsResponse;` | Fires after the server has built the PublicKeyCredentialRequestOptions response for /authenticate/begin; lets the application inspect or persist the generated challenge. |
| `OnWebAuthnAuthenticationSuccessful: TsgcWebAuthnOnAuthenticationSuccessful` | [TsgcWebAuthnOnAuthenticationSuccessful](../types/TsgcWebAuthnOnAuthenticationSuccessful.md) | `__property TsgcWebAuthnOnAuthenticationSuccessful OnWebAuthnAuthenticationSuccessful;` | Fires at the end of /authenticate/verify when the assertion signature is valid; the application should update the sign counter and establish the session. |
| `OnWebAuthnAuthenticationError: TsgcWebAuthnOnAuthenticationError` | [TsgcWebAuthnOnAuthenticationError](../types/TsgcWebAuthnOnAuthenticationError.md) | `__property TsgcWebAuthnOnAuthenticationError OnWebAuthnAuthenticationError;` | Fires when /authenticate/verify rejects the assertion; exposes the failing request and the textual reason so the application can log or alert on it. |
| `OnWebAuthnAuthenticationGetCredential: TsgcWebAuthnOnAuthenticationGetCredential` | [TsgcWebAuthnOnAuthenticationGetCredential](../types/TsgcWebAuthnOnAuthenticationGetCredential.md) | `__property TsgcWebAuthnOnAuthenticationGetCredential OnWebAuthnAuthenticationGetCredential;` | Fires while verifying an assertion when the credential used by the browser is not in the credential list of the ceremony (usernameless sign in and passkey autofill); the application returns the credential record from its own storage. |
| `OnWebAuthnMetadata: TsgcWebAuthnOnMetadata` | [TsgcWebAuthnOnMetadata](../types/TsgcWebAuthnOnMetadata.md) | `__property TsgcWebAuthnOnMetadata OnWebAuthnMetadata;` | Fires when the server needs authenticator metadata for an AAGUID; lets the application return a cached or custom FIDO MDS BLOB entry. |
| `OnWebAuthnUnauthorized: TsgcWebAuthnOnUnauthorizedEvent` | [TsgcWebAuthnOnUnauthorizedEvent](../types/TsgcWebAuthnOnUnauthorizedEvent.md) | `__property TsgcWebAuthnOnUnauthorizedEvent OnWebAuthnUnauthorized;` | Fires when a WebSocket connection attempts to use a WebAuthn-protected resource without a valid token; lets the application decide whether to disconnect. |
| `OnConnect: TsgcWSConnectEvent` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | `__property TsgcWSConnectEvent OnConnect;` |  |
| `OnDisconnect: TsgcWSDisconnectEvent` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | `__property TsgcWSDisconnectEvent OnDisconnect;` |  |
| `OnMessage: TsgcWSMessageEvent` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | `__property TsgcWSMessageEvent OnMessage;` |  |
| `OnBinary: TsgcWSBinaryEvent` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | `__property TsgcWSBinaryEvent OnBinary;` |  |
| `OnFragmented: TsgcWSFragmentedEvent` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | `__property TsgcWSFragmentedEvent OnFragmented;` |  |
| `OnError: TsgcWSErrorEvent` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) | `__property TsgcWSErrorEvent OnError;` |  |
| `OnException: TsgcExceptionEvent` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | `__property TsgcExceptionEvent OnException;` |  |
| `OnSendBufferFull: TsgcWSSendBufferFullEvent` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | `__property TsgcWSSendBufferFullEvent OnSendBufferFull;` |  |
| `OnQueueDrained: TsgcWSQueueDrainedEvent` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | `__property TsgcWSQueueDrainedEvent OnQueueDrained;` |  |

## Methods

Delphi

```pascal
procedure AddCredential(const aCredential : TsgcWebAuthn_CredentialRecord);
function GetRegistrationOptionsResponse(const aPayload: string): string;
procedure ValidateRegistrationOptions(const aPayload: string);
function GetAuthenticationOptionsResponse(const aPayload: string): string;
procedure ValidateAuthenticationOptions(const aPayload: string);
procedure GetWebAuthnResponseError(const aConnection: TsgcWSConnection; var aResponseCode: Integer; var aResponseText: string; var aHeaders: TStringList);
function DoProcessHTTP(const aConnection: TsgcWSConnection; const aHeaders: TStringList): Boolean;
function IsWebAuthnRequest(const aHeaders: TStringList): Boolean;
function IsWebAuthnTokenValid(aConnection: TsgcWSConnection; aHeaders: TStringList): Boolean;
function IsWebAuthnUnauthorized(aConnection: TsgcWSConnection): Boolean;
procedure KeepAlive(const aConnection: TsgcWSConnection; const aMessage: string);
procedure BeforeDestruction;
procedure QueueClear;
```

C++Builder

```cpp
void __fastcall AddCredential(TsgcWebAuthn_CredentialRecord * const aCredential);
UnicodeString __fastcall GetRegistrationOptionsResponse(const UnicodeString aPayload);
void __fastcall ValidateRegistrationOptions(const UnicodeString aPayload);
UnicodeString __fastcall GetAuthenticationOptionsResponse(const UnicodeString aPayload);
void __fastcall ValidateAuthenticationOptions(const UnicodeString aPayload);
void __fastcall GetWebAuthnResponseError(TsgcWSConnection * const aConnection, int &aResponseCode, UnicodeString &aResponseText, TStringList * &aHeaders);
bool __fastcall DoProcessHTTP(TsgcWSConnection * const aConnection, TStringList * const aHeaders);
bool __fastcall IsWebAuthnRequest(TStringList * const aHeaders);
bool __fastcall IsWebAuthnTokenValid(TsgcWSConnection * aConnection, TStringList * aHeaders);
bool __fastcall IsWebAuthnUnauthorized(TsgcWSConnection * aConnection);
void __fastcall KeepAlive(TsgcWSConnection * const aConnection, const UnicodeString aMessage);
void __fastcall BeforeDestruction();
void __fastcall QueueClear();
```

| Methods | Description |
| --- | --- |
| `AddCredential` | Registers an existing credential in the server credential store so the user can authenticate later. |
| `ValidateRegistrationOptions` | Parses the client attestation payload and validates a new credential registration per the WebAuthn specification. |
| `ValidateAuthenticationOptions` | Parses the authenticator data, client data and signature and authenticates the user against the stored credential. |
| `DoProcessHTTP` | Entry point of the HTTP pipeline; dispatches WebAuthn registration, authentication and authorization requests. |
| `IsWebAuthnRequest` | Returns True when the incoming URL path matches one of the configured WebAuthn endpoints. |
| `IsWebAuthnTokenValid` | Checks whether the WebAuthn bearer token supplied by the client is still valid for the given connection. |
| `IsWebAuthnUnauthorized` | Returns True when the connection is not authorized and a 401 response must be sent. |
| `KeepAlive` | Sends a keep-alive ping on the given connection to prevent the authenticated session from expiring. |

