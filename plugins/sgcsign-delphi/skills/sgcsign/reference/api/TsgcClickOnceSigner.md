# TsgcClickOnceSigner

unit: sgcSign_ClickOnce

Add `sgcSign_ClickOnce` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcSign_ClickOnce

Signer for ClickOnce and VSTO manifests, the deployment manifest (`.application`, `.vsto`) and the application manifest (`.manifest`). The signature is an enveloped W3C XML-DSig `ds:Signature` element placed at the end of the manifest root element, after a `publisherIdentity` element that names the publisher. Supports SHA-1, SHA-256 (default), SHA-384 and SHA-512 with RSA keys.

The signer builds the signature with the XML-DSig engine that TsgcXMLDSigSigner uses.

### How It Works

1. The `publisherIdentity` element and the `ds:Signature` element the manifest already holds, if any, are removed, so a signed manifest can be signed again.
2. A new `publisherIdentity` element is inserted before the closing tag of the root element. Its `name` comes from **PublisherName**, and its `issuerKeyHash` is the SHA-1 of the DER encoded signing certificate, in uppercase hexadecimal.
3. When **TSAClient** is assigned, the timestamp comment is inserted at the same place, see Timestamp.
4. **Hash** is set on the key provider, see Key provider digest.
5. An enveloped signature is computed over the whole manifest. The single `ds:Reference` has an empty URI and two transforms, `enveloped-signature` and Exclusive XML Canonicalization with comments (`http://www.w3.org/2001/10/xml-exc-c14n#WithComments`), which is also the canonicalization method of `ds:SignedInfo`.
6. The `ds:Signature` element, with the signing certificate in `ds:KeyInfo/ds:X509Data`, is inserted before the closing tag of the root element.

### Key Algorithm

The declared signature method is always RSA: `http://www.w3.org/2000/09/xmldsig#rsa-sha1` for SHA-1, and `http://www.w3.org/2001/04/xmldsig-more#rsa-sha256`, `rsa-sha384` or `rsa-sha512` for the others. EC keys are not supported, and the signer does not check the key type, so sign with a certificate that carries an RSA key.

### Key provider digest

The key provider hashes `ds:SignedInfo` itself, so it has to use the digest the signature method declares. Before signing, the signer sets **Hash** on a TsgcWindowsCertStoreProvider, TsgcPEMKeyProvider or TsgcPFXKeyProvider, through the same helper TsgcXMLDSigSigner uses, and like that signer it leaves the value on the provider afterwards.

Every other provider, TsgcPKCS11Provider and the cloud providers included, is used with SHA-256 only. With such a provider any other **Hash** raises `EsgcClickOnceError` with a message of the form `ClickOnce: the TsgcPKCS11Provider key provider cannot sign with SHA-384, this provider only supports SHA-256`, rather than producing a manifest whose declared digest does not match its signature.

**Upgrade note.** Earlier versions declared `rsa-sha256` for SHA-1 and signed with the digest the provider was set to. A SHA-1 manifest therefore verified only because its signature really was SHA-256, and a SHA-384 or SHA-512 manifest signed by a provider set to another digest did not verify and has to be signed again. A provider limited to SHA-256 now raises the error above for SHA-1, SHA-384 and SHA-512, so use SHA-256 with those providers.

### Timestamp

The signature is not timestamped. When **TSAClient** is assigned, the signer only inserts an XML comment of the form `<!-- TSA: http://timestamp.example.com -->`, holding the URL the client is configured with, before the closing tag of the root element. No request is sent to the timestamp authority and no RFC 3161 token is embedded in the manifest.

### Example: Sign a ClickOnce deployment manifest

