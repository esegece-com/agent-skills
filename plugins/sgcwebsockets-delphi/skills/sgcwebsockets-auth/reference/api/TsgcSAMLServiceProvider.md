# TsgcSAMLServiceProvider

unit: sgcAuth_SAML_SP
Edition: Enterprise

Add `sgcAuth_SAML_SP` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

```pascal
oSAML.IdPEntityID := 'https://sts.windows.net/00000000-0000-0000-0000-000000000000/';
oSAML.IdPSSOURL := 'https://login.microsoftonline.com/00000000-0000-0000-0000-000000000000/saml2';
oSAML.IdPSSOBinding := samlbHTTPRedirect;
// ... one certificate per item: a PEM or the Base64 body of the certificate
oSAML.IdPCertificates.Text := LoadIdPSigningCertificate;
```

Notes for the most common identity providers. In all of them the two values to register are the **SP Entity ID** (**EntityID**) and the **ACS URL** (**AssertionConsumerServiceURL**). Keep assertion encryption disabled, encrypted assertions are not supported.

- **Microsoft Entra ID.** Enterprise applications, New application, Create your own application (non-gallery). In Single sign-on choose SAML and upload the SP metadata, or fill Identifier (Entity ID) and Reply URL (Assertion Consumer Service URL). Assign users or groups. Load the *App Federation Metadata Url* shown in SAML Certificates. Entra ID signs the assertion with RSA-SHA256 by default. The attributes use claim URIs as names, for example `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress`.
- **Okta.** Applications, Create App Integration, SAML 2.0. Single sign-on URL is the ACS URL (keep "Use this for Recipient URL and Destination URL" checked) and Audience URI is the SP Entity ID. Choose the Name ID format and add attribute statements such as email, firstName and lastName. Assign people or groups and load the Metadata URL of the Sign On tab.
- **AD FS.** Add a claims aware Relying Party Trust and import the SP metadata file, or enter the SAML 2.0 WebSSO URL (the ACS URL) and the relying party identifier (the SP Entity ID) by hand. AD FS only accepts https endpoints. Add a claim rule that sends a Name ID, for example "Send LDAP Attributes as Claims" (E-Mail-Addresses to E-Mail Address) followed by "Transform an Incoming Claim" (E-Mail Address to Name ID). The IdP metadata is at `https://<adfs-host>/FederationMetadata/2007-06/FederationMetadata.xml`.
- **Google Workspace.** In the Admin console open Apps, Web and mobile apps, Add app, Add custom SAML app. Download the IdP metadata on the Google Identity Provider details page. On the Service provider details page enter the ACS URL and the Entity ID and choose the Name ID format and value (for example EMAIL and Primary email). Turn the app on for the users in User access.
- **Keycloak.** Create a client of type SAML whose Client ID is the SP Entity ID (or import the SP metadata) and set the ACS URL in the valid redirect URIs or the Assertion Consumer Service POST Binding URL. Keycloak signs the whole document by default: enable *Sign assertions* too, because **WantAssertionsSigned** is True by default. When *Client signature required* is enabled, set **SignAuthnRequests**, **SPCertificate** and **SPPrivateKey**, or disable that option. The IdP metadata is at `https://<host>/realms/<realm>/protocol/saml/descriptor`.

### Example: service provider hosted in an HTTP server

A complete service provider with three endpoints: `/saml/metadata` returns the SP metadata, `/saml/login` sends the AuthnRequest and `/saml/acs` validates the response. `CreateUserSession` and `WriteToLog` stand for your own code. In production remove the pending requests which have not been answered after a few minutes.

