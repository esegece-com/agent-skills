# TsgcTSAClient

unit: sgcSign_TSA

Add `sgcSign_TSA` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcSign_TSA

RFC 3161 Timestamp Authority client. Requests timestamp tokens from a TSA server to prove that data existed at a specific time.

### Token Validation

The token is verified before **GetTimestampToken** returns it, so a signer that embeds the result embeds a token that has already been checked rather than one that is merely non-empty. Three things are required.

- The `messageImprint` inside the TSTInfo must carry the same hash algorithm and the same hashed message that were sent, so a token covering some other digest is refused instead of being embedded.
- The token signature must verify. It is checked over the DER re-encoding of the signed attributes, the `messageDigest` attribute must cover the TSTInfo the token actually carries, and the `sid` is deliberately not trusted: every certificate travelling in the token is tried and the signature decides which one signed it.
- The signing certificate must carry `id-kp-timeStamping` as a **critical** extended key usage, which is what RFC 3161 2.3 requires of a TSA certificate.

The response `PKIStatus` is read over its whole content length and anything other than `granted` or `grantedWithMods` is refused, and a token the parser cannot walk is a hard failure rather than something passed through unchecked.

**Note.** A token signed with **RSASSA-PSS** is not accepted at present. The signature check covers RSA PKCS#1 v1.5 and ECDSA, with SHA-1, SHA-256, SHA-384 or SHA-512, and a token signed with PSS is refused with an error naming the algorithm the client cannot verify, rather than embedded unverified. An authority that signs its tokens with PSS cannot be used until support for it arrives, which is planned.

**Upgrade note.** A timestamp authority whose certificate marks `id-kp-timeStamping` **non critical** is now refused, where its token used to be accepted. RFC 3161 requires that extension to be critical, but authorities do get it wrong, so an authority that worked before this change can stop working after it. The raised error names the reason. The fix is with the authority, or with choosing another one.

### Public TSA Servers

- http://timestamp.digicert.com
- http://timestamp.sectigo.com
- http://tsa.starfieldtech.com
- http://timestamp.entrust.net/TSS/RFC3161sha2TS

### Example

```pascal
var
  vTSA: TsgcTSAClient;
begin
  vTSA := TsgcTSAClient.Create(nil);
  try
    vTSA.URL := 'http://timestamp.digicert.com';
    vTSA.HashAlgorithm := haSHA256;
    vTSA.Timeout := 30000;
    // Assign to signer
    vSigner.TSAClient := vTSA;
  finally
    vTSA.Free;
  end;
end;
```

```cpp
TsgcTSAClient *vTSA = new TsgcTSAClient(NULL);
try {
    vTSA->URL = "http://timestamp.digicert.com";
    vTSA->HashAlgorithm = haSHA256;
    vTSA->Timeout = 30000;
    // Assign to signer
    vSigner->TSAClient = vTSA;
}
__finally {
    delete vTSA;
}
```

### Proxy and Client Certificate

A timestamp authority is often reached through a corporate gateway rather than directly. **HTTPOptions** covers that without any change to the signing code: an explicit proxy, the credentials it asks for, and the client certificate some gateways require before they will forward anything.

**Important.** `HTTPOptions.Proxy.Password` is marked as not stored: its value is never written into the form's `.dfm` file. The property still appears in the Object Inspector and can be assigned at design time or at run time, but the value is not streamed with the form and is therefore never compiled into the executable. A proxy password typed into the Object Inspector is lost when the form is saved, so assign it at run time as the sample below does. The same applies to every component that exposes these shared HTTP options.

```pascal
oTSA := TsgcTSAClient.Create(nil);
oTSA.URL := 'http://public-qlts.certum.pl/qts-17';

// the gateway, and the credentials it asks for
oTSA.HTTPOptions.Proxy.Mode := pxCustom;
oTSA.HTTPOptions.Proxy.URL := 'proxy.corp.local:8080';
oTSA.HTTPOptions.Proxy.Username := 'user';
oTSA.HTTPOptions.Proxy.Password := 'secret';

// the certificate the gateway authenticates the client with
oTSA.HTTPOptions.ClientCertificate.StoreName := 'MY';
oTSA.HTTPOptions.ClientCertificate.Thumbprint :=
  'B36EA4607AB24D51145604446C64CE9E7244E8D9';

// or let the machine settings decide, WPAD included
oTSA.HTTPOptions.Proxy.Mode := pxAutoDetect;
```

