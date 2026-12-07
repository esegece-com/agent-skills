# TsgcXAdESSigner

unit: sgcSign_XAdES

Add `sgcSign_XAdES` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcSign_XAdES

Signs XML documents with XAdES signatures conforming to ETSI EN 319 132-1. Supports enveloped, detached, and enveloping signature types.

XAdES adds the ETSI qualifying properties on top of the W3C signature, which is what e-invoicing, fiscal reporting and long-term validation require. When the target standard specifies bare XMLDSig instead, and rejects those extra properties, use TsgcXMLDSigSigner: SAML 2.0 assertions and SOAP WS-Security headers are the usual cases.

### Signing a Document That Is Already Signed

By default, signing a document that already carries a signature keeps the existing signature and adds a new one next to it. Note that a first enveloped signature over the whole document no longer verifies once a second signature is added, because the second signature changes the content the first one signed.

Set `ReplaceExistingSignature := True` to sign the same document again and keep one valid signature. Before signing, the signer removes the signatures made earlier with the same signing certificate, in the place where the new signature is written. Signatures of other signers, and signatures that carry no certificate, are never removed. The option applies to enveloped signing (`SignXML`) only, `SignXMLDetached` and `SignXMLEnveloping` ignore it. The same property exists on TsgcDocumentSigner (XAdES format) and as `Options.ReplaceExistingSignature` on TsgcXMLDSigSigner.

In the example, `oProvider` is a loaded key provider, for example `TsgcPEMKeyProvider`, and `vSigned` is a `string`. The second call replaces the signature made by the first one.

```pascal
oSigner := TsgcXAdESSigner.Create(nil);
oSigner.KeyProvider := oProvider;
vSigned := oSigner.SignXML('<Invoice><Number>1</Number></Invoice>');
// sign the signed document again: the earlier signature is replaced
oSigner.ReplaceExistingSignature := True;
vSigned := oSigner.SignXML(vSigned);
```

### XAdES Types

- **xtEnveloped**: The signature is embedded within the signed XML document. This is the most common type for e-invoicing and document signing. The original document structure is preserved with the signature appended as a child element.
- **xtDetached**: The signature is separate from the signed document. The signature contains a URI reference to the original data. Use this when the signed content must remain unmodified.
- **xtEnveloping**: The signed data is placed inside the signature element itself. The original document becomes part of the signature structure. Use this when you want a single self-contained signed package.

### Example: Sign XML with Enveloped Signature

```pascal
var
  vSigner: TsgcXAdESSigner;
  vPFX: TsgcPFXKeyProvider;
begin
  vPFX := TsgcPFXKeyProvider.Create(nil);
  try
    vPFX.FileName := 'certificate.pfx';
    vPFX.Password := 'secret';
    vPFX.LoadFromFile;

    vSigner := TsgcXAdESSigner.Create(nil);
    try
      vSigner.KeyProvider := vPFX;
      vSigner.XAdESType := xtEnveloped;
      memoResult.Text := vSigner.SignXML(memoXML.Text);
    finally
      vSigner.Free;
    end;
  finally
    vPFX.Free;
  end;
end;
```

```cpp
TsgcPFXKeyProvider *vPFX = new TsgcPFXKeyProvider(NULL);
try {
    vPFX->FileName = "certificate.pfx";
    vPFX->Password = "secret";
    vPFX->LoadFromFile();

    TsgcXAdESSigner *vSigner = new TsgcXAdESSigner(NULL);
    try {
        vSigner->KeyProvider = vPFX;
        vSigner->XAdESType = xtEnveloped;
        memoResult->Text = vSigner->SignXML(memoXML->Text);
    }
    __finally {
        delete vSigner;
    }
}
__finally {
    delete vPFX;
}
```

### SignatureParentElement Example

Some envelopes pin the signature inside a specific element rather than at the document root. KSeF's `/v2/auth/xades-signature` endpoint, for example, expects `ds:Signature` to be inserted inside `<AuthTokenRequest>`. Set **SignatureParentElement** to the local element name and the signer will descend into the matching element when sealing.

```pascal
var
  vSigner: TsgcXAdESSigner;
begin
  vSigner := TsgcXAdESSigner.Create(nil);
  try
    vSigner.KeyProvider := vPFX;
    vSigner.Profile.LoadProfile(spKSeF);
    vSigner.SignatureParentElement := 'AuthTokenRequest';
    memoResult.Text := vSigner.SignXML(vAuthTokenXML);
  finally
    vSigner.Free;
  end;
end;
```

