# TsgcWSAPIServer_WebAuthn

unit: sgcWebSocket_Server_APIs
Edition: Enterprise

Add `sgcWebSocket_Server_APIs` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

Only the OpenSSL 3.

The **TsgcWSAPIServer_WebAuthn** component provides a simple but powerful solution to implement the WebAuthn Relying Party server, enabling passwordless authentication in your web application. A WebAuthn application consists of a WebAuthn server that handles the server-side registration and authentication and a client-side application that usually is a javascript application.

WebAuthn requires the use of secure connections (SSL/TLS), so the OpenSSL libraries must be deployed and configured with the server.

**Only the OpenSSL 3.0.0+ API is supported**, so previous OpenSSL versions may not work.

### Configuration

The **TsgcWSAPIServer_WebAuthn** must be attached to an HTTP server, TsgcWebSocketHTTP_Server or TsgcWebSocketServer_HTTPAPI using the Server property. You can configure the server endpoints that will handle the registration and authentication options, and the WebAuthn options like supported algorithms, origins, and more.

**Endpoints Options**

Here you can configure the server endpoints that will handle the HTTP/JavaScript requests to use WebAuthn as an authenticator. The component is already configured with default endpoints, but you can change all of them to fit your needs.

- **AuthenticationOptions:** by default is /sgcWebAuthn/Authentication/Options
- **AuthenticationVerify:** by default is /sgcWebAuthn/Authentication/Verify
- **RegistrationOptions:** by default is /sgcWebAuthn/Registration/Options
- **RegistrationVerify:** by default is /sgcWebAuthn/Registration/Verify
- **Webauthn:** includes the javascript library used by default. You can disable this property and use your own webauthn library.
- **Test:** by default is disabled, only use to test the WebAuthn functionality.

**Example:** if your server is listening on domain www.test.com, the request to authentication options by default will be http://www.test.com/sgcWebAuthn/Authentication/Options

**WebAuthn Options**

In this property you can configure the main options of the WebAuthn Server Component.

- **RelyingParty:** a **mandatory** property where the **DNS name of the server** must be defined. Example: if the server is running on the domain www.test.com, set this property to "www.test.com".

WebAuthn uses origins to enforce same-origin policy constraints, which are essential for preventing phishing and cross-site attacks. During the WebAuthn registration and authentication processes, the origin is strictly validated by the browser and the authenticator.

- **Origins:** If the requests can come from different origins, use the property Origin to set the additional origins. Example: if the requests can come from login.test.com and www.test.co.uk, configure the Origins property with the values: https://login.test.com and https://www.test.co.uk

- **TopOrigins:** Normally, WebAuthn relies on the origin of the calling frame (i.e., the one invoking navigator.credentials.create() or navigator.credentials.get()). However, web pages can be embedded in iframes, which might come from a different origin than the top-level page. This opens up potential for abuse or clickjacking-style attacks. To mitigate this, the WebAuthn Level 2 spec introduces TopOrigin where you can define the TopOrigins.

In WebAuthn, crossOrigin is a boolean parameter that indicates whether the WebAuthn operation is being performed from a cross-origin context, such as an iframe embedded from a different origin than the top-level browsing context.

This parameter was introduced to help browsers and authenticators safely handle authentication requests in embedded environments—a common scenario in modern web applications.