```cpp
TsgcTSAClient *oTSA = new TsgcTSAClient(NULL);
oTSA->URL = "http://public-qlts.certum.pl/qts-17";

// the gateway, and the credentials it asks for
oTSA->HTTPOptions->Proxy->Mode = pxCustom;
oTSA->HTTPOptions->Proxy->URL = "proxy.corp.local:8080";
oTSA->HTTPOptions->Proxy->Username = "user";
oTSA->HTTPOptions->Proxy->Password = "secret";

// the certificate the gateway authenticates the client with
oTSA->HTTPOptions->ClientCertificate->StoreName = "MY";
oTSA->HTTPOptions->ClientCertificate->Thumbprint =
  "B36EA4607AB24D51145604446C64CE9E7244E8D9";

// or let the machine settings decide, WPAD included
oTSA->HTTPOptions->Proxy->Mode = pxAutoDetect;
```

When the gateway needs something these settings cannot express, handle **OnHTTPRequest** instead: it hands you the request that was about to be sent, and setting `aHandled` to True with a filled response means the component sends nothing itself.

### Signed Requests

A signed request is the same RFC 3161 TimeStampReq, wrapped in a CMS SignedData structure and signed with a certificate the authority accepted beforehand. Some qualified authorities, in particular the Polish ones (Certum `qts10.clide.certum.pl` and PWPW Sigillum `tsa.sigillum.pl`), answer only a request presented this way and reject a plain one. `RequestFormat` keeps its default value `trfRFC3161`, the plain request every public TSA accepts, so nothing changes for anyone who does not need this.

To send a signed request, set `RequestFormat` to `trfCMS` and assign `KeyProvider`. Any key provider supported by the library can be used, so the same PKCS#11 token, PFX file, Windows certificate store entry or cloud key that signs documents can also sign the request. The signing certificate is read from the provider and travels inside the CMS structure, so the authority can match it against the certificate it registered.

The `signatureAlgorithm` written into the request's SignerInfo follows the key that signed it. An RSA key produces `rsaEncryption`, and an EC key produces `ecdsa-with-SHA1` (1.2.840.10045.4.1), `ecdsa-with-SHA256`, `ecdsa-with-SHA384` or `ecdsa-with-SHA512`, following `SignOptions.HashAlgorithm`, with the parameters field omitted, which is what RFC 3279 and RFC 5758 require and what an authority running a strict parser expects. Earlier versions encoded an explicit NULL there. Nothing has to be resent, because the request is built fresh on every call, and a request signed with an RSA key is unchanged byte for byte.

Signing the request is a second signing operation, additional to the one that signs the document. On a hardware token that does not cache its PIN, the PIN can therefore be asked twice for every timestamp, once for the request and once for the document.

#### SignOptions