```cpp
TsgcXAdESSigner *vSigner = new TsgcXAdESSigner(NULL);
try {
    vSigner->KeyProvider = vPFX;
    vSigner->Profile->LoadProfile(spKSeF);
    vSigner->SignatureParentElement = "AuthTokenRequest";
    memoResult->Text = vSigner->SignXML(vAuthTokenXML);
}
__finally {
    delete vSigner;
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Certificate: TsgcX509Certificate (read-only)` | [TsgcX509Certificate](../types/TsgcX509Certificate.md) | `__property TsgcX509Certificate * Certificate /* read-only */;` |  |
| `KeyProvider: IsgcKeyProvider` | [IsgcKeyProvider](../types/IsgcKeyProvider.md) | `__property _di_IsgcKeyProvider KeyProvider;` | Key provider for signing operations. Assign any component that implements IsgcKeyProvider. |
| `Profile: TsgcSignProfileConfig` | [TsgcSignProfileConfig](../types/TsgcSignProfileConfig.md) | `__property TsgcSignProfileConfig * Profile;` | Signature profile configuration. Controls canonicalization, digest algorithm, and other profile-specific settings. |
| `XAdESType: TsgcXAdESType` | [TsgcXAdESType](../types/TsgcXAdESType.md) | `__property TsgcXAdESType XAdESType;` | The type of XAdES signature to produce. |
| `TSAClient: IsgcTSAClient` | [IsgcTSAClient](../types/IsgcTSAClient.md) | `__property _di_IsgcTSAClient TSAClient;` | Optional timestamp authority client. When assigned, adds an RFC 3161 timestamp to the signature. |
| `OCSPClient: IsgcOCSPClient` | [IsgcOCSPClient](../types/IsgcOCSPClient.md) | `__property _di_IsgcOCSPClient OCSPClient;` |  |
| `AdditionalCertificates: TStrings` | `TStrings` | `__property TStrings * AdditionalCertificates;` |  |
| `CRLFiles: TStrings` | `TStrings` | `__property TStrings * CRLFiles;` |  |
| `SignatureParentElement: string` | `string` | `__property UnicodeString SignatureParentElement;` | Optional local name of the element where the `ds:Signature` should be inserted. Empty means document root (default). May be qualified (e.g. `ns:AuthTokenRequest`) or unqualified (matched against any namespace prefix). Required for KSeF `/v2/auth/xades-signature`, where the signature must be inside `<AuthTokenRequest>`, and useful for any envelope format that pins signature placement. |
| `Version: string (read-only)` | `string` | `__property UnicodeString Version /* read-only */;` |  |

## Methods

Delphi

```pascal
function SignXML(const aSourceXML: string): string;
function SignXMLDetached(const aSourceXML: string; const aReferenceURI: string): string;
function SignXMLEnveloping(const aSourceXML: string): string;
function SignXML(const aSourceXML: WideString): WideString;
function SignXMLDetached(const aSourceXML: WideString; const aReferenceURI: WideString): WideString;
function SignXMLEnveloping(const aSourceXML: WideString): WideString;
```

C++Builder

```cpp
UnicodeString __fastcall SignXML(const UnicodeString aSourceXML);
UnicodeString __fastcall SignXMLDetached(const UnicodeString aSourceXML, const UnicodeString aReferenceURI);
UnicodeString __fastcall SignXMLEnveloping(const UnicodeString aSourceXML);
WideString __fastcall SignXML(const WideString aSourceXML);
WideString __fastcall SignXMLDetached(const WideString aSourceXML, const WideString aReferenceURI);
WideString __fastcall SignXMLEnveloping(const WideString aSourceXML);
```

| Methods | Description |
| --- | --- |
| `SignXML` | Creates an enveloped signature. The signature element is embedded within the source XML. On Delphi 7 the input is interpreted in the system code page (ACP); use the `WideString` overload for non-ACP characters. |
| `SignXMLDetached` | Creates a detached signature. The signature references the source document via the URI. On Delphi 7 the input is interpreted in the system code page (ACP); use the `WideString` overload for non-ACP characters. |
| `SignXMLEnveloping` | Creates an enveloping signature. The source XML is wrapped inside the signature element. On Delphi 7 the input is interpreted in the system code page (ACP); use the `WideString` overload for non-ACP characters. |

## Method details

### SignXML

Creates an enveloped signature. The signature element is embedded within the source XML. On Delphi 7 the input is interpreted in the system code page (ACP); use the `WideString` overload for non-ACP characters.

```pascal
function SignXML(const aSourceXML: string): string;
function SignXML(const aSourceXML: WideString): WideString;
```

```cpp
UnicodeString __fastcall SignXML(const UnicodeString aSourceXML);
WideString __fastcall SignXML(const WideString aSourceXML);
```

**Returns:** string

### SignXMLDetached

Creates a detached signature. The signature references the source document via the URI. On Delphi 7 the input is interpreted in the system code page (ACP); use the `WideString` overload for non-ACP characters.

```pascal
function SignXMLDetached(const aSourceXML: string; const aReferenceURI: string): string;
function SignXMLDetached(const aSourceXML: WideString; const aReferenceURI: WideString): WideString;
```

```cpp
UnicodeString __fastcall SignXMLDetached(const UnicodeString aSourceXML, const UnicodeString aReferenceURI);
WideString __fastcall SignXMLDetached(const WideString aSourceXML, const WideString aReferenceURI);
```

**Returns:** string

### SignXMLEnveloping

Creates an enveloping signature. The source XML is wrapped inside the signature element. On Delphi 7 the input is interpreted in the system code page (ACP); use the `WideString` overload for non-ACP characters.

```pascal
function SignXMLEnveloping(const aSourceXML: string): string;
function SignXMLEnveloping(const aSourceXML: WideString): WideString;
```

```cpp
UnicodeString __fastcall SignXMLEnveloping(const UnicodeString aSourceXML);
WideString __fastcall SignXMLEnveloping(const WideString aSourceXML);
```

**Returns:** string

