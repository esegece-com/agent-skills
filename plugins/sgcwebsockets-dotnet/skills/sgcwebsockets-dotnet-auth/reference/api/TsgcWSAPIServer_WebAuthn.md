# TsgcWSAPIServer_WebAuthn

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Server_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

Only the OpenSSL 3.

The **TsgcWSAPIServer_WebAuthn** component provides a simple but powerful solution to implement the WebAuthn Relying Party server, enabling passwordless authentication in your web application. A WebAuthn application consists of a WebAuthn server that handles the server-side registration and authentication and a client-side application that usually is a javascript application.

WebAuthn requires the use of secure connections (SSL/TLS), so the OpenSSL libraries must be deployed and configured with the server.

**Only the OpenSSL 3.0.0+ API is supported**, so previous OpenSSL versions may not work.

### Configuration

The **TsgcWSAPIServer_WebAuthn** must be attached to an HTTP server, TsgcWebSocketHTTP_Server or TsgcWebSocketServer_HTTPAPI using the Server property. You can configure the server endpoints that will handle the registration and authentication options, and the WebAuthn options like supported algorithms, origins, and more.

#### Endpoints Options

Here you can configure the server endpoints that will handle the HTTP/JavaScript requests to use WebAuthn as an authenticator. The component is already configured with default endpoints, but you can change all of them to fit your needs.

- **AuthenticationOptions:** by default is /sgcWebAuthn/Authentication/Options
- **AuthenticationVerify:** by default is /sgcWebAuthn/Authentication/Verify
- **RegistrationOptions:** by default is /sgcWebAuthn/Registration/Options
- **RegistrationVerify:** by default is /sgcWebAuthn/Registration/Verify
- **Webauthn:** includes the javascript library used by default. You can disable this property and use your own webauthn library.
- **Test:** by default is disabled, only use to test the WebAuthn functionality.

**Example:** if your server is listening on domain www.test.com, the request to authentication options by default will be http://www.test.com/sgcWebAuthn/Authentication/Options

#### WebAuthn Options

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