The authorities that require a signed request do not publish the exact structure they expect. `SignOptions` exposes the parts that differ between them, so a request can be matched to a given authority by changing a property instead of waiting for a new build. The defaults match a real request/response capture against PWPW Sigillum's qts.sigillum.pl, HTTP 200 "Operation Okay": an attached `id-data` content holding the DER TimeStampReq, with the SignerInfo carrying no signed attributes at all, so the signature covers the TimeStampReq bytes directly. Set `IncludeSignedAttributes` to True for an authority that expects the more common shape instead, contentType and messageDigest, plus signingTime and signingCertificateV2 when those two are also on.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| HashAlgorithm | TsgcHashAlgorithm | haSHA256 | Digest used for digestAlgorithms, for the SignerInfo digestAlgorithm and for the messageDigest signed attribute. It is also the digest of the request signature, with or without IncludeSignedAttributes: the client sets it on a Windows certificate store, PEM, PFX or PKCS#11 key provider before signing and restores the provider's previous value afterwards. A provider with no hash setting, which is every cloud provider, signs with SHA-256 only, so any other value raises `EsgcTSAError` naming the provider. Earlier versions signed with the provider's own setting, so a request whose digest differed from it did not verify |
| Attached | Boolean | True | True carries the TimeStampReq as the CMS content, False leaves it out and signs it detached. The messageDigest attribute covers the request either way |
| EContentTypeOID | string | 1.2.840.113549.1.7.1 | The encapContentInfo eContentType, id-data by default. Any other value raises the SignedData version from 1 to 3, as RFC 5652 requires |
| ContentType | string | application/timestamp-query | Content-Type header sent with the wrapped request |
| IncludeSignedAttributes | Boolean | False | False: SignerInfo carries no signed attributes at all, and the signature is computed directly over the TimeStampReq bytes, RFC 5652 5.4's rule for that case. This is the shape PWPW Sigillum's TSA accepts. True: build the usual signed attributes set (contentType and messageDigest, plus signingTime and signingCertificateV2 per the two properties below) and sign that instead. `IncludeSigningTime` and `IncludeSigningCertificate` have no effect while this is False |
| IncludeSigningTime | Boolean | True | Adds the signingTime signed attribute, only while IncludeSignedAttributes is True |
| IncludeSigningCertificate | Boolean | True | Adds the signingCertificateV2 signed attribute, CAdES variant with IssuerSerial included, only while IncludeSignedAttributes is True |
| IncludeChain | Boolean | False | Adds the issuer certificate to the certificates set, when the key provider can resolve it |

`OnBeforeSendRequest` is fired with the final request bytes just before they are posted, and `OnAfterReceiveResponse` with the raw response bytes exactly as received, before any parsing. They carry the exact bytes that travel on the wire, which is what makes it possible to compare a request against one the authority already accepts. The request bytes are a var parameter, so a handler can also patch them to match a packet capture.

#### Example

```pascal
var
  oTSA: TsgcTSAClient;
begin
  // oProvider is any configured key provider, a TsgcPKCS11Provider for instance
  oTSA := TsgcTSAClient.Create(nil);
  try
    oTSA.URL := 'http://tsa.example.com';
    oTSA.PolicyOID := '...'; // policy OID required by the authority
    oTSA.RequestFormat := trfCMS;
    oTSA.KeyProvider := oProvider;
    // Assign to signer
    oSigner.TSAClient := oTSA;
  finally
    oTSA.Free;
  end;
end;
```

