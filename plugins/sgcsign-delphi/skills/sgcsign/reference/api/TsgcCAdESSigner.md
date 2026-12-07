# TsgcCAdESSigner

unit: sgcSign_CAdES

Add `sgcSign_CAdES` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcSign_CAdES

Creates CMS/PKCS#7 digital signatures with CAdES-BES, CAdES-T and CAdES-XL levels. Produces DER-encoded or Base64-encoded SignedData structures suitable for document signing, e-invoicing, and archival workflows.

### Signature Levels

- **clBES**: Basic Electronic Signature. Contains the signing certificate and signed attributes. No timestamp or revocation data is included. Suitable for short-lived signatures where long-term validation is not required.
- **clT**: Timestamped. Extends BES with an RFC 3161 timestamp from a trusted timestamp authority. Proves that the signature existed at a specific point in time. Requires the TSAClient property to be assigned.
- **clXL**: Extended Long-term. Extends T with embedded OCSP responses and certificate chain data. Enables signature validation even after the signing certificate has expired or been revoked. Requires both TSAClient and OCSPClient properties to be assigned.

### Hash Algorithm

`HashAlgorithm` selects the digest the CMS is built with, and it takes `haSHA1`, `haSHA256`, `haSHA384` or `haSHA512`. It drives the SignerInfo `digestAlgorithm`, the SignedData `digestAlgorithms` set, the content digest carried in the `messageDigest` signed attribute, the certificate hash inside `SigningCertificateV2`, and the SignerInfo `signatureAlgorithm` OID, which names that same digest paired with the key family the provider reports, RSA or ECDSA. The default is `haSHA256`, so code written before this property existed keeps producing the same bytes.

The signer pushes its digest into the key provider immediately before signing and restores the previous value afterwards. That matters when one provider component is shared between several signers on the same form: the CAdES signer neither inherits the setting another signer left behind nor leaves its own behind for the next one. A provider that exposes no hash setting always hashes with SHA-256, so signing with `HashAlgorithm` set to anything else raises rather than write a signature whose declared digest does not match.

For an EC key the `signatureAlgorithm` identifier is `ecdsa-with-SHA1` (1.2.840.10045.4.1), `ecdsa-with-SHA256`, `ecdsa-with-SHA384` or `ecdsa-with-SHA512`, following `HashAlgorithm`. Its `parameters` field is left out, which is what RFC 3279 requires for the SHA-1 identifier and RFC 5758 3.2 for the other three. The digest identifiers keep their NULL, which is a different rule, RFC 5754.

**Upgrade note.** Earlier versions encoded an explicit NULL in the ECDSA `signatureAlgorithm`, which a strict verifier is entitled to reject. **A signature already produced with an EC key does not have to be produced again to stay verifiable**, because that field sits outside the signed attributes and never entered the digest, so the signature is still correct and both shapes are read. It does have to be produced again to be conformant for a verifier that enforces the absent field. RSA output is unchanged, byte for byte, and EC output is two bytes shorter per SignerInfo.

**Upgrade note.** Earlier versions declared `ecdsa-with-SHA256` for an EC key with `HashAlgorithm` set to `haSHA1`, over a signature made with SHA-1, so no verifier accepted it. Such a signature has to be produced again with this version.

### Example: Sign Data with CAdES-T

```pascal
var
  vSigner: TsgcCAdESSigner;
  vPFX: TsgcPFXKeyProvider;
  vTSA: TsgcTSAClient;
  vData: TBytes;
begin
  vPFX := TsgcPFXKeyProvider.Create(nil);
  try
    vPFX.FileName := 'cert.pfx';
    vPFX.Password := 'secret';
    vPFX.LoadFromFile;

    vTSA := TsgcTSAClient.Create(nil);
    try
      vTSA.URL := 'http://timestamp.digicert.com';

      vSigner := TsgcCAdESSigner.Create(nil);
      try
        vSigner.KeyProvider := vPFX;
        vSigner.Level := clT;
        vSigner.TSAClient := vTSA;
        vSigner.Detached := True;

        vData := TEncoding.UTF8.GetBytes('Hello World');
        memoSignature.Text := vSigner.SignDataBase64(vData);
      finally
        vSigner.Free;
      end;
    finally
      vTSA.Free;
    end;
  finally
    vPFX.Free;
  end;
end;
```

