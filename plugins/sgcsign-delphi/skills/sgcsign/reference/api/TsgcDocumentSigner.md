# TsgcDocumentSigner

unit: sgcSign_DocumentSigner

Add `sgcSign_DocumentSigner` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `KeyProvider: IsgcKeyProvider` | [IsgcKeyProvider](../types/IsgcKeyProvider.md) | `__property _di_IsgcKeyProvider KeyProvider;` |
| `Profile: TsgcSignatureProfile` | [TsgcSignatureProfile](../types/TsgcSignatureProfile.md) | `__property TsgcSignatureProfile Profile;` |
| `Format: TsgcSignatureFormat` | [TsgcSignatureFormat](../types/TsgcSignatureFormat.md) | `__property TsgcSignatureFormat Format;` |
| `TSAClient: IsgcTSAClient` | [IsgcTSAClient](../types/IsgcTSAClient.md) | `__property _di_IsgcTSAClient TSAClient;` |
| `OCSPClient: IsgcOCSPClient` | [IsgcOCSPClient](../types/IsgcOCSPClient.md) | `__property _di_IsgcOCSPClient OCSPClient;` |
| `AdditionalCertificates: TStrings` | `TStrings` | `__property TStrings * AdditionalCertificates;` |
| `CRLFiles: TStrings` | `TStrings` | `__property TStrings * CRLFiles;` |
| `XAdESType: TsgcXAdESType` | [TsgcXAdESType](../types/TsgcXAdESType.md) | `__property TsgcXAdESType XAdESType;` |
| `XMLDSig: TsgcXMLDSigOptions` | [TsgcXMLDSigOptions](../types/TsgcXMLDSigOptions.md) | `__property TsgcXMLDSigOptions * XMLDSig;` |
| `Version: string (read-only)` | `string` | `__property UnicodeString Version /* read-only */;` |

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

