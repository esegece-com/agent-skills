# TsgcSAMLServiceProvider

unit: sgcAuth_SAML_SP
Edition: Enterprise

Add `sgcAuth_SAML_SP` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

