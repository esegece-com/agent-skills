# TsgcSAMLServiceProvider

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAuth_SAML_SP

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

SAML 2.0 Web Browser SSO service provider: AuthnRequest, SP metadata and validation of the signed IdP response.

**TsgcSAMLServiceProvider** adds SAML 2.0 single sign-on to your web applications. It implements the service provider (SP) side of the SAML 2.0 Web Browser SSO profile: it creates the **AuthnRequest** sent to the identity provider (IdP), publishes the service provider metadata and validates the signed **Response** that the browser posts back to the Assertion Consumer Service (ACS) URL.

The component is not an HTTP server. Host the login, ACS and metadata URLs in any HTTP server, for example **TsgcWebSocketHTTPServer** or a **TsgcHTTPServer**, and call the component from the request handler. It works with Microsoft Entra ID, Okta, AD FS, Google Workspace, Keycloak and any other SAML 2.0 identity provider.

### Availability

TsgcSAMLServiceProvider is included in **sgcWebSockets Enterprise** and in the **sgcAuth** pack. The unit is `sgcAuth_SAML_SP`. The validation result is returned in a TsgcSAMLResult object.

### SP-initiated sign in, step by step

1. **Configure the service provider.** Set **EntityID** (the unique name of your application, usually the metadata URL) and **AssertionConsumerServiceURL** (the https URL where the IdP posts the response). Serve **GetMetadata** and register it in the identity provider.
2. **Configure the identity provider.** Call **LoadIdPMetadata** with the IdP metadata, or set **IdPEntityID**, **IdPSSOURL** and **IdPCertificates** by hand.
3. **Send the AuthnRequest.** When an anonymous user opens the login URL, call **GetAuthnRequestRedirectURL** and answer with a 302 redirect (HTTP-Redirect binding), or return the HTML page of **GetAuthnRequestPostForm**, which posts the request to the IdP (HTTP-POST binding).
4. **Keep the request id.** Both methods return the id of the new AuthnRequest in `aRequestID`. Store it on the server, for example in a list keyed by a random RelayState value or by the session cookie. Remove it when the response arrives, so every request can be answered only once.
5. **Process the response at the ACS URL.** The browser posts the form fields `SAMLResponse` and `RelayState`. Look up the stored request id and call **ProcessResponse**. When it returns True the user is authenticated: read **NameID**, **SessionIndex** and **Attributes** from the TsgcSAMLResult and create your own session. When it returns False, **ErrorMessage** tells why and **OnSAMLError** fires.

The RelayState is not covered by the signature of the IdP. Use it only as a key to find your own pending request, never as a URL to redirect to without checking it.

### Configure the identity provider

The easiest way is the metadata document of the IdP. **LoadIdPMetadata** reads the entity ID, the `SingleSignOnService` URL (HTTP-Redirect preferred, HTTP-POST otherwise) and every signing certificate, and fills **IdPEntityID**, **IdPSSOURL**, **IdPSSOBinding** and **IdPCertificates**. Download the metadata over https with any HTTP client, or save it to a file. When the document is an `EntitiesDescriptor` with several entities, pass the entity ID of the IdP in the second parameter.

Without metadata, set the same properties by hand with the values shown in the IdP console:

Notes for the most common identity providers. In all of them the two values to register are the **SP Entity ID** (**EntityID**) and the **ACS URL** (**AssertionConsumerServiceURL**). Keep assertion encryption disabled, encrypted assertions are not supported.

- **Microsoft Entra ID.** Enterprise applications, New application, Create your own application (non-gallery). In Single sign-on choose SAML and upload the SP metadata, or fill Identifier (Entity ID) and Reply URL (Assertion Consumer Service URL). Assign users or groups. Load the App Federation Metadata Url shown in SAML Certificates. Entra ID signs the assertion with RSA-SHA256 by default. The attributes use claim URIs as names, for example `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress`.
- **Okta.** Applications, Create App Integration, SAML 2.0. Single sign-on URL is the ACS URL (keep "Use this for Recipient URL and Destination URL" checked) and Audience URI is the SP Entity ID. Choose the Name ID format and add attribute statements such as email, firstName and lastName. Assign people or groups and load the Metadata URL of the Sign On tab.
- **AD FS.** Add a claims aware Relying Party Trust and import the SP metadata file, or enter the SAML 2.0 WebSSO URL (the ACS URL) and the relying party identifier (the SP Entity ID) by hand. AD FS only accepts https endpoints. Add a claim rule that sends a Name ID, for example "Send LDAP Attributes as Claims" (E-Mail-Addresses to E-Mail Address) followed by "Transform an Incoming Claim" (E-Mail Address to Name ID). The IdP metadata is at `https://<adfs-host>/FederationMetadata/2007-06/FederationMetadata.xml`.
- **Google Workspace.** In the Admin console open Apps, Web and mobile apps, Add app, Add custom SAML app. Download the IdP metadata on the Google Identity Provider details page. On the Service provider details page enter the ACS URL and the Entity ID and choose the Name ID format and value (for example EMAIL and Primary email). Turn the app on for the users in User access.
- **Keycloak.** Create a client of type SAML whose Client ID is the SP Entity ID (or import the SP metadata) and set the ACS URL in the valid redirect URIs or the Assertion Consumer Service POST Binding URL. Keycloak signs the whole document by default: enable Sign assertions too, because **WantAssertionsSigned** is True by default. When Client signature required is enabled, set **SignAuthnRequests**, **SPCertificate** and **SPPrivateKey**, or disable that option. The IdP metadata is at `https://<host>/realms/<realm>/protocol/saml/descriptor`.

