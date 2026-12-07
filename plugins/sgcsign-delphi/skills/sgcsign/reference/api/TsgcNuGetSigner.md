# TsgcNuGetSigner

unit: sgcSign_NuGet

Add `sgcSign_NuGet` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcSign_NuGet

Author signer for NuGet packages, `.nupkg`. The signature is a CMS SignedData structure added to the package as the `.signature.p7s` entry, stored uncompressed. Its content type is NuGetSignedData (1.3.6.1.4.1.311.84.2.1) and its content is the package content manifest, which carries the digest of the package. Supports SHA-1, SHA-256 (default), SHA-384 and SHA-512, RSA and EC keys, and an optional RFC 3161 signature timestamp.

A package that already holds a `.signature.p7s` entry is refused with `EsgcNuGetSignError` and the message `package is already signed`, so an existing signature is never replaced.

### What is signed

The package digest is computed with **Hash** over the bytes of the package as it was received, before the signature entry is added. It is placed in the package content manifest, and the manifest becomes the encapsulated content of the SignedData. The certificate set holds the signing certificate only.

The SignerInfo carries these signed attributes:

- `contentType`, set to NuGetSignedData.
- `messageDigest`, the digest of the package content manifest.
- `signingTime`, the UTC time of the signing machine.
- `commitmentTypeIndication`, set to proof of origin (1.2.840.113549.1.9.16.6.4), which marks the signature as an author signature.
- `signingCertificateV2`, the hash of the signing certificate together with its issuer and serial number.

### Key Algorithm

The `signatureAlgorithm` written into the SignerInfo follows the key that signed, as reported by the key provider. An RSA key produces `rsaEncryption` with a NULL parameters field. An EC key produces `ecdsa-with-SHA1`, `ecdsa-with-SHA256`, `ecdsa-with-SHA384` or `ecdsa-with-SHA512`, following **Hash**, with the parameters field omitted as RFC 5758 requires, and the signature value is written as a DER ECDSA-Sig-Value.

### Key provider digest

The key provider hashes the signed attributes itself, so it has to use the digest the SignerInfo declares. The signer sets **Hash** on a TsgcWindowsCertStoreProvider, TsgcPEMKeyProvider, TsgcPFXKeyProvider or TsgcPKCS11Provider immediately before signing and restores the provider's previous value afterwards, so a provider component shared with other signers is left as it was found.

A provider with no hash setting, which is every cloud provider, signs with SHA-256 only. With such a provider any other **Hash** raises `EsgcNuGetSignError` with a message of the form `NuGet: the TsgcAWSKMSKeyProvider key provider cannot sign with SHA-384; this provider only supports SHA-256`, rather than producing a package whose declared digest does not match its signature.

**Upgrade note.** Earlier versions left the provider at its own setting, so a package signed with a **Hash** other than the provider's did not verify, with an RSA key and with an EC key alike. Such a package has to be signed again with this version.

### Signature timestamp

When **TSAClient** is assigned, the signer requests an RFC 3161 timestamp over the SHA-256 digest of the signature value, whatever **Hash** is, and adds the token as the `signatureTimeStampToken` unsigned attribute (1.2.840.113549.1.9.16.2.14). For an EC key the digest covers the DER form of the signature. An empty token raises `EsgcNuGetSignError`. When **TSAClient** is not assigned, the package is signed without a timestamp.

### Example: Sign a NuGet package