- **AllowCrossOrigins:** if true, indicates that requests made from a cross-origin iframe (e.g., an iframe at https://auth.example.com embedded in a page at https://app.example.org) are allowed. By default, it is disabled.

WebAuthn supports a variety of **cryptographic algorithms** for public key credential generation and verification. These algorithms are used during credential registration (with navigator.credentials.create()) and authentication (with navigator.credentials.get()), and they ensure secure signing and validation of challenges using asymmetric key pairs. The server is configured by default with the **ES256 and RS256** which are the most common algorithms. You can change at any time which algorithms are supported from the **Algorithms** property. The following algorithms are supported:

- ES256
- ES384
- ES512
- RS256
- RS384
- RS512
- PS256
- PS384
- PS512
- RS1
- EdDSA

In WebAuthn, **attestation is an optional mechanism** that allows the authenticator (e.g., device or security key) to provide information about its manufacturer, model, and security characteristics during credential creation. This information helps the Relying Party (RP) decide whether to trust the authenticator.

Different attestation formats define how this data is structured and verified. Three commonly used formats are android-key, packed, and others like fido-u2f, apple, or none. By default, all attestation formats are enabled. You can find below the list of supported attestation formats:

- **NoneAttestation:** in this case none attestation data is returned. Prioritizes user privacy by avoiding the exposure of device identifiers. Common in applications that don’t care about device provenance.

- **PackedAttestation:** is a flexible, compact format used by many authenticators. The authenticator returns an attestation certificate and signature. Can be: **Full attestation:** Signed with a vendor-provided key and cert or **Self attestation:** Signed using the credential private key. Most widely used across different platforms (e.g., YubiKey, Windows Hello).

- **TPMAttestation:** Used by devices with a Trusted Platform Module (TPM). Attestation is signed using keys from the TPM and includes a certificate chain. Used by Enterprise desktops/laptops with TPM chips (e.g., Windows machines).

- **AndroidKeyAttestation:** Used by Android devices with the Android Keystore. The key is generated in hardware, and attestation includes information signed by a certificate chain issued by the device manufacturer. Used by Android phones with hardware-backed keystores (TEE or StrongBox).

- **AppleAttestation:** Used by Apple platform authenticators, such as Touch ID and Face ID. Attestation is generated by Apple’s internal APIs and includes a special certificate format. Used on Safari using Apple biometrics.

- **FidoU2FAttestation:** Legacy attestation format used by FIDO U2F authenticators. Returns a U2F-compatible certificate and signature. Used by older security keys (e.g., early YubiKeys) that support FIDO U2F.

In the WebAuthn API, **AllowCredentials** is an **optional field** used during the authentication process (via navigator.credentials.get()). It **specifies a list of credential IDs that are permitted to authenticate the user** for a particular Relying Party (RP). This mechanism lets the RP control which credentials are considered valid for a login attempt. The property credentials has the following fields:

- **AllowCredentials:** if enabled (false by default) specifies a list of credential IDs that are permitted to authenticate the user

- **ExcludeCredentials:** given a username, shows all existing credentials already stored in the server component.

- **Limit:** the max number of credentials that will be sent when ExcludeCredentials is true.

### WebAuthn Protocol

- **WebAuthn Registration:** The server generates a challenge and sends it to the client, which uses an authenticator (e.g. security key or biometric device) to create a key pair. The public key is sent back and stored by the server for future authentication. Find below more info about the registration flow events:
  - **WebAuthn Registration Request**
  - **WebAuthn Registration Response**
  - **WebAuthn Registration Result**

- **WebAuthn Authentication:** The server sends a challenge to the client, which signs it using the previously registered private key stored in the authenticator. The signed response is verified by the server using the stored public key to confirm the user's identity. Find below more info about the authentication flow events:
  - **WebAuthn Authentication Request**
  - **WebAuthn Authentication Response**
  - **WebAuthn Authentication Result**

- **MDS:** The FIDO Alliance Metadata Service (MDS) is a centralized repository of Metadata Statements that is used by relying parties to validate authenticator attestation and prove the genuineness of the device model.

- **Authorization:** The client can request a bearer token from the server during the authentication flow. This token can be used later to open a new WebSocket or HTTP connection without the need to log in using passkeys.
  - **WebAuthn Authorization WebSocket**
  - **WebAuthn Authorization HTTP**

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
procedure AddCredential(const aCredential: TsgcWebAuthn_CredentialRecord);
procedure AddCredential(const aJSON: string);
function GetRegistrationOptionsResponse(const aPayload: string): string;
procedure ValidateRegistrationOptions(const aPayload: string);
function GetAuthenticationOptionsResponse(const aPayload: string): string;
procedure ValidateAuthenticationOptions(const aPayload: string);
procedure GetWebAuthnResponseError(const aConnection: TsgcWSConnection; var aResponseCode: Integer; var aResponseText: string; var aHeaders: TStringList);
function DoProcessHTTP(const aConnection: TsgcWSConnection; const aHeaders: TStringList): Boolean;
function IsWebAuthnRequest(const aHeaders: TStringList): Boolean;
function IsWebAuthnTokenValid(aConnection: TsgcWSConnection; aHeaders: TStringList): Boolean;
function IsWebAuthnTokenValid(aConnection: TsgcWSConnection; aToken: string): Boolean;
function IsWebAuthnUnauthorized(aConnection: TsgcWSConnection): Boolean;
procedure KeepAlive(const aConnection: TsgcWSConnection; const aMessage: string);
procedure BeforeDestruction;
procedure QueueClear;
```

C++Builder

```cpp
void __fastcall AddCredential(TsgcWebAuthn_CredentialRecord * const aCredential);
void __fastcall AddCredential(const UnicodeString aJSON);
UnicodeString __fastcall GetRegistrationOptionsResponse(const UnicodeString aPayload);
void __fastcall ValidateRegistrationOptions(const UnicodeString aPayload);
UnicodeString __fastcall GetAuthenticationOptionsResponse(const UnicodeString aPayload);
void __fastcall ValidateAuthenticationOptions(const UnicodeString aPayload);
void __fastcall GetWebAuthnResponseError(TsgcWSConnection * const aConnection, int &aResponseCode, UnicodeString &aResponseText, TStringList * &aHeaders);
bool __fastcall DoProcessHTTP(TsgcWSConnection * const aConnection, TStringList * const aHeaders);
bool __fastcall IsWebAuthnRequest(TStringList * const aHeaders);
bool __fastcall IsWebAuthnTokenValid(TsgcWSConnection * aConnection, TStringList * aHeaders);
bool __fastcall IsWebAuthnTokenValid(TsgcWSConnection * aConnection, UnicodeString aToken);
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

## Method details

### AddCredential

Registers an existing credential in the server credential store so the user can authenticate later.

```pascal
procedure AddCredential(const aCredential: TsgcWebAuthn_CredentialRecord);
procedure AddCredential(const aJSON: string);
```

```cpp
void __fastcall AddCredential(TsgcWebAuthn_CredentialRecord * const aCredential);
void __fastcall AddCredential(const UnicodeString aJSON);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aCredential` | `const TsgcWebAuthn_CredentialRecord` | Record that holds the user identifier, credential id, public key, sign counter and attestation data returned by the authenticator. |
| `aJSON` | `const string` | JSON string that describes the credential (user id, credential id, public key, sign counter) as serialized by a previous registration. |

**Remarks**

Use this overload to restore credentials previously persisted by the application (for example from a database) into the in-memory store used by the Relying Party, typically during server startup.

This overload is a convenience when credentials are stored as JSON blobs. The JSON is parsed internally and converted to a `TsgcWebAuthn_CredentialRecord` before being added to the store.

**Example**

```pascal
var
  oCred: TsgcWebAuthn_CredentialRecord;
begin
  oCred.UserId     := 'user@test.com';
  oCred.CredId     := vCredentialIdFromDB;
  oCred.PublicKey  := vPublicKeyFromDB;
  oCred.SignCount  := 0;
  sgcWSAPIServer_WebAuthn1.AddCredential(oCred);
end;
```

```pascal
sgcWSAPIServer_WebAuthn1.AddCredential(vJSONFromDB);
```

### ValidateRegistrationOptions

Parses the client attestation payload and validates a new credential registration per the WebAuthn specification.

```pascal
procedure ValidateRegistrationOptions(const aPayload: string);
```

```cpp
void __fastcall ValidateRegistrationOptions(const UnicodeString aPayload);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aPayload` | `const string` | JSON payload returned by the client `navigator.credentials.create()` call containing the `attestationObject` and `clientDataJSON`. |

**Remarks**

Decodes the CBOR `attestationObject`, verifies the attestation statement according to the enabled formats (packed, tpm, android-key, android-safetynet, fido-u2f, apple, none), extracts the credential id and public key and stores them in the credential repository. Fires `OnWebAuthnRegistrationValidateCertificate`, `OnWebAuthnRegistrationValidateCredentialId`, `OnWebAuthnRegistrationSuccessful` and `OnWebAuthnRegistrationError` as appropriate. Call this method manually only when driving registration outside the built-in HTTP endpoint.

**Example**

```pascal
sgcWSAPIServer_WebAuthn1.ValidateRegistrationOptions(vClientJSON);
```

### ValidateAuthenticationOptions

Parses the authenticator data, client data and signature and authenticates the user against the stored credential.

```pascal
procedure ValidateAuthenticationOptions(const aPayload: string);
```

```cpp
void __fastcall ValidateAuthenticationOptions(const UnicodeString aPayload);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aPayload` | `const string` | JSON payload returned by the client `navigator.credentials.get()` call containing the credential id, `authenticatorData`, `clientDataJSON` and signature. |

**Remarks**

Performs full WebAuthn-spec verification: challenge, origin and Relying Party id checks, user-presence/user-verification flags, sign-counter monotonicity and signature verification using the public key of the stored credential. Fires `OnWebAuthnAuthenticationSuccessful` on success and `OnWebAuthnAuthenticationError` on failure. Call this method manually only when driving authentication outside the built-in HTTP endpoint.

**Example**

```pascal
sgcWSAPIServer_WebAuthn1.ValidateAuthenticationOptions(vClientJSON);
```

### DoProcessHTTP

Entry point of the HTTP pipeline; dispatches WebAuthn registration, authentication and authorization requests.

```pascal
function DoProcessHTTP(const aConnection: TsgcWSConnection; const aHeaders: TStringList): Boolean;
```

```cpp
bool __fastcall DoProcessHTTP(TsgcWSConnection * const aConnection, TStringList * const aHeaders);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aConnection` | `const TsgcWSConnection` | Active HTTP/WebSocket connection that received the request. |
| `aHeaders` | `const TStringList` | Raw HTTP request headers (including the request line) forwarded from the host server. |

**Returns:** True when the request matched a WebAuthn endpoint and was fully processed; False when the request is not for WebAuthn and must be handled by the caller. (`Boolean`)

**Remarks**

Normally wired from the host server `OnCommandGet`/`OnCommandPost` (or equivalent HTTP API event). The method checks if the request targets a WebAuthn endpoint via `IsWebAuthnRequest` and, if so, builds the internal request/response objects and dispatches the registration or authentication flow.

**Example**

```pascal
procedure TForm1.sgcWebSocketServer1CommandGet(aConnection: TsgcWSConnection;
  aRequestInfo: TIdHTTPRequestInfo; aResponseInfo: TIdHTTPResponseInfo);
begin
  if sgcWSAPIServer_WebAuthn1.DoProcessHTTP(aConnection, aRequestInfo.RawHeaders) then
    Exit;
  // ... fall through to your own HTTP handling
end;
```

### IsWebAuthnRequest

Returns True when the incoming URL path matches one of the configured WebAuthn endpoints.

```pascal
function IsWebAuthnRequest(const aHeaders: TStringList): Boolean;
```

```cpp
bool __fastcall IsWebAuthnRequest(TStringList * const aHeaders);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aHeaders` | `const TStringList` | Raw HTTP request headers (including the request line) from which the URL path is extracted. |

**Returns:** True when the request URL targets one of the paths configured in `EndpointsOptions` (registration, authentication, verify, webauthn.js, ...); False otherwise. (`Boolean`)

**Remarks**

Useful when the host server must decide whether to delegate the request to the WebAuthn component or keep its own handling. `DoProcessHTTP` calls this method internally before starting the registration or authentication flow.

**Example**

```pascal
if sgcWSAPIServer_WebAuthn1.IsWebAuthnRequest(aRequestInfo.RawHeaders) then
  sgcWSAPIServer_WebAuthn1.DoProcessHTTP(aConnection, aRequestInfo.RawHeaders);
```

### IsWebAuthnTokenValid

Checks whether the WebAuthn bearer token supplied by the client is still valid for the given connection.

```pascal
function IsWebAuthnTokenValid(aConnection: TsgcWSConnection; aHeaders: TStringList): Boolean;
function IsWebAuthnTokenValid(aConnection: TsgcWSConnection; aToken: string): Boolean;
```

```cpp
bool __fastcall IsWebAuthnTokenValid(TsgcWSConnection * aConnection, TStringList * aHeaders);
bool __fastcall IsWebAuthnTokenValid(TsgcWSConnection * aConnection, UnicodeString aToken);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aConnection` | `TsgcWSConnection` | Connection whose authorization token must be checked. |
| `aHeaders` | `TStringList` | Raw HTTP request headers; the bearer token is extracted from the `Authorization` header. |
| `aToken` | `string` | Bearer token string previously issued by the server during a successful authentication. |

**Returns:** True when the token is present, well-formed and has not expired; False otherwise. (`Boolean`)

**Remarks**

Use this overload from HTTP pipelines where the headers are available. The token is the bearer previously returned to the client by a successful authentication flow (see *WebAuthn Authorization*).

Use this overload in WebSocket pipelines or whenever the token has already been extracted from the request (for example from a query string parameter or a subprotocol).

**Example**

```pascal
if not sgcWSAPIServer_WebAuthn1.IsWebAuthnTokenValid(aConnection, aRequestInfo.RawHeaders) then
  aResponseInfo.ResponseNo := 401;
```

```pascal
if not sgcWSAPIServer_WebAuthn1.IsWebAuthnTokenValid(aConnection, vToken) then
  aConnection.Disconnect;
```

### IsWebAuthnUnauthorized

Returns True when the connection is not authorized and a 401 response must be sent.

```pascal
function IsWebAuthnUnauthorized(aConnection: TsgcWSConnection): Boolean;
```

```cpp
bool __fastcall IsWebAuthnUnauthorized(TsgcWSConnection * aConnection);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aConnection` | `TsgcWSConnection` | Connection whose authorization state must be inspected. |

**Returns:** True when the connection has no valid WebAuthn token (or the token has expired) and the request must be rejected with HTTP 401; False when the connection is authorized. (`Boolean`)

**Remarks**

Helper used by the server pipeline to decide whether to emit the standard 401 Unauthorized response and fire the `OnWebAuthnUnauthorized` event. Can also be called from user code to gate access to protected resources.

**Example**

```pascal
if sgcWSAPIServer_WebAuthn1.IsWebAuthnUnauthorized(aConnection) then
  aResponseInfo.ResponseNo := 401;
```

### KeepAlive

Sends a keep-alive ping on the given connection to prevent the authenticated session from expiring.

```pascal
procedure KeepAlive(const aConnection: TsgcWSConnection; const aMessage: string);
```

```cpp
void __fastcall KeepAlive(TsgcWSConnection * const aConnection, const UnicodeString aMessage);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aConnection` | `const TsgcWSConnection` | Connection on which the keep-alive message must be delivered. |
| `aMessage` | `const string` | Optional payload sent with the keep-alive; when empty a protocol-defined ping is used. |

**Remarks**

Refreshes the timestamp of the WebAuthn session associated with the connection so that short-lived tokens are not invalidated while the client is idle. Call periodically from a timer when long-lived connections must stay authenticated.

**Example**

```pascal
sgcWSAPIServer_WebAuthn1.KeepAlive(aConnection, 'ping');
```