### Example: service provider hosted in an HTTP server

A complete service provider with three endpoints: `/saml/metadata` returns the SP metadata, `/saml/login` sends the AuthnRequest and `/saml/acs` validates the response. `CreateUserSession` and `WriteToLog` stand for your own code. In production remove the pending requests which have not been answered after a few minutes.

### Security checks performed by ProcessResponse

A response is accepted only when every check passes. The first failure stops the validation and its reason is returned in **ErrorMessage**.

- **Safe XML parsing.** The response must be valid Base64 and valid XML. `DOCTYPE` declarations are rejected (no DTD, no external entities) and the size and nesting depth of the document are limited.
- **Status.** The root element must be a SAML 2.0 `samlp:Response` with the status `Success`. Any other status is reported with the status code and message of the IdP.
- **Signature.** The Response or the Assertion must be signed and, with **WantAssertionsSigned** (the default), the Assertion must carry its own signature. Signatures are verified only against the certificates in **IdPCertificates**: a certificate embedded in the message (`KeyInfo`) is never trusted. Supported algorithms are RSA-SHA256, RSA-SHA384 and RSA-SHA512 with exclusive XML canonicalization.
- **SHA-1 disabled by default.** RSA-SHA1 signatures and SHA-1 digests are rejected unless **AllowSHA1** is True.
- **Signature wrapping protection.** The response must contain exactly one Assertion, as a direct child of the Response. The signature must reference the ID of the signed element, that ID must be unique in the document, and after the verification only the element covered by the signature is read.
- **Issuer.** The Issuer of the Assertion, and of the Response when present, must be **IdPEntityID**.
- **Destination and recipient.** The Destination of the Response, when present, and the Recipient of the bearer `SubjectConfirmationData` must be **AssertionConsumerServiceURL**.
- **Audience.** The Assertion must have at least one `AudienceRestriction` and every one of them must contain **EntityID**.
- **Time window.** `NotBefore` and `NotOnOrAfter` of the Conditions and of the bearer confirmation, and `SessionNotOnOrAfter` of the AuthnStatement, are checked against the current UTC time with a tolerance of **ClockSkew** seconds. The bearer confirmation must have a `NotOnOrAfter`. Set **MaxAssertionAge** to also limit the age of the Assertion.
- **InResponseTo.** The Response and the bearer confirmation must answer the request id passed in `aExpectedRequestID`. Unsolicited (IdP-initiated) responses are rejected unless **AllowIdPInitiated** is True, and then they must not contain an InResponseTo.
- **Single assertion.** Responses with several assertions, with an `EncryptedAssertion` or with an encrypted NameID are rejected.
- **Replay cache.** The ID of every accepted Assertion is kept until the Assertion expires. The same Assertion posted a second time is rejected. The cache is thread safe and lives in memory in the component. When several servers share the sign in, descend from the component and override the protected virtual method `DoAddToReplayCache` to keep the IDs in a shared store.

### OpenSSL 3

The XML signatures of the IdP are verified with OpenSSL, and OpenSSL signs the AuthnRequests when **SignAuthnRequests** is enabled. **OpenSSL_Options.APIVersion** is `oslAPI_3_0` by default: deploy the OpenSSL 3 libraries (`libcrypto-3.dll` and `libssl-3.dll` on Windows) with the application.

### Limitations