```pascal
var
  vSigner: TsgcNuGetSigner;
  vPFX: TsgcPFXKeyProvider;
  vTSA: TsgcTSAClient;
begin
  vPFX := TsgcPFXKeyProvider.Create(nil);
  try
    vPFX.FileName := 'cert.pfx';
    vPFX.Password := 'secret';
    vPFX.LoadFromFile;

    vTSA := TsgcTSAClient.Create(nil);
    try
      vTSA.URL := 'http://timestamp.digicert.com';

      vSigner := TsgcNuGetSigner.Create(nil);
      try
        vSigner.KeyProvider := vPFX;
        vSigner.TSAClient := vTSA;
        vSigner.Hash := haSHA256;
        vSigner.SignPackageFile('Acme.Library.1.0.0.nupkg',
          'Acme.Library.1.0.0.signed.nupkg');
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

        TsgcNuGetSigner *vSigner = new TsgcNuGetSigner(NULL);
        try {
            vSigner->KeyProvider = vPFX;
            vSigner->TSAClient = vTSA;
            vSigner->Hash = haSHA256;
            vSigner->SignPackageFile("Acme.Library.1.0.0.nupkg",
                "Acme.Library.1.0.0.signed.nupkg");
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
| `KeyProvider: IsgcKeyProvider` | [IsgcKeyProvider](../types/IsgcKeyProvider.md) | `__property _di_IsgcKeyProvider KeyProvider;` | Certificate and private key source used to produce the signature. Required. See Key provider digest. |
| `TSAClient: IsgcTSAClient` | [IsgcTSAClient](../types/IsgcTSAClient.md) | `__property _di_IsgcTSAClient TSAClient;` | RFC 3161 timestamp authority client. When assigned, a signature timestamp is added. See Signature timestamp. |
| `Hash: TsgcHashAlgorithm` | [TsgcHashAlgorithm](../types/TsgcHashAlgorithm.md) | `__property TsgcHashAlgorithm Hash;` | Digest used for the package digest, the package content manifest, the SignedData `digestAlgorithms` set, the SignerInfo `digestAlgorithm`, the `messageDigest` signed attribute, the certificate hash inside `SigningCertificateV2` and the signature itself. All four values are accepted. |
| `Version: string (read-only)` | `string` | `__property UnicodeString Version /* read-only */;` |  |

## Methods

Delphi

```pascal
function SignPackageBytes(const aPackage: TBytes): TBytes;
function SignPackageStream(aInput, aOutput: TStream): Boolean;
function SignPackageFile(const aInputPath, aOutputPath: string): Boolean;
```

C++Builder

```cpp
System::DynamicArray<System::Byte> __fastcall SignPackageBytes(const System::DynamicArray<System::Byte> aPackage);
bool __fastcall SignPackageStream(TStream * aInput, TStream * aOutput);
bool __fastcall SignPackageFile(const UnicodeString aInputPath, const UnicodeString aOutputPath);
```

| Methods | Description |
| --- | --- |
| `SignPackageBytes` | Signs the package provided as a byte array and returns the signed package as a byte array. An empty array raises `EsgcNuGetSignError`. |
| `SignPackageStream` | Signs the package held in the input stream and writes the signed package to the output stream. Returns **True** on success. |
| `SignPackageFile` | Reads the package from the input path, signs it and writes the signed package to the output path. Returns **True** on success. The two paths must name different files. A missing input file raises `EsgcNuGetSignError` before the output file is created. |

## Method details

### SignPackageBytes

Signs the package provided as a byte array and returns the signed package as a byte array. An empty array raises `EsgcNuGetSignError`.

```pascal
function SignPackageBytes(const aPackage: TBytes): TBytes;
```

```cpp
System::DynamicArray<System::Byte> __fastcall SignPackageBytes(const System::DynamicArray<System::Byte> aPackage);
```

**Returns:** TBytes

### SignPackageStream

Signs the package held in the input stream and writes the signed package to the output stream. Returns **True** on success.

```pascal
function SignPackageStream(aInput, aOutput: TStream): Boolean;
```

```cpp
bool __fastcall SignPackageStream(TStream * aInput, TStream * aOutput);
```

**Returns:** Boolean

### SignPackageFile

Reads the package from the input path, signs it and writes the signed package to the output path. Returns **True** on success. The two paths must name different files. A missing input file raises `EsgcNuGetSignError` before the output file is created.

```pascal
function SignPackageFile(const aInputPath, aOutputPath: string): Boolean;
```

```cpp
bool __fastcall SignPackageFile(const UnicodeString aInputPath, const UnicodeString aOutputPath);
```

**Returns:** Boolean