```cpp
// oProvider is any configured key provider, a TsgcPKCS11Provider for instance
TsgcTSAClient *oTSA = new TsgcTSAClient(NULL);
try {
    oTSA->URL = "http://tsa.example.com";
    oTSA->PolicyOID = "..."; // policy OID required by the authority
    oTSA->RequestFormat = trfCMS;
    oTSA->KeyProvider = oProvider;
    // Assign to signer
    oSigner->TSAClient = oTSA;
}
__finally {
    delete oTSA;
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `URL: string` | `string` | `__property UnicodeString URL;` | TSA server URL |
| `HashAlgorithm: TsgcHashAlgorithm` | [TsgcHashAlgorithm](../types/TsgcHashAlgorithm.md) | `__property TsgcHashAlgorithm HashAlgorithm;` | Hash algorithm for timestamp |
| `Username: string` | `string` | `__property UnicodeString Username;` | Basic auth username |
| `Password: string` | `string` | `__property UnicodeString Password;` | Basic auth password |
| `Timeout: Integer` | `Integer` | `__property int Timeout;` | Timeout in milliseconds, applied to the resolve, connect, send and receive phases of the request |
| `IncludeCertificates: Boolean` | `Boolean` | `__property bool IncludeCertificates;` | Include TSA certs in response |
| `PolicyOID: string` | `string` | `__property UnicodeString PolicyOID;` | Optional TSA policy OID |
| `NonceEnabled: Boolean` | `Boolean` | `__property bool NonceEnabled;` | Enable nonce for replay protection |
| `RequestFormat: TsgcTSARequestFormat` | [TsgcTSARequestFormat](../types/TsgcTSARequestFormat.md) | `__property TsgcTSARequestFormat RequestFormat;` | Wire format of the request. `trfRFC3161` posts the plain DER TimeStampReq, `trfCMS` wraps it in a signed CMS structure, see Signed Requests below |
| `SignOptions: TsgcTSASignOptions` | [TsgcTSASignOptions](../types/TsgcTSASignOptions.md) | `__property TsgcTSASignOptions * SignOptions;` | Shape of the CMS structure built when `RequestFormat` is `trfCMS` |
| `KeyProvider: IsgcKeyProvider` | [IsgcKeyProvider](../types/IsgcKeyProvider.md) | `__property _di_IsgcKeyProvider KeyProvider;` | Key provider that signs the request. Only read when `RequestFormat` is `trfCMS` |
| `HTTPOptions: TsgcSignHTTPOptions` | [TsgcSignHTTPOptions](../types/TsgcSignHTTPOptions.md) | `__property TsgcSignHTTPOptions * HTTPOptions;` | Proxy, proxy credentials, client certificate, minimum TLS version, user agent and `MaxResponseSize`, the ceiling on the response body, for this request. `MaxResponseSize` is 64 MB by default and 0 means no limit; every other setting defaults to what the request did before this property existed. See Architecture |
| `Version: string (read-only)` | `string` | `__property UnicodeString Version /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnBeforeSendRequest: TsgcTSARequestEvent` | [TsgcTSARequestEvent](../types/TsgcTSARequestEvent.md) | `__property TsgcTSARequestEvent OnBeforeSendRequest;` | Fired with the final request bytes just before they are posted. The bytes are a var parameter, so a handler can replace them |
| `OnAfterReceiveResponse: TsgcTSAResponseEvent` | [TsgcTSAResponseEvent](../types/TsgcTSAResponseEvent.md) | `__property TsgcTSAResponseEvent OnAfterReceiveResponse;` | Fired with the raw response bytes exactly as received, before they are parsed |
| `OnHTTPRequest: TsgcSignHTTPRequestEvent` | [TsgcSignHTTPRequestEvent](../types/TsgcSignHTTPRequestEvent.md) | `__property TsgcSignHTTPRequestEvent OnHTTPRequest;` | Replaces the transport completely. Mark the request handled and fill the response in to answer it yourself, with any HTTP stack; leave it unhandled to send normally |

## Methods

Delphi

```pascal
function GetTimestampToken(const aHash: TBytes; aAlgorithm: TsgcHashAlgorithm): TBytes;
function GetTimestampTokenBase64(const aHash: TBytes; aAlgorithm: TsgcHashAlgorithm): string;
function VerifyToken(const aToken, aHash: TBytes; aAlgorithm: TsgcHashAlgorithm; out aGenTime: TDateTime; out aSignerCertificate: TBytes; out aMessage: string): Boolean;
```

C++Builder

```cpp
System::DynamicArray<System::Byte> __fastcall GetTimestampToken(const System::DynamicArray<System::Byte> aHash, TsgcHashAlgorithm aAlgorithm);
UnicodeString __fastcall GetTimestampTokenBase64(const System::DynamicArray<System::Byte> aHash, TsgcHashAlgorithm aAlgorithm);
bool __fastcall VerifyToken(const System::DynamicArray<System::Byte> aToken, const System::DynamicArray<System::Byte> aHash, TsgcHashAlgorithm aAlgorithm, System::TDateTime &aGenTime, System::DynamicArray<System::Byte> &aSignerCertificate, UnicodeString &aMessage);
```

| Methods | Description |
| --- | --- |
| `GetTimestampToken` | Returns DER-encoded token |
| `GetTimestampTokenBase64` | Returns Base64 token |

## Method details

### GetTimestampToken

Returns DER-encoded token

```pascal
function GetTimestampToken(const aHash: TBytes; aAlgorithm: TsgcHashAlgorithm): TBytes;
```

```cpp
System::DynamicArray<System::Byte> __fastcall GetTimestampToken(const System::DynamicArray<System::Byte> aHash, TsgcHashAlgorithm aAlgorithm);
```

### GetTimestampTokenBase64

Returns Base64 token

```pascal
function GetTimestampTokenBase64(const aHash: TBytes; aAlgorithm: TsgcHashAlgorithm): string;
```

```cpp
UnicodeString __fastcall GetTimestampTokenBase64(const System::DynamicArray<System::Byte> aHash, TsgcHashAlgorithm aAlgorithm);
```