- Encrypted assertions (`EncryptedAssertion`) and encrypted identifiers (`EncryptedID`) are not supported. Disable assertion encryption in the IdP.
- Single Logout (SLO) is not implemented. **SessionIndex** is returned so the application can implement its own logout.
- The HTTP-Artifact binding is not supported. The AuthnRequest uses the HTTP-Redirect or HTTP-POST binding and the ACS accepts the HTTP-POST binding.
- Signed AuthnRequests are only available with the HTTP-Redirect binding (RSA-SHA256).
- Only RSA signatures are verified.

### Demo

The demo **Demos\Delphi\Auth\09.SAML_Service_Provider** runs a complete service provider on a TsgcWebSocketHTTPServer, loads the IdP metadata from a URL or a file and signs users in with mocksaml.com, Microsoft Entra ID, Okta or AD FS.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool AllowIdPInitiated { get; set; }` | `bool` | Accepts unsolicited responses started by the identity provider. |
| `bool AllowSHA1 { get; set; }` | `bool` | Accepts RSA-SHA1 signatures and SHA-1 digests. |
| `string AssertionConsumerServiceURL { get; set; }` | `string` | URL of the Assertion Consumer Service where the IdP posts the SAML response. |
| `int ClockSkew { get; set; }` | `int` | Tolerance in seconds for the clock difference between the IdP and this server. |
| `string EntityID { get; set; }` | `string` | Unique identifier of the service provider (SP Entity ID). |
| `List<string> IdPCertificates { get; set; }` | `List<string>` | Trusted signing certificates of the identity provider. |
| `string IdPEntityID { get; set; }` | `string` | Entity ID of the identity provider, the expected Issuer of the responses. |
| `TsgcSAMLBinding IdPSSOBinding { get; set; }` | [TsgcSAMLBinding](../types/TsgcSAMLBinding.md) | Binding of the IdP single sign-on URL: HTTP-Redirect or HTTP-POST. |
| `string IdPSSOURL { get; set; }` | `string` | Single sign-on URL of the identity provider, destination of the AuthnRequests. |
| `string LastError { get; }` | `string` | |
| `int MaxAssertionAge { get; set; }` | `int` | Maximum age in seconds of an Assertion, measured from its IssueInstant. |
| `string NameIDFormat { get; set; }` | `string` | Name identifier format requested in the AuthnRequest and published in the metadata. |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `TsgcSocketOpenSSL_Options OpenSSL_Options { get; set; }` | [TsgcSocketOpenSSL_Options](../types/TsgcSocketOpenSSL_Options.md) | OpenSSL version and library path used to verify and create signatures. |
| `bool QueueMessages { get; set; }` | `bool` | |
| `string SPCertificate { get; set; }` | `string` | PEM certificate of the service provider, published in the metadata. |
| `string SPPrivateKey { get; set; }` | `string` | PEM RSA private key used to sign the AuthnRequests. |
| `bool SignAuthnRequests { get; set; }` | `bool` | Signs the AuthnRequests sent with the HTTP-Redirect binding. |
| `bool WantAssertionsSigned { get; set; }` | `bool` | Requires the Assertion itself to carry a valid signature. |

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
| `OnSAMLError` | [TsgcSAMLErrorEvent](../types/TsgcSAMLErrorEvent.md) | Fires when ProcessResponse rejects a SAML response. |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void ClearReplayCache()` | `void` | Removes every assertion ID from the replay cache. |
| `void Dispose()` | `void` | |
| `string GetAuthnRequestPostForm(string aRelayState, out string aRequestID)` | `string` | Creates an AuthnRequest and returns an HTML page that posts it to the IdP. |
| `string GetAuthnRequestRedirectURL(string aRelayState, out string aRequestID)` | `string` | Creates an AuthnRequest and returns the IdP URL for the HTTP-Redirect binding. |
| `string GetMetadata()` | `string` | Returns the SAML metadata of the service provider. |
| `void LoadIdPMetadata(string aXML, string aEntityID)` | `void` | Configures the identity provider from its SAML metadata document. |
| `bool ProcessResponse(string aSAMLResponse, string aRelayState, string aExpectedRequestID, TsgcSAMLResult aResult)` | `bool` | Validates the SAML response posted to the ACS URL and returns the authenticated user. |
| `void QueueClear()` | `void` | |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |

## Method details

### ClearReplayCache

Removes every assertion ID from the replay cache.

```csharp
void ClearReplayCache();
```

**Remarks**

The cache removes expired IDs by itself, so this method is rarely needed. After calling it, an assertion which has already been used could be accepted again while it is still valid.

### GetAuthnRequestPostForm

Creates an AuthnRequest and returns an HTML page that posts it to the IdP.

