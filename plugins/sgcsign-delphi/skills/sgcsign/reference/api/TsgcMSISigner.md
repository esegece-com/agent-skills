# TsgcMSISigner

unit: sgcSign_MSI

Add `sgcSign_MSI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcSign_MSI

Microsoft Authenticode signer for Windows Installer packages, `.msi` and `.msp`. The signature is a PKCS#7 SignedData structure stored inside the package itself, as the root stream whose name is the single character U+0005 followed by `DigitalSignature`, which is where Windows and `signtool` read it from. Supports SHA-1, SHA-256 (default, recommended), SHA-384 and SHA-512 hash algorithms, RFC 3161 timestamp tokens and nested signatures, so an installer package can carry a chain of signatures the way a program file can.

The component descends from TsgcAuthenticodeSigner and inherits the whole of it. The certificate set, the signed attributes, the `SpcSpOpusInfo` description and URL, the RFC 3161 timestamp and the nested signature merge all behave for a package exactly as they behave for a program file. Only the container and the SIP identifier written into the signature differ.

### Signature Levels

- **alBES**: Basic. Produces an Authenticode PKCS#7 SignedData with the signing certificate and signed attributes. No timestamp is attached. The signature will fail validation once the signing certificate expires.
- **alT**: Timestamped (default). Attaches an RFC 3161 timestamp token as an unsigned attribute. The signature remains valid after the signing certificate expires, provided the timestamp was obtained while the certificate was valid. Requires the **TSAClient** property to be assigned.

### The package digest

A Windows Installer package is a compound file, a small file system of storages and streams held inside one file. The digest embedded in `SpcIndirectDataContent` is computed over that tree rather than over the raw bytes of the file. Each storage contributes the full content of its streams, then the content of its sub-storages in turn, and finally its own CLSID. The children of a storage are visited in the order Authenticode defines, which compares the raw UTF-16LE name bytes of the directory entries and not the decoded names, because installer tables are stored in a private-use encoding that no case rule or locale rule may be applied to. The two signature streams are skipped, so the digest of a signed package is the digest of the package it was made from.

One consequence is worth knowing before a test is written against it. The digest covers stream contents and storage CLSIDs, so a byte changed in the slack space of the container is genuinely not covered, while a byte changed inside any stream is. A negative test therefore has to corrupt real stream data to see the verification fail.

### The MsiDigitalSignatureEx stream

A package may carry a second signature stream, whose name is U+0005 followed by `MsiDigitalSignatureEx`. It holds a pre-hash of the directory metadata that is prepended to the package digest, and its presence changes the value that has to be signed. sgcSign signs the plain package digest and never writes that stream, so any stream of that name found in the input is removed before the digest is taken. Leaving a stale one behind would make Windows compute a different digest and reject the package.

This is the ordinary case rather than a degraded one. Microsoft's own `signtool` writes the extended stream, sgcSign deliberately does not, and packages signed without it verify with no error. That was confirmed against shipping installer databases in `C:\Windows\Installer`, which carry no extended stream and pass `signtool verify /pa` cleanly. The signature sgcSign writes declares which of the two forms was used, so the Windows Installer SIP and the sgcSign verifier both accept it.

### Example: Sign an installer package

```pascal
var
  vSigner: TsgcMSISigner;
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

      vSigner := TsgcMSISigner.Create(nil);
      try
        vSigner.KeyProvider := vPFX;
        vSigner.TSAClient := vTSA;
        vSigner.Hash := ahSHA256;
        vSigner.Level := alT;
        vSigner.Description := 'Acme Setup';
        vSigner.URL := 'https://www.acme.example.com';
        vSigner.SignFile('AcmeSetup.msi', 'AcmeSetup_signed.msi');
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

        TsgcMSISigner *vSigner = new TsgcMSISigner(NULL);
        try {
            vSigner->KeyProvider = vPFX;
            vSigner->TSAClient = vTSA;
            vSigner->Hash = ahSHA256;
            vSigner->Level = alT;
            vSigner->Description = "Acme Setup";
            vSigner->URL = "https://www.acme.example.com";
            vSigner->SignFile("AcmeSetup.msi", "AcmeSetup_signed.msi");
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

Inspect the result on Windows with `signtool.exe verify /pa AcmeSetup_signed.msi`, or open the package from Explorer and read the Digital Signatures tab.

### Example: Dual signature (SHA-1 + SHA-256)

A package can carry more than one signature, for the same reason a program file can. Sign first with SHA-1, then append a SHA-256 signature to the result.

```pascal
var
  vSigner: TsgcMSISigner;
begin
  vSigner := TsgcMSISigner.Create(nil);
  try
    vSigner.KeyProvider := vProvider;
    vSigner.TSAClient := vTSA;
    vSigner.Level := alT;

    // Primary signature: SHA-1 (legacy)
    vSigner.Hash := ahSHA1;
    vSigner.AppendSignature := False;
    vSigner.SignFile('AcmeSetup.msi', 'AcmeSetup_signed.msi');

    // Nested signature: SHA-256 (modern)
    vSigner.Hash := ahSHA256;
    vSigner.AppendSignature := True;
    vSigner.SignFile('AcmeSetup_signed.msi', 'AcmeSetup_signed.msi');
  finally
    vSigner.Free;
  end;
end;
```

```cpp
TsgcMSISigner *vSigner = new TsgcMSISigner(NULL);
try {
    vSigner->KeyProvider = vProvider;
    vSigner->TSAClient = vTSA;
    vSigner->Level = alT;

    // Primary signature: SHA-1 (legacy)
    vSigner->Hash = ahSHA1;
    vSigner->AppendSignature = false;
    vSigner->SignFile("AcmeSetup.msi", "AcmeSetup_signed.msi");

    // Nested signature: SHA-256 (modern)
    vSigner->Hash = ahSHA256;
    vSigner->AppendSignature = true;
    vSigner->SignFile("AcmeSetup_signed.msi", "AcmeSetup_signed.msi");
}
__finally {
    delete vSigner;
}
```

Both signatures cover the same bytes, because the digest is taken with the signature streams out of the container in either pass.

### Example: Sign where the key is, hash where the package is

The package and the key do not have to be on the same machine. The unit splits the work into a local half and a remote half, so only the digest and the signature travel and a multi-gigabyte installer stays where it was built.

| Step | Where | What runs |
| --- | --- | --- |
| 1. Prepare | with the package | **sgcMSIPrepareForSigning** removes both signature streams. The result is the container the digest covers and the container the signature goes back into. |
| 2. Hash | with the package | **sgcMSIComputeHash** over the **prepared** package. |
| 3. Sign | with the key | **SignHash** turns the digest into a complete PKCS#7. This is the only step that needs the certificate. |
| 4. Embed | with the package | **sgcMSIEmbedSignature** writes the PKCS#7 into the **prepared** package. |

**Prepare first, hash the prepared package, then embed into that same prepared package.** Hashing the bytes that arrived, or embedding into them, signs a container that is not the one being shipped, and Windows reports the package as carrying a bad digest. Preparing a package that is already prepared changes nothing, so the step is safe to repeat.

```pascal
var
  vSigner: TsgcMSISigner;
  vHash: TBytes;
  vPKCS7: TBytes;
begin
  // 1. Prepare, on the machine that holds the package.
  sgcMSIPrepareForSigning('AcmeSetup.msi',
    'AcmeSetup.prepared.msi');

  // 2. Hash the PREPARED package, never the bytes that arrived.
  vHash := sgcMSIComputeHash('AcmeSetup.prepared.msi', ahSHA256);

  // 3. Sign the digest, on the machine that holds the key. Over HTTP this
  //    step is POST /api/v1/sign/msi/hash.
  vSigner := TsgcMSISigner.Create(nil);
  try
    vSigner.KeyProvider := vProvider;
    vSigner.TSAClient := vTSA;
    vSigner.Level := alT;
    vPKCS7 := vSigner.SignHash(vHash, ahSHA256);
  finally
    vSigner.Free;
  end;

  // 4. Embed into the SAME prepared package, not into the original.
  sgcMSIEmbedSignature('AcmeSetup.prepared.msi',
    'AcmeSetup.signed.msi', vPKCS7);
end;
```

```cpp
// 1. Prepare, on the machine that holds the package.
sgcMSIPrepareForSigning("AcmeSetup.msi",
    "AcmeSetup.prepared.msi");

// 2. Hash the PREPARED package, never the bytes that arrived.
TBytes vHash = sgcMSIComputeHash("AcmeSetup.prepared.msi",
    ahSHA256);
TBytes vPKCS7;

// 3. Sign the digest, on the machine that holds the key. Over HTTP this
//    step is POST /api/v1/sign/msi/hash.
TsgcMSISigner *vSigner = new TsgcMSISigner(NULL);
try {
    vSigner->KeyProvider = vProvider;
    vSigner->TSAClient = vTSA;
    vSigner->Level = alT;
    vPKCS7 = vSigner->SignHash(vHash, ahSHA256);
}
__finally {
    delete vSigner;
}

// 4. Embed into the SAME prepared package, not into the original.
sgcMSIEmbedSignature("AcmeSetup.prepared.msi",
    "AcmeSetup.signed.msi", vPKCS7);
```

Over a network the middle step becomes POST /api/v1/sign/msi/hash, which takes the hex of the digest and answers with the base64 of the PKCS#7. Steps 1, 2 and 4 stay exactly as they are above.

### Reading a package without signing it

The unit also publishes the pieces the signer and the verifier are built from, so a package can be inspected, digested or checked without producing a signature.

| Name | Kind | Description |
| --- | --- | --- |
| TsgcMSIContainer | class | Reader and writer for the compound file, built on the Windows structured storage API, which is what the Windows Installer SIP itself uses. **OpenFile**, **OpenBytes** and **OpenFromStream** load a package, **Root** exposes the whole tree of entries, **ReadStream** and **ReadRootStream** return stream content, **WriteRootStream** and **DeleteRootStream** change it, **Commit** and **SaveToBytes** write the result back. **IsMSI** and **IsMSP** report which of the two root class identifiers the package carries. |
| TsgcMSIHasher | class | A single class method, **ComputeHash(aContainer, aAlgorithm)**, which returns the Authenticode digest of an open container. |
| TsgcMSIEntry | class | One directory entry of the compound file: its raw name bytes, its decoded name, whether it is a storage or a stream, its CLSID, its size and its children. |
| TsgcMSIEntryKind | enum | `mekStorage` or `mekStream`. |
| sgcMSIIsContainer(const aData: TBytes) | function | True when the bytes open with the compound file header signature, which is the test the signer and the verifier use to recognise a package. |
| sgcMSIReadSignature(const aFilePath: string) sgcMSIReadSignature(const aData: TBytes) | function | Returns the raw PKCS#7 `ContentInfo` held in the signature stream, with no prefix and no wrapper of any kind. Empty when the package carries no signature. |
| sgcMSIComputeHash(const aFilePath: string; aAlgorithm) sgcMSIComputeHash(const aData: TBytes; aAlgorithm) | function | Returns the Authenticode digest of the package as it stands, which is the value a verifier compares against the digest inside `SpcIndirectDataContent`. In a split workflow, run it over the package **sgcMSIPrepareForSigning** returned. |
| sgcMSIPrepareForSigning(const aData: TBytes) sgcMSIPrepareForSigning(const aInputPath, aOutputPath: string) | function | The package with both signature streams removed, which is the container the digest covers and the container the signature is embedded into. A workflow that hashes in one place and signs in another has to hash this package and embed into this package. Preparing a package that is already prepared changes nothing, so the call is safe to repeat. |
| sgcMSIEmbedSignature(const aPrepared, aPKCS7: TBytes) sgcMSIEmbedSignature(const aInputPath, aOutputPath: string; const aPKCS7: TBytes) | function | Writes a complete DER PKCS#7 `ContentInfo` into the `DigitalSignature` stream of a package **sgcMSIPrepareForSigning** returned. No prefix and no wrapper, the stream content is the DER itself. Embedding a second time replaces the signature rather than adding one. An empty signature raises `EsgcMSIError`. |
| EsgcMSIError | exception | Raised for anything the unit refuses: a file that is not a compound file, a missing key provider, a missing timestamp client at `alT` level, or a structured storage call that failed. |

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `KeyProvider: IsgcKeyProvider` | [IsgcKeyProvider](../types/IsgcKeyProvider.md) | `__property _di_IsgcKeyProvider KeyProvider;` | Certificate and private key source used to produce the signature. |
| `TSAClient: IsgcTSAClient` | [IsgcTSAClient](../types/IsgcTSAClient.md) | `__property _di_IsgcTSAClient TSAClient;` | RFC 3161 timestamp authority client. Required when **Level** is `alT`. |
| `Hash: TsgcAuthenticodeHashAlgorithm` | [TsgcAuthenticodeHashAlgorithm](../types/TsgcAuthenticodeHashAlgorithm.md) | `__property TsgcAuthenticodeHashAlgorithm Hash;` | Hash algorithm used for the package digest and the signed attributes. All four values are accepted. |
| `Level: TsgcAuthenticodeLevel` | [TsgcAuthenticodeLevel](../types/TsgcAuthenticodeLevel.md) | `__property TsgcAuthenticodeLevel Level;` | Signature conformance level (basic or timestamped). |
| `Description: string` | `string` | `__property UnicodeString Description;` | Free-text description stored in the `SpcSpOpusInfo` *programName* field and shown in the Windows UAC and signature dialogs when the package is launched. |
| `URL: string` | `string` | `__property UnicodeString URL;` | Publisher URL stored in the `SpcSpOpusInfo` *moreInfo* field. |
| `AppendSignature: Boolean` | `Boolean` | `__property bool AppendSignature;` | When **True**, keeps the signature the package arrived with and nests the new one into it, which is what `signtool /as` does. When **False**, replaces any existing signature. A package with no signature yet is signed as the first signature either way. |
| `IncludeSigningTime: Boolean` | `Boolean` | `__property bool IncludeSigningTime;` | Writes the PKCS#9 *signingTime* signed attribute, which records the clock of the signing machine, or **SigningTime** when that is set. Off by default, matching `signtool`. It is a claim and not a proof: only a real TSA token proves when the package was signed. |
| `PageHashes: Boolean` | `Boolean` | `__property bool PageHashes;` |  |
| `Version: string (read-only)` | `string` | `__property UnicodeString Version /* read-only */;` |  |

## Methods

Delphi

```pascal
function SignFile(const aInputPath, aOutputPath: string): Boolean;
function SignStream(aInput, aOutput: TStream): Boolean;
function SignBytes(const aData: TBytes): TBytes;
function SignHash(const aHash: TBytes; aHashAlg: TsgcAuthenticodeHashAlgorithm): TBytes;
function SignHash(const aHash: TBytes; aHashAlg: TsgcAuthenticodeHashAlgorithm; const aPageHashes: TBytes): TBytes;
procedure AddCertificate(const aCertDER: TBytes);
procedure AddCertificate(aCert: TsgcX509Certificate);
procedure AddCertificateFromFile(const aFileName: string);
procedure ClearCertificates;
function MergeNestedSignature(const aOriginalPKCS7, aNewPKCS7: TBytes): TBytes;
function AddCertificatesToPKCS7(const aPKCS7: TBytes): TBytes;
function AddRFC3161Timestamp(const aPKCS7: TBytes): TBytes;
function TimestampSignature(const aPKCS7: TBytes; aForce: Boolean; out aCount: Integer): TBytes;
function TimestampBytes(const aData: TBytes; aForce: Boolean; out aCount: Integer): TBytes;
```

C++Builder

```cpp
bool __fastcall SignFile(const UnicodeString aInputPath, const UnicodeString aOutputPath);
bool __fastcall SignStream(TStream * aInput, TStream * aOutput);
System::DynamicArray<System::Byte> __fastcall SignBytes(const System::DynamicArray<System::Byte> aData);
System::DynamicArray<System::Byte> __fastcall SignHash(const System::DynamicArray<System::Byte> aHash, TsgcAuthenticodeHashAlgorithm aHashAlg);
System::DynamicArray<System::Byte> __fastcall SignHash(const System::DynamicArray<System::Byte> aHash, TsgcAuthenticodeHashAlgorithm aHashAlg, const System::DynamicArray<System::Byte> aPageHashes);
void __fastcall AddCertificate(const System::DynamicArray<System::Byte> aCertDER);
void __fastcall AddCertificate(TsgcX509Certificate * aCert);
void __fastcall AddCertificateFromFile(const UnicodeString aFileName);
void __fastcall ClearCertificates();
System::DynamicArray<System::Byte> __fastcall MergeNestedSignature(const System::DynamicArray<System::Byte> aOriginalPKCS7, const System::DynamicArray<System::Byte> aNewPKCS7);
System::DynamicArray<System::Byte> __fastcall AddCertificatesToPKCS7(const System::DynamicArray<System::Byte> aPKCS7);
System::DynamicArray<System::Byte> __fastcall AddRFC3161Timestamp(const System::DynamicArray<System::Byte> aPKCS7);
System::DynamicArray<System::Byte> __fastcall TimestampSignature(const System::DynamicArray<System::Byte> aPKCS7, bool aForce, int &aCount);
System::DynamicArray<System::Byte> __fastcall TimestampBytes(const System::DynamicArray<System::Byte> aData, bool aForce, int &aCount);
```

| Methods | Description |
| --- | --- |
| `SignFile` | Reads a Windows Installer package, computes its Authenticode digest, produces the PKCS#7 signature and writes the signed package to the output path. Returns **True** on success. Input and output may name the same file. |
| `SignStream` | Signs the package held in the input stream and writes the signed package to the output stream. The input stream is read from the beginning and left at the position it had on entry. |
| `SignBytes` | Signs the package provided as a byte array and returns the signed package as a byte array. Raises `EsgcMSIError` when the input does not open with the compound file header signature, so a file that is not an installer package is refused before any key is touched. |
| `SignHash` | Builds a complete, standalone Authenticode PKCS#7 from a package digest that was computed elsewhere, using *aHashAlg* as the digest algorithm regardless of the **Hash** property. Compute the digest with **sgcMSIComputeHash** over the package **sgcMSIPrepareForSigning** returned, and embed the result with **sgcMSIEmbedSignature** into that same prepared package. See Sign where the key is, hash where the package is. Called on this component the signature carries the Windows Installer SIP identifier, so it is not interchangeable with the one the base class produces for a program file. |
| `AddCertificate` | Adds one extra certificate to embed in the PKCS#7 certificate set, alongside the signing certificate. The component-level equivalent of `signtool /ac`. See Embedding additional certificates. |
| `AddCertificateFromFile` | Loads a certificate from a PEM or DER file and adds it the same way as **AddCertificate**. |
| `ClearCertificates` | Removes every certificate added with **AddCertificate** or **AddCertificateFromFile**, returning the certificate set to just the signing certificate. |
| `MergeNestedSignature` | Appends *aNewPKCS7* to *aOriginalPKCS7* as one more `SPC_NESTED_SIGNATURE` unauthenticated attribute on the primary SignerInfo, and returns the rebuilt PKCS#7. This is what **AppendSignature** uses internally, and it is a pure local DER operation, so nothing has to be assigned on the component. |
| `AddRFC3161Timestamp` | Attaches an RFC 3161 timestamp to a PKCS#7 that was produced elsewhere, and returns the rebuilt blob. Only **TSAClient** has to be assigned. Raises when the signature already carries a timestamp. |

## Method details

### SignFile

Reads a Windows Installer package, computes its Authenticode digest, produces the PKCS#7 signature and writes the signed package to the output path. Returns **True** on success. Input and output may name the same file.

```pascal
function SignFile(const aInputPath, aOutputPath: string): Boolean;
```

```cpp
bool __fastcall SignFile(const UnicodeString aInputPath, const UnicodeString aOutputPath);
```

**Returns:** Boolean

### SignStream

Signs the package held in the input stream and writes the signed package to the output stream. The input stream is read from the beginning and left at the position it had on entry.

```pascal
function SignStream(aInput, aOutput: TStream): Boolean;
```

```cpp
bool __fastcall SignStream(TStream * aInput, TStream * aOutput);
```

**Returns:** Boolean

### SignBytes

Signs the package provided as a byte array and returns the signed package as a byte array. Raises `EsgcMSIError` when the input does not open with the compound file header signature, so a file that is not an installer package is refused before any key is touched.

```pascal
function SignBytes(const aData: TBytes): TBytes;
```

```cpp
System::DynamicArray<System::Byte> __fastcall SignBytes(const System::DynamicArray<System::Byte> aData);
```

**Returns:** TBytes

### SignHash

Builds a complete, standalone Authenticode PKCS#7 from a package digest that was computed elsewhere, using *aHashAlg* as the digest algorithm regardless of the **Hash** property. Compute the digest with **sgcMSIComputeHash** over the package **sgcMSIPrepareForSigning** returned, and embed the result with **sgcMSIEmbedSignature** into that same prepared package. See Sign where the key is, hash where the package is. Called on this component the signature carries the Windows Installer SIP identifier, so it is not interchangeable with the one the base class produces for a program file.

```pascal
function SignHash(const aHash: TBytes; aHashAlg: TsgcAuthenticodeHashAlgorithm): TBytes;
function SignHash(const aHash: TBytes; aHashAlg: TsgcAuthenticodeHashAlgorithm; const aPageHashes: TBytes): TBytes;
```

```cpp
System::DynamicArray<System::Byte> __fastcall SignHash(const System::DynamicArray<System::Byte> aHash, TsgcAuthenticodeHashAlgorithm aHashAlg);
System::DynamicArray<System::Byte> __fastcall SignHash(const System::DynamicArray<System::Byte> aHash, TsgcAuthenticodeHashAlgorithm aHashAlg, const System::DynamicArray<System::Byte> aPageHashes);
```

**Returns:** TBytes

### AddCertificate

Adds one extra certificate to embed in the PKCS#7 certificate set, alongside the signing certificate. The component-level equivalent of `signtool /ac`. See Embedding additional certificates.

```pascal
procedure AddCertificate(const aCertDER: TBytes);
procedure AddCertificate(aCert: TsgcX509Certificate);
```

```cpp
void __fastcall AddCertificate(const System::DynamicArray<System::Byte> aCertDER);
void __fastcall AddCertificate(TsgcX509Certificate * aCert);
```

### AddCertificateFromFile

Loads a certificate from a PEM or DER file and adds it the same way as **AddCertificate**.

```pascal
procedure AddCertificateFromFile(const aFileName: string);
```

```cpp
void __fastcall AddCertificateFromFile(const UnicodeString aFileName);
```

### ClearCertificates

Removes every certificate added with **AddCertificate** or **AddCertificateFromFile**, returning the certificate set to just the signing certificate.

```pascal
procedure ClearCertificates;
```

```cpp
void __fastcall ClearCertificates();
```

### MergeNestedSignature

Appends *aNewPKCS7* to *aOriginalPKCS7* as one more `SPC_NESTED_SIGNATURE` unauthenticated attribute on the primary SignerInfo, and returns the rebuilt PKCS#7. This is what **AppendSignature** uses internally, and it is a pure local DER operation, so nothing has to be assigned on the component.

```pascal
function MergeNestedSignature(const aOriginalPKCS7, aNewPKCS7: TBytes): TBytes;
```

```cpp
System::DynamicArray<System::Byte> __fastcall MergeNestedSignature(const System::DynamicArray<System::Byte> aOriginalPKCS7, const System::DynamicArray<System::Byte> aNewPKCS7);
```

**Returns:** TBytes

### AddRFC3161Timestamp

Attaches an RFC 3161 timestamp to a PKCS#7 that was produced elsewhere, and returns the rebuilt blob. Only **TSAClient** has to be assigned. Raises when the signature already carries a timestamp.

```pascal
function AddRFC3161Timestamp(const aPKCS7: TBytes): TBytes;
```

```cpp
System::DynamicArray<System::Byte> __fastcall AddRFC3161Timestamp(const System::DynamicArray<System::Byte> aPKCS7);
```

**Returns:** TBytes