```pascal
var
  vSigner: TsgcClickOnceSigner;
  vPFX: TsgcPFXKeyProvider;
begin
  vPFX := TsgcPFXKeyProvider.Create(nil);
  try
    vPFX.FileName := 'cert.pfx';
    vPFX.Password := 'secret';
    vPFX.LoadFromFile;

    vSigner := TsgcClickOnceSigner.Create(nil);
    try
      vSigner.KeyProvider := vPFX;
      vSigner.Hash := haSHA256;
      vSigner.PublisherName := 'Acme Corporation';
      vSigner.SignManifestFile('AcmeApp.application',
        'AcmeApp_signed.application');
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
    vPFX->FileName = "cert.pfx";
    vPFX->Password = "secret";
    vPFX->LoadFromFile();

    TsgcClickOnceSigner *vSigner = new TsgcClickOnceSigner(NULL);
    try {
        vSigner->KeyProvider = vPFX;
        vSigner->Hash = haSHA256;
        vSigner->PublisherName = "Acme Corporation";
        vSigner->SignManifestFile("AcmeApp.application",
            "AcmeApp_signed.application");
    }
    __finally {
        delete vSigner;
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
| `TSAClient: IsgcTSAClient` | [IsgcTSAClient](../types/IsgcTSAClient.md) | `__property _di_IsgcTSAClient TSAClient;` | When assigned, the URL of the timestamp authority is written into the manifest as an XML comment. No timestamp is requested or embedded. See Timestamp. |
| `Hash: TsgcHashAlgorithm` | [TsgcHashAlgorithm](../types/TsgcHashAlgorithm.md) | `__property TsgcHashAlgorithm Hash;` | Digest of the document reference and of the signature. The declared `ds:SignatureMethod` follows it: `rsa-sha1`, `rsa-sha256`, `rsa-sha384` or `rsa-sha512`. All four values are accepted. |
| `PublisherName: string` | `string` | `__property UnicodeString PublisherName;` | Value of the `name` attribute of the `publisherIdentity` element. When empty, the common name (CN) of the certificate subject is used, and the whole subject when it has no CN. |
| `Version: string (read-only)` | `string` | `__property UnicodeString Version /* read-only */;` |  |

## Methods

Delphi

```pascal
function SignManifestXML(const aXML: string): string;
function SignManifestStream(aInput, aOutput: TStream): Boolean;
function SignManifestFile(const aInputPath, aOutputPath: string): Boolean;
```

C++Builder

```cpp
UnicodeString __fastcall SignManifestXML(const UnicodeString aXML);
bool __fastcall SignManifestStream(TStream * aInput, TStream * aOutput);
bool __fastcall SignManifestFile(const UnicodeString aInputPath, const UnicodeString aOutputPath);
```

| Methods | Description |
| --- | --- |
| `SignManifestXML` | Signs the manifest provided as a string and returns the signed manifest. An empty string raises `EsgcClickOnceError`. |
| `SignManifestStream` | Reads the whole input stream from its beginning as UTF-8, signs the manifest and writes the signed manifest to the output stream as UTF-8 without a byte order mark. Returns **True** on success. |
| `SignManifestFile` | Reads the manifest from the input path, signs it and writes the signed manifest to the output path. Returns **True** on success. The two paths must name different files. A missing input file raises `EsgcClickOnceError` before the output file is created. |

## Method details

### SignManifestXML

Signs the manifest provided as a string and returns the signed manifest. An empty string raises `EsgcClickOnceError`.

```pascal
function SignManifestXML(const aXML: string): string;
```

```cpp
UnicodeString __fastcall SignManifestXML(const UnicodeString aXML);
```

**Returns:** string

### SignManifestStream

Reads the whole input stream from its beginning as UTF-8, signs the manifest and writes the signed manifest to the output stream as UTF-8 without a byte order mark. Returns **True** on success.

```pascal
function SignManifestStream(aInput, aOutput: TStream): Boolean;
```

```cpp
bool __fastcall SignManifestStream(TStream * aInput, TStream * aOutput);
```

**Returns:** Boolean

### SignManifestFile

Reads the manifest from the input path, signs it and writes the signed manifest to the output path. Returns **True** on success. The two paths must name different files. A missing input file raises `EsgcClickOnceError` before the output file is created.

```pascal
function SignManifestFile(const aInputPath, aOutputPath: string): Boolean;
```

```cpp
bool __fastcall SignManifestFile(const UnicodeString aInputPath, const UnicodeString aOutputPath);
```

**Returns:** Boolean

