# TsgcVSIXSigner

unit: sgcSign_VSIX

Add `sgcSign_VSIX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcSign_VSIX

Signer for Visual Studio extension packages, `.vsix`. A VSIX is an Open Packaging Conventions (OPC) archive, and the signature is an OPC digital signature: an XML-DSig signature over the digest of every part of the package, stored in the package as `package/services/digital-signature/xml-signature/sig1.psdsxs`. Supports SHA-1, SHA-256 (default), SHA-384 and SHA-512 with RSA keys, and an optional timestamp.

### What is signed

The signer adds three parts under `package/services/digital-signature/`: the empty signature origin `origin.psdsor`, its relationships part `_rels/origin.psdsor.rels`, which points at the signature part, and the signature part `xml-signature/sig1.psdsxs`. It also updates `[Content_Types].xml` with the content types of those parts and `_rels/.rels` with the relationship to the signature origin. Any digital signature part the package already holds is removed first, so signing a signed package replaces its signature.

The signature holds one `ds:Reference` for every part of the signed package except the signature part itself, the updated `[Content_Types].xml` and `_rels/.rels` included. Each reference names the part by its URI, carries no transform and holds the digest of the part computed with **Hash**. `ds:SignedInfo` is canonicalized with Canonical XML 1.0 (`http://www.w3.org/TR/2001/REC-xml-c14n-20010315`), `ds:KeyInfo` carries the signing certificate, and a `ds:Object` holds the OPC `SignatureTime` property with the UTC time of signing.

Every entry of the signed package is written uncompressed, so the output is usually larger than the input.

### Key Algorithm

The declared signature method is always RSA: `http://www.w3.org/2000/09/xmldsig#rsa-sha1` for SHA-1, and `http://www.w3.org/2001/04/xmldsig-more#rsa-sha256`, `rsa-sha384` or `rsa-sha512` for the others. VSIX packages can therefore only be signed with an RSA key. When the key provider holds an EC key (P-256, P-384 or P-521), **SignPackageStream** and **SignPackageFile** raise `EsgcVSIXError` with a message of the form `VSIX: the TsgcPFXKeyProvider key provider holds an EC key; VSIX packages can only be signed with an RSA key`. The check runs before anything is signed, and the provider's `HashAlgorithm` is left unchanged.

### Key provider digest

The key provider hashes `ds:SignedInfo` itself, so it has to use the digest the signature method declares. The signer sets **Hash** on a TsgcWindowsCertStoreProvider, TsgcPEMKeyProvider, TsgcPFXKeyProvider or TsgcPKCS11Provider immediately before signing and restores the provider's previous value afterwards, so the digest the provider is set to does not matter and a provider component shared with other signers is left as it was found.

A provider with no hash setting, which is every cloud provider, signs with SHA-256 only. With such a provider any other **Hash** raises `EsgcVSIXError` with a message of the form `VSIX: the TsgcAWSKMSKeyProvider key provider cannot sign with SHA-384; this provider only supports SHA-256`, rather than producing a package whose declared digest does not match its signature.

**Upgrade note.** Earlier versions declared `rsa-sha256` for SHA-1 and signed with the digest the provider was set to. A SHA-1 package therefore verified only when its signature really was SHA-256, and a SHA-384 or SHA-512 package, or any package signed by a provider that another signer had left at a different digest, did not verify and has to be signed again. A provider limited to SHA-256 now raises the error above for SHA-1, SHA-384 and SHA-512, so use SHA-256 with those providers. Earlier versions also signed with an EC key and produced an ECDSA signature declared as RSA, which no verifier accepted. Such a package has to be signed again with an RSA key.

### Timestamp

When **TSAClient** is assigned, the signer requests an RFC 3161 timestamp over the **Hash** digest of the `ds:Signature` element as it stands before its `ds:Object` elements are added, and embeds the token in a further `ds:Object` of the signature as a XAdES `SignatureTimeStamp`. The timestamp is best effort: when the request fails or returns no token, the package is signed without a timestamp and no error is raised.

### Example: Sign a VSIX package

```pascal
var
  vSigner: TsgcVSIXSigner;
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

      vSigner := TsgcVSIXSigner.Create(nil);
      try
        vSigner.KeyProvider := vPFX;
        vSigner.TSAClient := vTSA;
        vSigner.Hash := haSHA256;
        vSigner.SignPackageFile('MyExtension.vsix',
          'MyExtension.signed.vsix');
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

        TsgcVSIXSigner *vSigner = new TsgcVSIXSigner(NULL);
        try {
            vSigner->KeyProvider = vPFX;
            vSigner->TSAClient = vTSA;
            vSigner->Hash = haSHA256;
            vSigner->SignPackageFile("MyExtension.vsix",
                "MyExtension.signed.vsix");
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
| `KeyProvider: IsgcKeyProvider` | [IsgcKeyProvider](../types/IsgcKeyProvider.md) | `__property _di_IsgcKeyProvider KeyProvider;` | Certificate and RSA private key source used to produce the signature. Required. See Key provider digest. |
| `TSAClient: IsgcTSAClient` | [IsgcTSAClient](../types/IsgcTSAClient.md) | `__property _di_IsgcTSAClient TSAClient;` | RFC 3161 timestamp authority client. When assigned, the signer tries to add a timestamp. See Timestamp. |
| `Hash: TsgcHashAlgorithm` | [TsgcHashAlgorithm](../types/TsgcHashAlgorithm.md) | `__property TsgcHashAlgorithm Hash;` | Digest of every part and of the signature. The declared `ds:SignatureMethod` follows it: `rsa-sha1`, `rsa-sha256`, `rsa-sha384` or `rsa-sha512`. All four values are accepted. |
| `Version: string (read-only)` | `string` | `__property UnicodeString Version /* read-only */;` |  |

## Methods

Delphi

```pascal
function SignPackageStream(aInput, aOutput: TStream): Boolean;
function SignPackageFile(const aInputPath, aOutputPath: string): Boolean;
```

C++Builder

```cpp
bool __fastcall SignPackageStream(TStream * aInput, TStream * aOutput);
bool __fastcall SignPackageFile(const UnicodeString aInputPath, const UnicodeString aOutputPath);
```

| Methods | Description |
| --- | --- |
| `SignPackageStream` | Signs the package held in the input stream, read from its beginning, and writes the signed package to the output stream. Returns **True** on success. |
| `SignPackageFile` | Reads the package from the input path, signs it and writes the signed package to the output path. Returns **True** on success. The two paths must name different files. A missing input file raises `EsgcVSIXError` before the output file is created. |

## Method details

### SignPackageStream

Signs the package held in the input stream, read from its beginning, and writes the signed package to the output stream. Returns **True** on success.

```pascal
function SignPackageStream(aInput, aOutput: TStream): Boolean;
```

```cpp
bool __fastcall SignPackageStream(TStream * aInput, TStream * aOutput);
```

**Returns:** Boolean

### SignPackageFile

Reads the package from the input path, signs it and writes the signed package to the output path. Returns **True** on success. The two paths must name different files. A missing input file raises `EsgcVSIXError` before the output file is created.

```pascal
function SignPackageFile(const aInputPath, aOutputPath: string): Boolean;
```

```cpp
bool __fastcall SignPackageFile(const UnicodeString aInputPath, const UnicodeString aOutputPath);
```

**Returns:** Boolean