| Property | Type | Description |
| --- | --- | --- |
| `TsgcWSWebAuthnEndpoints_Options EndpointsOptions { get; set; }` | [TsgcWSWebAuthnEndpoints_Options](../types/TsgcWSWebAuthnEndpoints_Options.md) | URL routes served by the component for WebAuthn registration, authentication, the bundled JavaScript library and the test page. |
| `string LastError { get; }` | `string` | |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `bool QueueMessages { get; set; }` | `bool` | |
| `TsgcWSComponent_Server Server { get; set; }` | [TsgcWSComponent_Server](../types/TsgcWSComponent_Server.md) | HTTP server component the WebAuthn API is attached to (TsgcWebSocketHTTPServer or TsgcWebSocketServer_HTTPAPI). |
| `string Version { get; }` | `string` | Read-only string with the sgcWebSockets library version. |
| `TsgcWSWebAuthnServer_Options WebAuthnOptions { get; set; }` | [TsgcWSWebAuthnServer_Options](../types/TsgcWSWebAuthnServer_Options.md) | Relying Party configuration: RPName, RPID, Origins, supported Algorithms, Attestation formats, User Verification, Timeout and AuthenticatorSelection. |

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
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |
| `OnWebAuthnAuthenticationError` | [TsgcWebAuthnOnAuthenticationError](../types/TsgcWebAuthnOnAuthenticationError.md) | Fires when /authenticate/verify rejects the assertion; exposes the failing request and the textual reason so the application can log or alert on it. |
| `OnWebAuthnAuthenticationGetCredential` | [TsgcWebAuthnOnAuthenticationGetCredential](../types/TsgcWebAuthnOnAuthenticationGetCredential.md) | Fires while verifying an assertion when the credential used by the browser is not in the credential list of the ceremony (usernameless sign in and passkey autofill); the application returns the credential record from its own storage. |
| `OnWebAuthnAuthenticationOptionsRequest` | [TsgcWebAuthnOnAuthenticationOptionsRequest](../types/TsgcWebAuthnOnAuthenticationOptionsRequest.md) | Fires at the start of /authenticate/begin; the application must return the list of credentials registered for the user so the server can build PublicKeyCredentialRequestOptions. |
| `OnWebAuthnAuthenticationOptionsResponse` | [TsgcWebAuthnOnAuthenticationOptionsResponse](../types/TsgcWebAuthnOnAuthenticationOptionsResponse.md) | Fires after the server has built the PublicKeyCredentialRequestOptions response for /authenticate/begin; lets the application inspect or persist the generated challenge. |
| `OnWebAuthnAuthenticationSuccessful` | [TsgcWebAuthnOnAuthenticationSuccessful](../types/TsgcWebAuthnOnAuthenticationSuccessful.md) | Fires at the end of /authenticate/verify when the assertion signature is valid; the application should update the sign counter and establish the session. |
| `OnWebAuthnAuthenticationSuccessfulEx` | [TsgcWebAuthnOnAuthenticationSuccessfulEx](../types/TsgcWebAuthnOnAuthenticationSuccessfulEx.md) | |
| `OnWebAuthnException` | [TsgcWebAuthnOnExceptionEvent](../types/TsgcWebAuthnOnExceptionEvent.md) | Fires when an unhandled exception is raised while processing a WebAuthn request; lets the application log the error and override the HTTP response code. |
| `OnWebAuthnHTTPRequest` | [TsgcWebAuthnOnHTTPRequest](../types/TsgcWebAuthnOnHTTPRequest.md) | Fires before a WebAuthn endpoint processes an incoming HTTP request; lets the application inspect headers, apply rate limits, or reject the call. |
| `OnWebAuthnHTTPResponse` | [TsgcWebAuthnOnHTTPResponse](../types/TsgcWebAuthnOnHTTPResponse.md) | Fires after the server has built the HTTP response for a WebAuthn endpoint but before it is sent; useful to audit or decorate the outgoing payload and headers. |
| `OnWebAuthnMetadata` | [TsgcWebAuthnOnMetadata](../types/TsgcWebAuthnOnMetadata.md) | Fires when the server needs authenticator metadata for an AAGUID; lets the application return a cached or custom FIDO MDS BLOB entry. |
| `OnWebAuthnRegistrationError` | [TsgcWebAuthnOnRegistrationError](../types/TsgcWebAuthnOnRegistrationError.md) | Fires when /register/verify rejects the attestation; exposes the failing request and the textual reason so the application can log or alert on it. |
| `OnWebAuthnRegistrationOptionsRequest` | [TsgcWebAuthnOnRegistrationOptionsRequest](../types/TsgcWebAuthnOnRegistrationOptionsRequest.md) | Fires at the start of /register/begin when a client asks for PublicKeyCredentialCreationOptions; lets the application validate the user and approve or reject the ceremony. |
| `OnWebAuthnRegistrationOptionsResponse` | [TsgcWebAuthnOnRegistrationOptionsResponse](../types/TsgcWebAuthnOnRegistrationOptionsResponse.md) | Fires after the server has built the PublicKeyCredentialCreationOptions response for /register/begin; lets the application inspect or persist the generated challenge. |
| `OnWebAuthnRegistrationSuccessful` | [TsgcWebAuthnOnRegistrationSuccessful](../types/TsgcWebAuthnOnRegistrationSuccessful.md) | Fires at the end of /register/verify when attestation has been accepted; this is where the application must persist the new credential record for the user. |
| `OnWebAuthnRegistrationValidateCertificate` | [TsgcWebAuthnOnRegistrationValidateCertificate](../types/TsgcWebAuthnOnRegistrationValidateCertificate.md) | Fires during /register/verify to let the application validate the attestation certificate chain (for example against a cached FIDO MDS) and override the built-in check. |
| `OnWebAuthnRegistrationValidateCredentialId` | [TsgcWebAuthnOnRegistrationValidateCredentialId](../types/TsgcWebAuthnOnRegistrationValidateCredentialId.md) | Fires during /register/verify to let the application check that the new credential id is unique in its user store. |
| `OnWebAuthnUnauthorized` | [TsgcWebAuthnOnUnauthorizedEvent](../types/TsgcWebAuthnOnUnauthorizedEvent.md) | Fires when a WebSocket connection attempts to use a WebAuthn-protected resource without a valid token; lets the application decide whether to disconnect. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void AddCredential(TsgcWebAuthn_CredentialRecord aCredential)` | `void` | Registers an existing credential in the server credential store so the user can authenticate later. |
| `void AddCredential(string aJSON)` | `void` | Registers an existing credential in the server credential store so the user can authenticate later. |
| `void Dispose()` | `void` | |
| `bool DoHTTPRequestAPI(TsgcHTTPRequest aRequest, TsgcHTTPResponse aResponse)` | `bool` | |
| `bool DoProcessHTTP(TsgcWSConnection aConnection, List<string> aHeaders)` | `bool` | Entry point of the HTTP pipeline; dispatches WebAuthn registration, authentication and authorization requests. |
| `string GetAuthenticationOptionsResponse(string aPayload)` | `string` | |
| `string GetRegistrationOptionsResponse(string aPayload)` | `string` | |
| `void GetWebAuthnResponseError(TsgcWSConnection aConnection, ref int aResponseCode, ref string aResponseText, ref List<string> aHeaders)` | `void` | |
| `bool IsValidAuthenticationToken(string aToken)` | `bool` | |
| `bool IsWebAuthnRequest(List<string> aHeaders)` | `bool` | Returns True when the incoming URL path matches one of the configured WebAuthn endpoints. |
| `bool IsWebAuthnTokenValid(TsgcWSConnection aConnection, List<string> aHeaders)` | `bool` | Checks whether the WebAuthn bearer token supplied by the client is still valid for the given connection. |
| `bool IsWebAuthnTokenValid(TsgcWSConnection aConnection, string aToken)` | `bool` | Checks whether the WebAuthn bearer token supplied by the client is still valid for the given connection. |
| `bool IsWebAuthnUnauthorized(TsgcWSConnection aConnection)` | `bool` | Returns True when the connection is not authorized and a 401 response must be sent. |
| `void QueueClear()` | `void` | |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |
| `string ValidateAuthenticationOptions(string aPayload)` | `string` | Parses the authenticator data, client data and signature and authenticates the user against the stored credential. |
| `string ValidateRegistrationOptions(string aPayload)` | `string` | Parses the client attestation payload and validates a new credential registration per the WebAuthn specification. |

## Method details

### AddCredential

Registers an existing credential in the server credential store so the user can authenticate later.

```csharp
void AddCredential(TsgcWebAuthn_CredentialRecord aCredential);
void AddCredential(string aJSON);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aCredential` | `TsgcWebAuthn_CredentialRecord` | Record that holds the user identifier, credential id, public key, sign counter and attestation data returned by the authenticator. |
| `aJSON` | `string` | JSON string that describes the credential (user id, credential id, public key, sign counter) as serialized by a previous registration. |

**Remarks**

Use this overload to restore credentials previously persisted by the application (for example from a database) into the in-memory store used by the Relying Party, typically during server startup.

This overload is a convenience when credentials are stored as JSON blobs. The JSON is parsed internally and converted to a `TsgcWebAuthn_CredentialRecord` before being added to the store.

### DoProcessHTTP

Entry point of the HTTP pipeline; dispatches WebAuthn registration, authentication and authorization requests.

```csharp
bool DoProcessHTTP(TsgcWSConnection aConnection, List<string> aHeaders);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aConnection` | `TsgcWSConnection` | Active HTTP/WebSocket connection that received the request. |
| `aHeaders` | `List<string>` | Raw HTTP request headers (including the request line) forwarded from the host server. |

**Returns:** True when the request matched a WebAuthn endpoint and was fully processed; False when the request is not for WebAuthn and must be handled by the caller. (`bool`)

**Remarks**

Normally wired from the host server `OnCommandGet`/`OnCommandPost` (or equivalent HTTP API event). The method checks if the request targets a WebAuthn endpoint via `IsWebAuthnRequest` and, if so, builds the internal request/response objects and dispatches the registration or authentication flow.

### IsWebAuthnRequest

Returns True when the incoming URL path matches one of the configured WebAuthn endpoints.

```csharp
bool IsWebAuthnRequest(List<string> aHeaders);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aHeaders` | `List<string>` | Raw HTTP request headers (including the request line) from which the URL path is extracted. |

**Returns:** True when the request URL targets one of the paths configured in `EndpointsOptions` (registration, authentication, verify, webauthn.js, ...); False otherwise. (`bool`)

**Remarks**

Useful when the host server must decide whether to delegate the request to the WebAuthn component or keep its own handling. `DoProcessHTTP` calls this method internally before starting the registration or authentication flow.

### IsWebAuthnTokenValid

Checks whether the WebAuthn bearer token supplied by the client is still valid for the given connection.

```csharp
bool IsWebAuthnTokenValid(TsgcWSConnection aConnection, List<string> aHeaders);
bool IsWebAuthnTokenValid(TsgcWSConnection aConnection, string aToken);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aConnection` | `TsgcWSConnection` | Connection whose authorization token must be checked. |
| `aHeaders` | `List<string>` | Raw HTTP request headers; the bearer token is extracted from the `Authorization` header. |
| `aToken` | `string` | Bearer token string previously issued by the server during a successful authentication. |

**Returns:** True when the token is present, well-formed and has not expired; False otherwise. True when the token is known, bound to the connection and not expired; False otherwise. (`bool`)

**Remarks**

Use this overload from HTTP pipelines where the headers are available. The token is the bearer previously returned to the client by a successful authentication flow (see WebAuthn Authorization).

Use this overload in WebSocket pipelines or whenever the token has already been extracted from the request (for example from a query string parameter or a subprotocol).

### IsWebAuthnUnauthorized

Returns True when the connection is not authorized and a 401 response must be sent.

```csharp
bool IsWebAuthnUnauthorized(TsgcWSConnection aConnection);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aConnection` | `TsgcWSConnection` | Connection whose authorization state must be inspected. |

**Returns:** True when the connection has no valid WebAuthn token (or the token has expired) and the request must be rejected with HTTP 401; False when the connection is authorized. (`bool`)

**Remarks**

Helper used by the server pipeline to decide whether to emit the standard 401 Unauthorized response and fire the `OnWebAuthnUnauthorized` event. Can also be called from user code to gate access to protected resources.

### ValidateAuthenticationOptions

Parses the authenticator data, client data and signature and authenticates the user against the stored credential.

```csharp
string ValidateAuthenticationOptions(string aPayload);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aPayload` | `string` | JSON payload returned by the client `navigator.credentials.get()` call containing the credential id, `authenticatorData`, `clientDataJSON` and signature. |

**Remarks**

Performs full WebAuthn-spec verification: challenge, origin and Relying Party id checks, user-presence/user-verification flags, sign-counter monotonicity and signature verification using the public key of the stored credential. Fires `OnWebAuthnAuthenticationSuccessful` on success and `OnWebAuthnAuthenticationError` on failure. Call this method manually only when driving authentication outside the built-in HTTP endpoint.

### ValidateRegistrationOptions

Parses the client attestation payload and validates a new credential registration per the WebAuthn specification.

```csharp
string ValidateRegistrationOptions(string aPayload);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aPayload` | `string` | JSON payload returned by the client `navigator.credentials.create()` call containing the `attestationObject` and `clientDataJSON`. |

**Remarks**

Decodes the CBOR `attestationObject`, verifies the attestation statement according to the enabled formats (packed, tpm, android-key, android-safetynet, fido-u2f, apple, none), extracts the credential id and public key and stores them in the credential repository. Fires `OnWebAuthnRegistrationValidateCertificate`, `OnWebAuthnRegistrationValidateCredentialId`, `OnWebAuthnRegistrationSuccessful` and `OnWebAuthnRegistrationError` as appropriate. Call this method manually only when driving registration outside the built-in HTTP endpoint.