```cpp
TsgcPFXKeyProvider *vPFX = new TsgcPFXKeyProvider(NULL);
try {
    vPFX->FileName = "cert.pfx";
    vPFX->Password = "secret";
    vPFX->LoadFromFile();

    TsgcTSAClient *vTSA = new TsgcTSAClient(NULL);
    try {
        vTSA->URL = "http://timestamp.digicert.com";

        TsgcCAdESSigner *vSigner = new TsgcCAdESSigner(NULL);
        try {
            vSigner->KeyProvider = vPFX;
            vSigner->Level = clT;
            vSigner->TSAClient = vTSA;
            vSigner->Detached = true;

            TBytes vData = TEncoding::UTF8->GetBytes("Hello World");
            memoSignature->Text = vSigner->SignDataBase64(vData);
        }
        __finally {
            delete vSigner;
        }
    }
    __finally {
        delete vTSA;
    }
}
__finally {
    delete vPFX;
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `KeyProvider: IsgcKeyProvider` | [IsgcKeyProvider](../types/IsgcKeyProvider.md) | `__property _di_IsgcKeyProvider KeyProvider;` | Key provider for signing operations. |
| `TSAClient: IsgcTSAClient` | [IsgcTSAClient](../types/IsgcTSAClient.md) | `__property _di_IsgcTSAClient TSAClient;` | Timestamp authority client. Required for CAdES-T and CAdES-XL levels. |
| `OCSPClient: IsgcOCSPClient` | [IsgcOCSPClient](../types/IsgcOCSPClient.md) | `__property _di_IsgcOCSPClient OCSPClient;` | OCSP revocation client. Required for CAdES-XL level. |
| `Level: TsgcCAdESLevel` | [TsgcCAdESLevel](../types/TsgcCAdESLevel.md) | `__property TsgcCAdESLevel Level;` | The CAdES signature level to produce. |
| `Detached: Boolean` | `Boolean` | `__property bool Detached;` | When True, creates a detached signature (data is not embedded). When False, creates an enveloped signature containing the original data. |
| `HashAlgorithm: TsgcHashAlgorithm` | [TsgcHashAlgorithm](../types/TsgcHashAlgorithm.md) | `__property TsgcHashAlgorithm HashAlgorithm;` | Digest used to build the signature. See Hash Algorithm. |
| `Version: string (read-only)` | `string` | `__property UnicodeString Version /* read-only */;` |  |

## Methods

Delphi

```pascal
function SignData(const aData: TBytes): TBytes;
function SignDataBase64(const aData: TBytes): string;
function SignFile(const aInputFile: string): TBytes;
function SignStream(aStream: TStream): TBytes;
procedure SaveSignatureToFile(const aSignature: TBytes; const aFileName: string);
```

C++Builder

```cpp
System::DynamicArray<System::Byte> __fastcall SignData(const System::DynamicArray<System::Byte> aData);
UnicodeString __fastcall SignDataBase64(const System::DynamicArray<System::Byte> aData);
System::DynamicArray<System::Byte> __fastcall SignFile(const UnicodeString aInputFile);
System::DynamicArray<System::Byte> __fastcall SignStream(TStream * aStream);
void __fastcall SaveSignatureToFile(const System::DynamicArray<System::Byte> aSignature, const UnicodeString aFileName);
```

| Methods | Description |
| --- | --- |
| `SignData` | Signs the provided data and returns a DER-encoded CMS SignedData structure. |
| `SignDataBase64` | Signs the provided data and returns the signature as a Base64-encoded string. |
| `SignFile` | Reads and signs the contents of a file. |
| `SignStream` | Signs the contents of a stream. |
| `SaveSignatureToFile` | Saves a signature byte array to a .p7s file. |

## Method details

### SignData

Signs the provided data and returns a DER-encoded CMS SignedData structure.

```pascal
function SignData(const aData: TBytes): TBytes;
```

```cpp
System::DynamicArray<System::Byte> __fastcall SignData(const System::DynamicArray<System::Byte> aData);
```

**Returns:** TBytes

### SignDataBase64

Signs the provided data and returns the signature as a Base64-encoded string.

```pascal
function SignDataBase64(const aData: TBytes): string;
```

```cpp
UnicodeString __fastcall SignDataBase64(const System::DynamicArray<System::Byte> aData);
```

**Returns:** string

### SignFile

Reads and signs the contents of a file.

```pascal
function SignFile(const aInputFile: string): TBytes;
```

```cpp
System::DynamicArray<System::Byte> __fastcall SignFile(const UnicodeString aInputFile);
```

**Returns:** TBytes

### SignStream

Signs the contents of a stream.

```pascal
function SignStream(aStream: TStream): TBytes;
```

```cpp
System::DynamicArray<System::Byte> __fastcall SignStream(TStream * aStream);
```

**Returns:** TBytes

### SaveSignatureToFile

Saves a signature byte array to a .p7s file.

```pascal
procedure SaveSignatureToFile(const aSignature: TBytes; const aFileName: string);
```

```cpp
void __fastcall SaveSignatureToFile(const System::DynamicArray<System::Byte> aSignature, const UnicodeString aFileName);
```