```pascal
uses
  SysUtils, Classes, SyncObjs, IdContext, IdCustomHTTPServer,
  sgcWebSocket, sgcWebSocket_Types, sgcAuth_SAML_SP;

type
  TMyApp = class
  private
    FLock: TCriticalSection;
    FPending: TStringList; // RelayState=RequestID of the pending AuthnRequests
    FSAML: TsgcSAMLServiceProvider;
    FServer: TsgcWebSocketHTTPServer;
    function NewRelayState: string;
    function TakeRequestID(const aRelayState: string): string;
    procedure OnCommandGet(AContext: TIdContext;
      ARequestInfo: TIdHTTPRequestInfo; AResponseInfo: TIdHTTPResponseInfo);
    procedure OnSAMLError(Sender: TObject; const aError: string);
  public
    constructor Create;
    destructor Destroy; override;
  end;

constructor TMyApp.Create;
var
  oXML: TStringList;
begin
  FLock := TCriticalSection.Create;
  FPending := TStringList.Create;

  // ... service provider identity, published by GetMetadata
  FSAML := TsgcSAMLServiceProvider.Create(nil);
  FSAML.EntityID := 'https://app.example.com/saml/metadata';
  FSAML.AssertionConsumerServiceURL := 'https://app.example.com/saml/acs';
  FSAML.OpenSSL_Options.APIVersion := oslAPI_3_0;
  FSAML.OnSAMLError := OnSAMLError;

  // ... identity provider: entity ID, SSO URL and signing certificates
  oXML := TStringList.Create;
  try
    oXML.LoadFromFile('idp-metadata.xml');
    FSAML.LoadIdPMetadata(oXML.Text);
  finally
    oXML.Free;
  end;

  // ... https server that hosts /saml/metadata, /saml/login and /saml/acs
  FServer := TsgcWebSocketHTTPServer.Create(nil);
  FServer.Port := 443;
  FServer.SSL := True;
  FServer.SSLOptions.Port := 443;
  FServer.SSLOptions.CertFile := 'app.pem';
  FServer.SSLOptions.KeyFile := 'app.pem';
  FServer.SSLOptions.OpenSSL_Options.APIVersion := oslAPI_3_0;
  FServer.OnCommandGet := OnCommandGet;
  FServer.Active := True;
end;

destructor TMyApp.Destroy;
begin
  FServer.Active := False;
  FServer.Free;
  FSAML.Free;
  FPending.Free;
  FLock.Free;
  inherited;
end;

function TMyApp.NewRelayState: string;
var
  vGUID: TGUID;
begin
  CreateGUID(vGUID);
  Result := GUIDToString(vGUID);
end;

function TMyApp.TakeRequestID(const aRelayState: string): string;
var
  i: Integer;
begin
  // ... every AuthnRequest can be answered only once
  Result := '';
  FLock.Acquire;
  try
    i := FPending.IndexOfName(aRelayState);
    if (aRelayState <> '') and (i > -1) then
    begin
      Result := FPending.Values[aRelayState];
      FPending.Delete(i);
    end;
  finally
    FLock.Release;
  end;
end;

procedure TMyApp.OnCommandGet(AContext: TIdContext;
  ARequestInfo: TIdHTTPRequestInfo; AResponseInfo: TIdHTTPResponseInfo);
var
  vRelayState, vRequestID: string;
  oResult: TsgcSAMLResult;
begin
  if ARequestInfo.Document = '/saml/metadata' then
  begin
    // ... import this document in the identity provider
    AResponseInfo.ContentType := 'application/xml; charset=utf-8';
    AResponseInfo.ContentText := FSAML.GetMetadata;
  end
  else if ARequestInfo.Document = '/saml/login' then
  begin
    // ... 1. AuthnRequest: redirect the browser to the IdP
    vRelayState := NewRelayState;
    AResponseInfo.Redirect(FSAML.GetAuthnRequestRedirectURL(vRelayState,
      vRequestID));
    // ... 2. keep the request id to check InResponseTo later
    FLock.Acquire;
    try
      FPending.Add(vRelayState + '=' + vRequestID);
    finally
      FLock.Release;
    end;
  end
  else if (ARequestInfo.Document = '/saml/acs') and
    SameText(ARequestInfo.Command, 'POST') then
  begin
    // ... 3. the IdP posts SAMLResponse and RelayState to the ACS URL
    vRelayState := ARequestInfo.Params.Values['RelayState'];
    vRequestID := TakeRequestID(vRelayState);
    if vRequestID = '' then
    begin
      AResponseInfo.ResponseNo := 400;
      AResponseInfo.ContentText := 'Unknown or expired sign in request.';
      Exit;
    end;
    oResult := TsgcSAMLResult.Create;
    try
      if FSAML.ProcessResponse(ARequestInfo.Params.Values['SAMLResponse'],
        vRelayState, vRequestID, oResult) then
      begin
        // ... 4. the user is authenticated
        CreateUserSession(AResponseInfo, oResult.NameID,
          oResult.Attributes.Values['http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress'],
          oResult.SessionIndex);
        AResponseInfo.Redirect('/');
      end
      else
      begin
        // ... the reason is in oResult.ErrorMessage, log it, do not show it
        AResponseInfo.ResponseNo := 403;
        AResponseInfo.ContentText := 'Sign in failed.';
      end;
    finally
      oResult.Free;
    end;
  end
  else
    AResponseInfo.ResponseNo := 404;
end;

procedure TMyApp.OnSAMLError(Sender: TObject; const aError: string);
begin
  WriteToLog('SAML: ' + aError);
end;
```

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

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `AllowIdPInitiated: Boolean` | `Boolean` | `__property bool AllowIdPInitiated;` | Accepts unsolicited responses started by the identity provider. |
| `AllowSHA1: Boolean` | `Boolean` | `__property bool AllowSHA1;` | Accepts RSA-SHA1 signatures and SHA-1 digests. |
| `AssertionConsumerServiceURL: string` | `string` | `__property UnicodeString AssertionConsumerServiceURL;` | URL of the Assertion Consumer Service where the IdP posts the SAML response. |
| `ClockSkew: Integer` | `Integer` | `__property int ClockSkew;` | Tolerance in seconds for the clock difference between the IdP and this server. |
| `EntityID: string` | `string` | `__property UnicodeString EntityID;` | Unique identifier of the service provider (SP Entity ID). |
| `IdPCertificates: TStrings` | `TStrings` | `__property TStrings * IdPCertificates;` | Trusted signing certificates of the identity provider. |
| `IdPEntityID: string` | `string` | `__property UnicodeString IdPEntityID;` | Entity ID of the identity provider, the expected Issuer of the responses. |
| `IdPSSOBinding: TsgcSAMLBinding` | [TsgcSAMLBinding](../types/TsgcSAMLBinding.md) | `__property TsgcSAMLBinding IdPSSOBinding;` | Binding of the IdP single sign-on URL: HTTP-Redirect or HTTP-POST. |
| `IdPSSOURL: string` | `string` | `__property UnicodeString IdPSSOURL;` | Single sign-on URL of the identity provider, destination of the AuthnRequests. |
| `MaxAssertionAge: Integer` | `Integer` | `__property int MaxAssertionAge;` | Maximum age in seconds of an Assertion, measured from its IssueInstant. |
| `NameIDFormat: string` | `string` | `__property UnicodeString NameIDFormat;` | Name identifier format requested in the AuthnRequest and published in the metadata. |
| `OpenSSL_Options: TsgcSocketOpenSSL_Options` | [TsgcSocketOpenSSL_Options](../types/TsgcSocketOpenSSL_Options.md) | `__property TsgcSocketOpenSSL_Options * OpenSSL_Options;` | OpenSSL version and library path used to verify and create signatures. |
| `SignAuthnRequests: Boolean` | `Boolean` | `__property bool SignAuthnRequests;` | Signs the AuthnRequests sent with the HTTP-Redirect binding. |
| `SPCertificate: string` | `string` | `__property UnicodeString SPCertificate;` | PEM certificate of the service provider, published in the metadata. |
| `SPPrivateKey: string` | `string` | `__property UnicodeString SPPrivateKey;` | PEM RSA private key used to sign the AuthnRequests. |
| `WantAssertionsSigned: Boolean` | `Boolean` | `__property bool WantAssertionsSigned;` | Requires the Assertion itself to carry a valid signature. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnSAMLError: TsgcSAMLErrorEvent` | [TsgcSAMLErrorEvent](../types/TsgcSAMLErrorEvent.md) | `__property TsgcSAMLErrorEvent OnSAMLError;` | Fires when ProcessResponse rejects a SAML response. |

## Methods

Delphi

```pascal
procedure ClearReplayCache;
function GetAuthnRequestPostForm(const aRelayState: string; out aRequestID: string): string;
function GetAuthnRequestRedirectURL(const aRelayState: string; out aRequestID: string): string;
function GetMetadata: string;
procedure LoadIdPMetadata(const aXML: string; const aEntityID: string = '');
function ProcessResponse(const aSAMLResponse, aRelayState, aExpectedRequestID: string; aResult: TsgcSAMLResult): Boolean;
```

C++Builder

```cpp
void __fastcall ClearReplayCache();
UnicodeString __fastcall GetAuthnRequestPostForm(const UnicodeString aRelayState, UnicodeString &aRequestID);
UnicodeString __fastcall GetAuthnRequestRedirectURL(const UnicodeString aRelayState, UnicodeString &aRequestID);
UnicodeString __fastcall GetMetadata();
void __fastcall LoadIdPMetadata(const UnicodeString aXML, const UnicodeString aEntityID = '');
bool __fastcall ProcessResponse(const UnicodeString aSAMLResponse, const UnicodeString aRelayState, const UnicodeString aExpectedRequestID, TsgcSAMLResult * aResult);
```

| Methods | Description |
| --- | --- |
| `ClearReplayCache` | Removes every assertion ID from the replay cache. |
| `GetAuthnRequestPostForm` | Creates an AuthnRequest and returns an HTML page that posts it to the IdP. |
| `GetAuthnRequestRedirectURL` | Creates an AuthnRequest and returns the IdP URL for the HTTP-Redirect binding. |
| `GetMetadata` | Returns the SAML metadata of the service provider. |
| `LoadIdPMetadata` | Configures the identity provider from its SAML metadata document. |
| `ProcessResponse` | Validates the SAML response posted to the ACS URL and returns the authenticated user. |

## Method details

### ClearReplayCache

Removes every assertion ID from the replay cache.

```pascal
procedure ClearReplayCache;
```

```cpp
void __fastcall ClearReplayCache();
```

**Remarks**

The cache removes expired IDs by itself, so this method is rarely needed. After calling it, an assertion which has already been used could be accepted again while it is still valid.

**Example**

```pascal
oSAML.ClearReplayCache;
```

### GetAuthnRequestPostForm

Creates an AuthnRequest and returns an HTML page that posts it to the IdP.

```pascal
function GetAuthnRequestPostForm(const aRelayState: string; out aRequestID: string): string;
```

```cpp
UnicodeString __fastcall GetAuthnRequestPostForm(const UnicodeString aRelayState, UnicodeString &aRequestID);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aRelayState` | `const string` | Opaque value returned by the IdP together with the response. Optional. |
| `aRequestID` | `out string` | ID of the new AuthnRequest. Store it and pass it to **ProcessResponse**. |

**Returns:** A UTF-8 HTML document with a form that is submitted automatically to **IdPSSOURL** (`string`).

**Remarks**

HTTP-POST binding: return the page with the content type `text/html; charset=utf-8`. The form contains the Base64 `SAMLRequest` and the `RelayState`, and a Continue button for browsers without JavaScript. The request is not signed: an `EsgcSAMLError` exception is raised when **SignAuthnRequests** is True.

**Example**

```pascal
AResponseInfo.ContentType := 'text/html; charset=utf-8';
AResponseInfo.ContentText := oSAML.GetAuthnRequestPostForm(vRelayState, vRequestID);
StorePendingRequest(vRelayState, vRequestID);
```

### GetAuthnRequestRedirectURL

Creates an AuthnRequest and returns the IdP URL for the HTTP-Redirect binding.

```pascal
function GetAuthnRequestRedirectURL(const aRelayState: string; out aRequestID: string): string;
```

```cpp
UnicodeString __fastcall GetAuthnRequestRedirectURL(const UnicodeString aRelayState, UnicodeString &aRequestID);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aRelayState` | `const string` | Opaque value returned by the IdP together with the response. Optional, pass an empty string to omit it. |
| `aRequestID` | `out string` | ID of the new AuthnRequest. Store it and pass it to **ProcessResponse**. |

**Returns:** **IdPSSOURL** with the `SAMLRequest` (deflated, Base64 and URL encoded), `RelayState` and, with **SignAuthnRequests**, `SigAlg` and `Signature` query parameters (`string`).

**Remarks**

Answer the browser with a 302 redirect to the returned URL. The request id is a new random value for every call and the request asks the IdP to answer with the HTTP-POST binding to **AssertionConsumerServiceURL**. **EntityID**, **AssertionConsumerServiceURL** and **IdPSSOURL** are required, otherwise an `EsgcSAMLError` exception is raised.

**Example**

```pascal
AResponseInfo.Redirect(oSAML.GetAuthnRequestRedirectURL(vRelayState, vRequestID));
StorePendingRequest(vRelayState, vRequestID);
```

### GetMetadata

Returns the SAML metadata of the service provider.

```pascal
function GetMetadata: string;
```

```cpp
UnicodeString __fastcall GetMetadata();
```

**Returns:** An `EntityDescriptor` XML document (`string`).

**Remarks**

The document contains **EntityID**, an `SPSSODescriptor` with `AuthnRequestsSigned` and `WantAssertionsSigned`, the signing certificate from **SPCertificate** when it is set, the **NameIDFormat** and the **AssertionConsumerServiceURL** with the HTTP-POST binding. Serve it with the content type `application/xml` or save it to a file, and import it in the identity provider.

**Example**

```pascal
AResponseInfo.ContentType := 'application/xml; charset=utf-8';
AResponseInfo.ContentText := oSAML.GetMetadata;
```

### LoadIdPMetadata

Configures the identity provider from its SAML metadata document.

```pascal
procedure LoadIdPMetadata(const aXML: string; const aEntityID: string = '');
```

```cpp
void __fastcall LoadIdPMetadata(const UnicodeString aXML, const UnicodeString aEntityID = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aXML` | `const string` | Metadata XML of the IdP: an `EntityDescriptor` or an `EntitiesDescriptor`. |
| `aEntityID` | `const string` | Entity ID of the IdP to select when the document contains several entities. Optional when it contains only one. |

**Remarks**

Reads the SAML 2.0 `IDPSSODescriptor` of the entity and sets **IdPEntityID**, **IdPSSOURL** and **IdPSSOBinding** (HTTP-Redirect preferred over HTTP-POST), and replaces **IdPCertificates** with the certificates of the `KeyDescriptor` elements whose use is `signing` or not specified. An `EsgcSAMLError` exception is raised when the document is not valid or has no SSO URL or no signing certificate.

The metadata is the source of trust of the whole sign in: download it over https from the IdP, or from a file provided by the IdP administrator.

**Example**

```pascal
oXML := TStringList.Create;
try
  oXML.LoadFromFile('idp-metadata.xml');
  oSAML.LoadIdPMetadata(oXML.Text);
finally
  oXML.Free;
end;
```

### ProcessResponse

Validates the SAML response posted to the ACS URL and returns the authenticated user.

```pascal
function ProcessResponse(const aSAMLResponse, aRelayState, aExpectedRequestID: string; aResult: TsgcSAMLResult): Boolean;
```

```cpp
bool __fastcall ProcessResponse(const UnicodeString aSAMLResponse, const UnicodeString aRelayState, const UnicodeString aExpectedRequestID, TsgcSAMLResult * aResult);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aSAMLResponse` | `const string` | Value of the `SAMLResponse` form field (Base64). |
| `aRelayState` | `const string` | Value of the `RelayState` form field. It is only copied to **aResult.RelayState**. |
| `aExpectedRequestID` | `const string` | ID of the AuthnRequest this response must answer. Empty for an IdP-initiated response, which is only accepted with **AllowIdPInitiated**. |
| `aResult` | `TsgcSAMLResult` | Object created by the caller that receives the result. It is cleared first. |

**Returns:** True when the response is valid and the user is authenticated (`Boolean`).

**Remarks**

Runs all the security checks described in the component overview: signature with the trusted **IdPCertificates**, signature wrapping protection, issuer, destination, recipient, audience, time window with **ClockSkew**, InResponseTo, single assertion and replay cache. On success the identity fields of TsgcSAMLResult are filled. On failure the method returns False, **aResult.ErrorMessage** contains the reason and **OnSAMLError** fires. The method does not raise exceptions for invalid responses and it can be called from several server threads at the same time.

**EntityID**, **AssertionConsumerServiceURL**, **IdPEntityID** and **IdPCertificates** must be configured.

**Example**

```pascal
oResult := TsgcSAMLResult.Create;
try
  if oSAML.ProcessResponse(ARequestInfo.Params.Values['SAMLResponse'],
    vRelayState, vRequestID, oResult) then
    CreateUserSession(oResult.NameID)
  else
    WriteToLog(oResult.ErrorMessage);
finally
  oResult.Free;
end;
```

