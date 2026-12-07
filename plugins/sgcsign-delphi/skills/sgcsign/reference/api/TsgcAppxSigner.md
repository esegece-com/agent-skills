# TsgcAppxSigner

unit: sgcSign_APPX

Add `sgcSign_APPX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcSign_APPX

Microsoft Authenticode signer for MSIX and APPX packages, and for the bundles built from them. A package is a ZIP container, and the signature becomes one more entry in it, `AppxSignature.p7x`, whose content is the four ASCII bytes `PKCX` followed by the DER PKCS#7 SignedData. That is the entry Windows reads when it installs or validates the package.

The component descends from TsgcAuthenticodeSigner and inherits the whole of it. The certificate set, the signed attributes, the `SpcSpOpusInfo` description and URL and the RFC 3161 timestamp behave for a package exactly as they behave for a program file. Two inherited properties have no room to move here, and the component refuses them rather than ignoring them quietly: **Hash** has to be `ahSHA256`, and **AppendSignature** cannot be used. Both are explained below.

One rule of the format is checked before anything is signed. The `Publisher` the package manifest declares has to be the subject of the signing certificate, and a package where the two differ is not merely unsigned, Windows stops recognising it. See The publisher must match the certificate.

### Signature Levels

- **alBES**: Basic. Produces an Authenticode PKCS#7 SignedData with the signing certificate and signed attributes. No timestamp is attached. The signature will fail validation once the signing certificate expires.
- **alT**: Timestamped (default). Attaches an RFC 3161 timestamp token as an unsigned attribute. The signature remains valid after the signing certificate expires, provided the timestamp was obtained while the certificate was valid. Requires the **TSAClient** property to be assigned.

### The publisher must match the certificate

Windows requires the `Publisher` attribute of the `<Identity>` element in `AppxManifest.xml`, or in `AppxMetadata/AppxBundleManifest.xml` for a bundle, to be identical to the subject of the signing certificate. When the two differ, Windows does not report a bad signature, it stops recognising the container altogether and says *This file format cannot be verified because it is not recognized*. `signtool` refuses the same combination with `0x8007000B`. This is the single most likely reason a package that signed successfully turns out not to work.

The component reads the manifest before it signs and raises `EsgcAppxPublisherError`, a descendant of `EsgcAppxError`, when the two differ. The message names both strings, so it is clear which of the two to change. Nothing is written in that case, and the key is never used.

There are two ways out, whichever suits the project. Sign with a certificate whose subject is the declared publisher, or rebuild the package with the publisher set to the certificate subject. The comparison is made on the distinguished name rather than on the raw string, so ordering conventions, spacing and OID versus short name spellings do not produce a false mismatch. A package that declares no publisher at all is signed, since there is nothing for the certificate to contradict.

**ValidatePublisher** (**True** by default) controls the check, and setting it to **False** turns the check off. Leave it on. Turning it off is for the advanced case where the package has to be produced exactly as it is, for instance to reproduce such a package on purpose, and it does not make Windows any more willing to accept the result.

The same rule reaches the server. POST /api/v1/sign/appx answers `400 bad_request` quoting both strings. On the digest-mode POST /api/v1/sign/appx/hash route the server never sees the package, so it cannot make the comparison; it returns the certificate subject in the `signer_subject` field instead, and the client checks it with **sgcAppxReadPublisher** and **sgcAppxDNMatches** before embedding.

### SHA-256 is the only digest

SHA-256 is the only algorithm Windows accepts for a package, so **Hash** accepts no other value. A signer left at any of the other three raises `EsgcAppxError` with a message naming the property, before the package is read and before the key provider is asked for anything. Refusing is deliberate. Signing with SHA-256 anyway, after the caller asked for SHA-512, would hand back a package whose signature says something the caller did not ask for.

The same constraint reaches the REST endpoint, which answers `400 bad_request` for any other digest, and through it the `sgcsign` command line, where `--hash sha512` and `--format appx` together stop the run.

### What is signed

What Authenticode signs for a package is not a hash of the file. It is a small blob of tagged SHA-256 digests, beginning with the four bytes `APPX`, which covers the payload area, the central directory and end records of the ZIP, `[Content_Types].xml`, `AppxBlockMap.xml`, and `AppxMetadata/CodeIntegrity.cat` when the package carries one. The `OCTET STRING` inside `SpcIndirectDataContent` carries that blob whole, where a program file signature carries a single hash. The blob is always computed over the package without its own signature entry, so a signed package and the unsigned package it was made from produce the same blob.

Because the blob is the signed value rather than a hash of it, the inherited **SignHash** method does not apply to a package: it checks that the value it is given is the exact length of the named digest, and a digest blob is longer than any hash. **SignDigestBlob** is the method that takes a blob, and it is the one a workflow uses when the package is hashed in one place and signed in another. The server exposes the same thing as POST /api/v1/sign/appx/hash. See Sign where the key is, hash where the package is.

### Two things sgcSign does to the package

**The signature part is declared.** `[Content_Types].xml` has to declare the signature part, and the packages `makeappx` produces do not. When the declaration is missing, sgcSign inserts it before the closing element and recompresses that one part, which is what `signtool` does too. Every other entry of the container is copied byte for byte, compressed data and local header alike, because `AppxBlockMap.xml` records the size of each payload file's local header and the compressed size of each of its blocks. A payload entry that is rewritten rather than copied would break the block map even when the uncompressed bytes are identical. A package that already declares the signature part and carries no signature is signed exactly as it arrived, with every byte of it left alone.

**Code integrity catalogs are not generated.** `signtool` also produces `AppxMetadata/CodeIntegrity.cat`. sgcSign does not, and Windows does not require it. When the package already carries one, it is covered by the signature like any other part.

### Example: Sign an MSIX package

```pascal
var
  vSigner: TsgcAppxSigner;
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

      vSigner := TsgcAppxSigner.Create(nil);
      try
        vSigner.KeyProvider := vPFX;
        vSigner.TSAClient := vTSA;
        // SHA-256 is the only digest Windows accepts for a package
        vSigner.Hash := ahSHA256;
        vSigner.Level := alT;
        vSigner.Description := 'Acme Tools';
        vSigner.URL := 'https://www.acme.example.com';
        vSigner.SignFile('AcmeTools.msix', 'AcmeTools_signed.msix');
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

        TsgcAppxSigner *vSigner = new TsgcAppxSigner(NULL);
        try {
            vSigner->KeyProvider = vPFX;
            vSigner->TSAClient = vTSA;
            // SHA-256 is the only digest Windows accepts for a package
            vSigner->Hash = ahSHA256;
            vSigner->Level = alT;
            vSigner->Description = "Acme Tools";
            vSigner->URL = "https://www.acme.example.com";
            vSigner->SignFile("AcmeTools.msix", "AcmeTools_signed.msix");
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

Inspect the result on Windows with `signtool.exe verify /pa AcmeTools_signed.msix`. The publisher pairing has already been checked, since **SignFile** would have raised `EsgcAppxPublisherError` otherwise. Installing the package also requires the certificate to be trusted on the target machine.

### Example: Re-sign a package that is already signed

There is nothing to opt into. A package that carries a signature has it replaced, and no flag is needed, since **AppendSignature** does not apply here.

```pascal
var
  vSigner: TsgcAppxSigner;
  vBlob: TBytes;
begin
  // what the package carries today, empty when it is unsigned
  vBlob := sgcAppxReadSignature('AcmeTools.msix');
  if Length(vBlob) > 0 then
    ShowMessage('Already signed, the signature will be replaced');

  vSigner := TsgcAppxSigner.Create(nil);
  try
    vSigner.KeyProvider := vProvider;
    vSigner.Level := alBES;
    vSigner.SignFile('AcmeTools.msix', 'AcmeTools.msix');
  finally
    vSigner.Free;
  end;
end;
```

```cpp
// what the package carries today, empty when it is unsigned
TBytes vBlob = sgcAppxReadSignature("AcmeTools.msix");
if (vBlob.Length > 0)
    ShowMessage("Already signed, the signature will be replaced");

TsgcAppxSigner *vSigner = new TsgcAppxSigner(NULL);
try {
    vSigner->KeyProvider = vProvider;
    vSigner->Level = alBES;
    vSigner->SignFile("AcmeTools.msix", "AcmeTools.msix");
}
__finally {
    delete vSigner;
}
```

### Example: Sign where the key is, hash where the package is

The package and the key do not have to be on the same machine. The unit splits the work into a local half and a remote half, so only the digest blob and the signature travel and a multi-gigabyte package stays where it was built.

| Step | Where | What runs |
| --- | --- | --- |
| 1. Prepare | with the package | **sgcAppxPrepareForSigning** drops any `AppxSignature.p7x` entry and rewrites `[Content_Types].xml` to declare the signature part. The blob covers `[Content_Types].xml`, so this step changes the value that gets signed. |
| 2. Build the blob | with the package | **sgcAppxComputeDigestBlob** over the **prepared** package. |
| 3. Sign | with the key | **SignDigestBlob** turns the blob into a detached PKCS#7. This is the only step that needs the certificate. |
| 4. Embed | with the package | **sgcAppxEmbedSignature** writes the PKCS#7 into the **prepared** package as `AppxSignature.p7x`, adding the `PKCX` prefix Windows expects. |

**Prepare first, build the blob from the prepared package, then embed into that same prepared package.** Hashing the bytes that arrived produces a blob the signature will not match, because preparation rewrites `[Content_Types].xml` and removes the old signature entry, and Windows reports the package as carrying a bad digest.

The publisher check cannot run inside **SignDigestBlob**, because the package never reaches it. The side that holds the package has to make the comparison itself, with **sgcAppxReadPublisher** and **sgcAppxDNMatches**, before it embeds. See The publisher must match the certificate.

```pascal
var
  vSigner: TsgcAppxSigner;
  vBlob: TBytes;
  vPKCS7: TBytes;
  vPublisher: string;
  vSubject: string;
begin
  // 1. Prepare, on the machine that holds the package.
  sgcAppxPrepareForSigning('AcmeTools.msix',
    'AcmeTools.prepared.msix');

  // 2. Build the blob from the PREPARED package.
  vBlob := sgcAppxComputeDigestBlob('AcmeTools.prepared.msix');

  // 3. Sign the blob, on the machine that holds the key. Over HTTP this
  //    step is POST /api/v1/sign/appx/hash.
  vSigner := TsgcAppxSigner.Create(nil);
  try
    vSigner.KeyProvider := vProvider;
    vSigner.TSAClient := vTSA;
    vSigner.Level := alT;
    vPKCS7 := vSigner.SignDigestBlob(vBlob);
    vSubject := vProvider.GetCertificateSubject;
  finally
    vSigner.Free;
  end;

  // 4. Check the pairing Windows insists on, then embed into the SAME
  //    prepared package. Over HTTP vSubject is the signer_subject field.
  vPublisher := sgcAppxReadPublisher('AcmeTools.prepared.msix');
  if not sgcAppxDNMatches(vPublisher, vSubject) then
    raise Exception.CreateFmt(
      'Publisher %s does not match the signing certificate %s',
      [vPublisher, vSubject]);

  sgcAppxEmbedSignature('AcmeTools.prepared.msix',
    'AcmeTools.signed.msix', vPKCS7);
end;
```

```cpp
// 1. Prepare, on the machine that holds the package.
sgcAppxPrepareForSigning("AcmeTools.msix",
    "AcmeTools.prepared.msix");

// 2. Build the blob from the PREPARED package.
TBytes vBlob = sgcAppxComputeDigestBlob(
    "AcmeTools.prepared.msix");
TBytes vPKCS7;
String vSubject;

// 3. Sign the blob, on the machine that holds the key. Over HTTP this
//    step is POST /api/v1/sign/appx/hash.
TsgcAppxSigner *vSigner = new TsgcAppxSigner(NULL);
try {
    vSigner->KeyProvider = vProvider;
    vSigner->TSAClient = vTSA;
    vSigner->Level = alT;
    vPKCS7 = vSigner->SignDigestBlob(vBlob);
    vSubject = vProvider->GetCertificateSubject();
}
__finally {
    delete vSigner;
}

// 4. Check the pairing Windows insists on, then embed into the SAME
//    prepared package. Over HTTP vSubject is the signer_subject field.
String vPublisher = sgcAppxReadPublisher(
    "AcmeTools.prepared.msix");
if (!sgcAppxDNMatches(vPublisher, vSubject))
    throw Exception("Publisher does not match the certificate");

sgcAppxEmbedSignature("AcmeTools.prepared.msix",
    "AcmeTools.signed.msix", vPKCS7);
```

Over a network the middle step becomes POST /api/v1/sign/appx/hash, which takes the hex of the blob and answers with the base64 of the PKCS#7 and the certificate subject. Steps 1, 2 and 4 stay exactly as they are above.

### Reading a package without signing it

The unit also publishes the pieces the signer and the verifier are built from, so a package can be inspected or digested without producing a signature.

| Name | Kind | Description |
| --- | --- | --- |
| TsgcAppxPackage | class | The ZIP64-aware reader the unit needs. **LoadFromBytes** parses the container, **Count** and **Entries** expose the central directory, **IndexOf** finds an entry by name and **ReadEntry** returns its uncompressed bytes. **CentralOffset**, **CentralSize** and **Zip64** report the layout of the container, which the digest blob depends on. |
| TsgcAppxEntry | record | One central-directory record, with the ZIP64 extra field already resolved: name, compression method, CRC, compressed and uncompressed sizes, and the offsets that let the record and its local record be copied out of the original container untouched. |
| sgcAppxIsContainer(const aData: TBytes) | function | True when the bytes are a ZIP whose central directory carries `AppxBlockMap.xml`. The block map is what the test is made of, since a plain ZIP is not a package and neither is an OPC container without one. It never raises: a container it cannot parse is simply not a package. |
| sgcAppxReadSignature(const aFilePath: string) sgcAppxReadSignature(const aData: TBytes) | function | Returns the PKCS#7 held by `AppxSignature.p7x`, with the four byte `PKCX` prefix already stripped. Empty when the package carries no signature. |
| sgcAppxComputeDigestBlob(const aFilePath: string) sgcAppxComputeDigestBlob(const aData: TBytes) | function | Returns the digest blob of the package, which is the value a verifier compares against the `OCTET STRING` inside `SpcIndirectDataContent`. In a split workflow, run it over the package **sgcAppxPrepareForSigning** returned. |
| sgcAppxPrepareForSigning(const aPackage: TBytes) sgcAppxPrepareForSigning(const aInputPath, aOutputPath: string) | function | The package as it will be signed, with any `AppxSignature.p7x` entry dropped and `[Content_Types].xml` rewritten to declare the signature part. A workflow that hashes in one place and signs in another has to build the blob from this package and embed into this package. |
| sgcAppxEmbedSignature(const aPrepared, aPKCS7: TBytes) sgcAppxEmbedSignature(const aInputPath, aOutputPath: string; const aPKCS7: TBytes) | function | Writes the PKCS#7 into the package as the `AppxSignature.p7x` entry, prefixed with the four ASCII bytes `PKCX` that Windows expects there. The input must be what **sgcAppxPrepareForSigning** returned. |
| sgcAppxReadPublisher(const aPackage: TBytes) sgcAppxReadPublisher(const aFilePath: string) | function | The `Publisher` attribute of the `<Identity>` element in `AppxManifest.xml`, or in `AppxMetadata/AppxBundleManifest.xml` for a bundle. Empty when the package declares none. |
| sgcAppxDNMatches(const aLeft, aRight: string) | function | True when two distinguished names denote the same DN. The type and value pairs are compared rather than the strings, so ordering conventions, spacing and OID versus short name spellings do not produce a false mismatch. Pair it with **sgcAppxReadPublisher** to check a package against a certificate subject the caller learned elsewhere. |
| EsgcAppxError | exception | Raised for anything the unit refuses: a container that is not a package, a digest other than SHA-256, **AppendSignature** set, a missing key provider, a missing timestamp client at `alT` level, a blob that is not the shape **sgcAppxComputeDigestBlob** produces, or a malformed ZIP. |
| EsgcAppxPublisherError | exception | A descendant of `EsgcAppxError`, raised only when the manifest publisher is not the signing certificate subject. The message names both strings. Catch this one on its own to tell a pairing problem apart from every other reason a package is refused. |

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `ValidatePublisher: Boolean` | `Boolean` | `__property bool ValidatePublisher;` | Refuse to sign when the `Publisher` the package manifest declares is not the subject of the signing certificate. On by default, because Windows refuses such a package outright. Set it to **False** only for the advanced case where the package has to be produced exactly as it is. See The publisher must match the certificate. |
| `KeyProvider: IsgcKeyProvider` | [IsgcKeyProvider](../types/IsgcKeyProvider.md) | `__property _di_IsgcKeyProvider KeyProvider;` | Certificate and private key source used to produce the signature. |
| `TSAClient: IsgcTSAClient` | [IsgcTSAClient](../types/IsgcTSAClient.md) | `__property _di_IsgcTSAClient TSAClient;` | RFC 3161 timestamp authority client. Required when **Level** is `alT`. |
| `Hash: TsgcAuthenticodeHashAlgorithm` | [TsgcAuthenticodeHashAlgorithm](../types/TsgcAuthenticodeHashAlgorithm.md) | `__property TsgcAuthenticodeHashAlgorithm Hash;` | **SHA-256 only.** Any other value raises `EsgcAppxError` before the package is touched, because SHA-256 is the only digest Windows accepts for a package. See SHA-256 is the only digest. |
| `Level: TsgcAuthenticodeLevel` | [TsgcAuthenticodeLevel](../types/TsgcAuthenticodeLevel.md) | `__property TsgcAuthenticodeLevel Level;` | Signature conformance level (basic or timestamped). |
| `Description: string` | `string` | `__property UnicodeString Description;` | Free-text description stored in the `SpcSpOpusInfo` *programName* field. |
| `URL: string` | `string` | `__property UnicodeString URL;` | Publisher URL stored in the `SpcSpOpusInfo` *moreInfo* field. |
| `AppendSignature: Boolean` | `Boolean` | `__property bool AppendSignature;` | **Not supported.** Setting it to **True** raises `EsgcAppxError`. Windows reads exactly one `AppxSignature.p7x` from a package and stops at its primary SignerInfo, so a nested signature would be written and never looked at. Signing a package that is already signed replaces the signature it carries. |
| `IncludeSigningTime: Boolean` | `Boolean` | `__property bool IncludeSigningTime;` | Writes the PKCS#9 *signingTime* signed attribute, which records the clock of the signing machine, or **SigningTime** when that is set. Off by default, matching `signtool`. It is a claim and not a proof: only a real TSA token proves when the package was signed. |
| `PageHashes: Boolean` | `Boolean` | `__property bool PageHashes;` |  |
| `Version: string (read-only)` | `string` | `__property UnicodeString Version /* read-only */;` |  |

## Methods

Delphi

```pascal
function SignFile(const aInputPath, aOutputPath: string): Boolean;
function SignStream(aInput, aOutput: TStream): Boolean;
function SignBytes(const aData: TBytes): TBytes;
function SignDigestBlob(const aBlob: TBytes): TBytes;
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
System::DynamicArray<System::Byte> __fastcall SignDigestBlob(const System::DynamicArray<System::Byte> aBlob);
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
| `SignFile` | Reads an MSIX or APPX package, computes its digest blob, produces the PKCS#7 signature and writes the signed package to the output path. Returns **True** on success. Input and output may name the same file. |
| `SignStream` | Signs the package held in the input stream and writes the signed package to the output stream. The input stream is read from the beginning and left at the position it had on entry. |
| `SignBytes` | Signs the package provided as a byte array and returns the signed package as a byte array. Raises `EsgcAppxError` when the container carries no `AppxBlockMap.xml` or no `[Content_Types].xml`, so a plain ZIP, or an OPC container that is not a package, is refused before any key is touched. Raises `EsgcAppxPublisherError` when the manifest publisher is not the certificate subject, unless **ValidatePublisher** has been turned off. |
| `SignDigestBlob` | Signs a digest blob that **sgcAppxComputeDigestBlob** produced and returns the detached PKCS#7, so the signing side never needs the package itself. The blob is checked for shape first, the `APPX` marker followed by 4 to 6 tagged SHA-256 digests, because a plain digest sent here would come back as a well formed PKCS#7 that Windows rejects only once the package is installed. The publisher check cannot run here, so the side that holds the package has to make it. See Sign where the key is, hash where the package is. |
| `AddCertificate` | Adds one extra certificate to embed in the PKCS#7 certificate set, alongside the signing certificate. The component-level equivalent of `signtool /ac`. See Embedding additional certificates. |
| `AddCertificateFromFile` | Loads a certificate from a PEM or DER file and adds it the same way as **AddCertificate**. |
| `ClearCertificates` | Removes every certificate added with **AddCertificate** or **AddCertificateFromFile**, returning the certificate set to just the signing certificate. |
| `MergeNestedSignature` | Inherited, and a pure local DER operation on two PKCS#7 blobs. It has no use for a package, since Windows reads only the primary SignerInfo of the single signature entry. |
| `AddRFC3161Timestamp` | Attaches an RFC 3161 timestamp to a PKCS#7 that was produced elsewhere, and returns the rebuilt blob. Only **TSAClient** has to be assigned. Raises when the signature already carries a timestamp. |

## Method details

### SignFile

Reads an MSIX or APPX package, computes its digest blob, produces the PKCS#7 signature and writes the signed package to the output path. Returns **True** on success. Input and output may name the same file.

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

Signs the package provided as a byte array and returns the signed package as a byte array. Raises `EsgcAppxError` when the container carries no `AppxBlockMap.xml` or no `[Content_Types].xml`, so a plain ZIP, or an OPC container that is not a package, is refused before any key is touched. Raises `EsgcAppxPublisherError` when the manifest publisher is not the certificate subject, unless **ValidatePublisher** has been turned off.

```pascal
function SignBytes(const aData: TBytes): TBytes;
```

```cpp
System::DynamicArray<System::Byte> __fastcall SignBytes(const System::DynamicArray<System::Byte> aData);
```

**Returns:** TBytes

### SignDigestBlob

Signs a digest blob that **sgcAppxComputeDigestBlob** produced and returns the detached PKCS#7, so the signing side never needs the package itself. The blob is checked for shape first, the `APPX` marker followed by 4 to 6 tagged SHA-256 digests, because a plain digest sent here would come back as a well formed PKCS#7 that Windows rejects only once the package is installed. The publisher check cannot run here, so the side that holds the package has to make it. See Sign where the key is, hash where the package is.

```pascal
function SignDigestBlob(const aBlob: TBytes): TBytes;
```

```cpp
System::DynamicArray<System::Byte> __fastcall SignDigestBlob(const System::DynamicArray<System::Byte> aBlob);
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

Inherited, and a pure local DER operation on two PKCS#7 blobs. It has no use for a package, since Windows reads only the primary SignerInfo of the single signature entry.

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