```csharp
string GetAuthnRequestPostForm(string aRelayState, out string aRequestID);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aRelayState` | `string` | Opaque value returned by the IdP together with the response. Optional. |
| `aRequestID` | `out string` | ID of the new AuthnRequest. Store it and pass it to **ProcessResponse**. |

**Returns:** A UTF-8 HTML document with a form that is submitted automatically to **IdPSSOURL** (`string`). (`string`)

**Remarks**

HTTP-POST binding: return the page with the content type `text/html; charset=utf-8`. The form contains the Base64 `SAMLRequest` and the `RelayState`, and a Continue button for browsers without JavaScript. The request is not signed: an `EsgcSAMLError` exception is raised when **SignAuthnRequests** is True.

### GetAuthnRequestRedirectURL

Creates an AuthnRequest and returns the IdP URL for the HTTP-Redirect binding.

```csharp
string GetAuthnRequestRedirectURL(string aRelayState, out string aRequestID);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aRelayState` | `string` | Opaque value returned by the IdP together with the response. Optional, pass an empty string to omit it. |
| `aRequestID` | `out string` | ID of the new AuthnRequest. Store it and pass it to **ProcessResponse**. |

**Returns:** **IdPSSOURL** with the `SAMLRequest` (deflated, Base64 and URL encoded), `RelayState` and, with **SignAuthnRequests**, `SigAlg` and `Signature` query parameters (`string`). (`string`)

**Remarks**

Answer the browser with a 302 redirect to the returned URL. The request id is a new random value for every call and the request asks the IdP to answer with the HTTP-POST binding to **AssertionConsumerServiceURL**. **EntityID**, **AssertionConsumerServiceURL** and **IdPSSOURL** are required, otherwise an `EsgcSAMLError` exception is raised.

### GetMetadata

Returns the SAML metadata of the service provider.

```csharp
string GetMetadata();
```

**Returns:** An `EntityDescriptor` XML document (`string`). (`string`)

**Remarks**

The document contains **EntityID**, an `SPSSODescriptor` with `AuthnRequestsSigned` and `WantAssertionsSigned`, the signing certificate from **SPCertificate** when it is set, the **NameIDFormat** and the **AssertionConsumerServiceURL** with the HTTP-POST binding. Serve it with the content type `application/xml` or save it to a file, and import it in the identity provider.

### LoadIdPMetadata

Configures the identity provider from its SAML metadata document.

```csharp
void LoadIdPMetadata(string aXML, string aEntityID);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aXML` | `string` | Metadata XML of the IdP: an `EntityDescriptor` or an `EntitiesDescriptor`. |
| `aEntityID` | `string` | Entity ID of the IdP to select when the document contains several entities. Optional when it contains only one. |

**Remarks**

Reads the SAML 2.0 `IDPSSODescriptor` of the entity and sets **IdPEntityID**, **IdPSSOURL** and **IdPSSOBinding** (HTTP-Redirect preferred over HTTP-POST), and replaces **IdPCertificates** with the certificates of the `KeyDescriptor` elements whose use is `signing` or not specified. An `EsgcSAMLError` exception is raised when the document is not valid or has no SSO URL or no signing certificate.

The metadata is the source of trust of the whole sign in: download it over https from the IdP, or from a file provided by the IdP administrator.

### ProcessResponse

Validates the SAML response posted to the ACS URL and returns the authenticated user.

```csharp
bool ProcessResponse(string aSAMLResponse, string aRelayState, string aExpectedRequestID, TsgcSAMLResult aResult);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aSAMLResponse` | `string` | Value of the `SAMLResponse` form field (Base64). |
| `aRelayState` | `string` | Value of the `RelayState` form field. It is only copied to **aResult.RelayState**. |
| `aExpectedRequestID` | `string` | ID of the AuthnRequest this response must answer. Empty for an IdP-initiated response, which is only accepted with **AllowIdPInitiated**. |
| `aResult` | `TsgcSAMLResult` | Object created by the caller that receives the result. It is cleared first. |

**Returns:** True when the response is valid and the user is authenticated (`Boolean`). (`bool`)

**Remarks**

Runs all the security checks described in the component overview: signature with the trusted **IdPCertificates**, signature wrapping protection, issuer, destination, recipient, audience, time window with **ClockSkew**, InResponseTo, single assertion and replay cache. On success the identity fields of TsgcSAMLResult are filled. On failure the method returns False, **aResult.ErrorMessage** contains the reason and **OnSAMLError** fires. The method does not raise exceptions for invalid responses and it can be called from several server threads at the same time.

**EntityID**, **AssertionConsumerServiceURL**, **IdPEntityID** and **IdPCertificates** must be configured.

