# TsgcDocumentSigner

unit: sgcSign_DocumentSigner

Add `sgcSign_DocumentSigner` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcSign_DocumentSigner

High-level unified signing API for XML documents. TsgcDocumentSigner delegates to TsgcXAdESSigner for XML profiles (the default `sfXAdES`) and to TsgcXMLDSigSigner when `Format` is `sfXMLDSig`; it raises an exception for `sfPAdES` / `sfCAdES` which require their dedicated signers (TsgcPAdESSigner / TsgcCAdESSigner). Those handle binary PDF / CMS bodies and have different APIs. This is the recommended entry point for most XML signing workflows, especially when targeting European e-invoicing standards.

### Available Profiles

The `Profile` property accepts the following values:

| Profile | Country | Standard |
| --- | --- | --- |
| spNone | — | No profile. Manual configuration required. |
| spVeriFactu | Spain | VeriFactu e-invoicing |
| spFACeB2B | Spain | FACe B2B electronic invoicing |
| spTicketBAI | Spain (Basque Country) | TicketBAI fiscal reporting |
| spFatturaPA | Italy | FatturaPA e-invoicing |
| spXRechnung | Germany | XRechnung e-invoicing |
| spFacturX | France | Factur-X / ZUGFeRD |
| spUBL | International | UBL 2.1 signatures |

### Example: Sign XML with VeriFactu Profile

```pascal
var
  vKeyProvider: TsgcPFXKeyProvider;
  vSigner: TsgcDocumentSigner;
begin
  vKeyProvider := TsgcPFXKeyProvider.Create(nil);
  try
    vKeyProvider.FileName := 'certificate.pfx';
    vKeyProvider.Password := 'secret';
    vKeyProvider.LoadFromFile;

    vSigner := TsgcDocumentSigner.Create(nil);
    try
      vSigner.KeyProvider := vKeyProvider;
      vSigner.Profile := spVeriFactu;
      memoSigned.Text := vSigner.SignXML(memoXML.Text);
    finally
      vSigner.Free;
    end;
  finally
    vKeyProvider.Free;
  end;
end;
```

```cpp
TsgcPFXKeyProvider *vKeyProvider = new TsgcPFXKeyProvider(NULL);
try {
    vKeyProvider->FileName = "certificate.pfx";
    vKeyProvider->Password = "secret";
    vKeyProvider->LoadFromFile();

    TsgcDocumentSigner *vSigner = new TsgcDocumentSigner(NULL);
    try {
        vSigner->KeyProvider = vKeyProvider;
        vSigner->Profile = spVeriFactu;
        memoSigned->Text = vSigner->SignXML(memoXML->Text);
    }
    __finally {
        delete vSigner;
    }
}
__finally {
    delete vKeyProvider;
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `KeyProvider: IsgcKeyProvider` | [IsgcKeyProvider](../types/IsgcKeyProvider.md) | `__property _di_IsgcKeyProvider KeyProvider;` | Key provider for signing operations. |
| `Profile: TsgcSignatureProfile` | [TsgcSignatureProfile](../types/TsgcSignatureProfile.md) | `__property TsgcSignatureProfile Profile;` | Country or format profile. Determines the signature format, canonicalization method, digest algorithm, and other settings required by the target standard. It applies to the XAdES formats only, a plain XML-DSig signature takes nothing from it and can be produced with the default `spNone`. |
| `Format: TsgcSignatureFormat` | [TsgcSignatureFormat](../types/TsgcSignatureFormat.md) | `__property TsgcSignatureFormat Format;` | Signature container format. `sfXAdES` (default) signs XML and routes through the XAdES engine using the active `Profile`. `sfXMLDSig` produces a plain W3C XML signature with no ETSI qualifying properties, configured entirely through the `XMLDSig` property and independent of `Profile`. `sfPAdES` and `sfCAdES` are not handled by `TsgcDocumentSigner` (they sign binary PDF / CMS bodies, not XML); attempting `SignXML` with those formats raises an exception pointing to TsgcPAdESSigner / TsgcCAdESSigner. |
| `TSAClient: IsgcTSAClient` | [IsgcTSAClient](../types/IsgcTSAClient.md) | `__property _di_IsgcTSAClient TSAClient;` | Optional timestamp authority client. |
| `OCSPClient: IsgcOCSPClient` | [IsgcOCSPClient](../types/IsgcOCSPClient.md) | `__property _di_IsgcOCSPClient OCSPClient;` |  |
| `AdditionalCertificates: TStrings` | `TStrings` | `__property TStrings * AdditionalCertificates;` |  |
| `CRLFiles: TStrings` | `TStrings` | `__property TStrings * CRLFiles;` |  |
| `XAdESType: TsgcXAdESType` | [TsgcXAdESType](../types/TsgcXAdESType.md) | `__property TsgcXAdESType XAdESType;` | The type of XAdES signature to produce when the profile uses XML signing. |
| `XMLDSig: TsgcXMLDSigOptions` | [TsgcXMLDSigOptions](../types/TsgcXMLDSigOptions.md) | `__property TsgcXMLDSigOptions * XMLDSig;` | Plain XML-DSig configuration, used when `Format` is `sfXMLDSig`: `HashAlgorithm` (default `haSHA256`), `C14NMethod` (default `cmExcC14N`), the references to sign, the `ds:KeyInfo` content and the signature placement. This is the same `TsgcXMLDSigOptions` object TsgcXMLDSigSigner exposes, so the whole feature set of the plain signer is reachable from here, including the SAML 2.0 case that needs `HashAlgorithm := haSHA1` to declare `rsa-sha1`. See TsgcXMLDSigSigner for the full description of each option. |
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
| `SignXML` | Signs an XML document using the configuration defined by the selected profile. On Delphi 7 the input is interpreted in the system code page (ACP); use the `WideString` overload for non-ACP characters. |
| `SignXMLDetached` | Creates a detached XML signature referencing the source document via URI. On Delphi 7 the input is interpreted in the system code page (ACP); use the `WideString` overload for non-ACP characters. |
| `SignXMLEnveloping` | Creates an enveloping XML signature wrapping the source document. On Delphi 7 the input is interpreted in the system code page (ACP); use the `WideString` overload for non-ACP characters. |

## Method details

### SignXML

Signs an XML document using the configuration defined by the selected profile. On Delphi 7 the input is interpreted in the system code page (ACP); use the `WideString` overload for non-ACP characters.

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

Creates a detached XML signature referencing the source document via URI. On Delphi 7 the input is interpreted in the system code page (ACP); use the `WideString` overload for non-ACP characters.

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

Creates an enveloping XML signature wrapping the source document. On Delphi 7 the input is interpreted in the system code page (ACP); use the `WideString` overload for non-ACP characters.

```pascal
function SignXMLEnveloping(const aSourceXML: string): string;
function SignXMLEnveloping(const aSourceXML: WideString): WideString;
```

```cpp
UnicodeString __fastcall SignXMLEnveloping(const UnicodeString aSourceXML);
WideString __fastcall SignXMLEnveloping(const WideString aSourceXML);
```

**Returns:** string

