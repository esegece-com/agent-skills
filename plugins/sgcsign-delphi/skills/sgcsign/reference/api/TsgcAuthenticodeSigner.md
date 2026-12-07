# TsgcAuthenticodeSigner

unit: sgcSign_Authenticode

Add `sgcSign_Authenticode` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcSign_Authenticode

Microsoft Authenticode signer for Windows Portable Executable (PE) files: `.exe`, `.dll`, `.sys`, `.ocx`, `.cpl` and `.scr`. Embeds a PKCS#7 SignedData structure into the PE's `IMAGE_DIRECTORY_ENTRY_SECURITY` directory. Supports SHA-1, SHA-256 (default, recommended), SHA-384 and SHA-512 hash algorithms, RFC 3161 timestamp tokens and nested (dual) signatures for legacy + modern verifier compatibility.

Installer packages and application packages keep their signature somewhere else and hash something else, so each has a signer of its own. Use TsgcMSISigner for a Windows Installer package, an `.msi` or an `.msp`, and TsgcAppxSigner for an MSIX or APPX package. Both descend from this component and inherit every property and method described here.

### Signature Levels

- **alBES**: Basic. Produces an Authenticode PKCS#7 SignedData with the signing certificate and signed attributes. No timestamp is attached. The signature will fail validation once the signing certificate expires.
- **alT**: Timestamped (default). Attaches an RFC 3161 timestamp token as an unsigned attribute. The signature remains valid after the signing certificate expires, provided the timestamp was obtained while the certificate was valid. Requires the **TSAClient** property to be assigned.

### Key Algorithm

The `signatureAlgorithm` written into the CMS SignerInfo follows the key that signed, paired with the digest selected by **Hash**. An RSA key produces `rsaEncryption`, and an EC key produces `ecdsa-with-SHA1`, `ecdsa-with-SHA256`, `ecdsa-with-SHA384` or `ecdsa-with-SHA512`, with the parameters field omitted as RFC 5758 requires. So a file signed with an EC key is recognised as signed by Windows and by `signtool`, on the same terms as an RSA one.

**Upgrade note.** Earlier versions declared `rsaEncryption` whatever the key was, so a file signed with an EC key held a structure no verifier could pair with its signature and Windows reported it as carrying no signature at all. Those files have to be signed again with this version; nothing can repair them in place. Output from an RSA key is unchanged, byte for byte.

### PE Image Hash

The digest embedded in `SpcIndirectDataContent` is computed over the PE image with the `CheckSum` field, the `Certificate Table` data directory entry and the certificate table itself excluded, exactly as Microsoft's specification describes. The image is walked with a file cursor that only moves forward, so every byte is covered once whatever order and spacing the sections have on disk.

Two real layouts make that matter. GNU `ld` writes a section whose `SizeOfRawData` is not rounded up to `FileAlignment`, which leaves a gap before the next section starts. UPX gives two sections the same `PointerToRawData`, which puts a section below `SizeOfHeaders` and makes them overlap. Roughly 5% of real signed binaries have one of the two, measured as 552 of 10,458 on one machine.

**Upgrade note.** Earlier versions derived the trailing region from the sum of the section sizes, which is only a file offset when the sections sit back to back, so a binary with either layout was hashed wrongly. **A PE with either layout signed by an earlier version carries a digest Windows rejects and has to be signed again.** Nothing can repair it in place. Output for the ordinary contiguous layout is byte identical, so signing is unaffected for everything else. TsgcAuthenticodeVerifier was reporting the same files as hash-invalid and now verifies them.

### Example: Sign with the Windows Certificate Store

```pascal
var
  vSigner: TsgcAuthenticodeSigner;
  vWinCert: TsgcWindowsCertStoreProvider;
begin
  vWinCert := TsgcWindowsCertStoreProvider.Create(nil);
  try
    vWinCert.SelectCertificateBySubject('My Company');

    vSigner := TsgcAuthenticodeSigner.Create(nil);
    try
      vSigner.KeyProvider := vWinCert;
      vSigner.Hash := ahSHA256;
      vSigner.Level := alBES;
      vSigner.Description := 'My Application';
      vSigner.URL := 'https://www.example.com';
      vSigner.SignFile('app.exe', 'app_signed.exe');
    finally
      vSigner.Free;
    end;
  finally
    vWinCert.Free;
  end;
end;
```

```cpp
TsgcWindowsCertStoreProvider *vWinCert = new TsgcWindowsCertStoreProvider(NULL);
try {
    vWinCert->SelectCertificateBySubject("My Company");

    TsgcAuthenticodeSigner *vSigner = new TsgcAuthenticodeSigner(NULL);
    try {
        vSigner->KeyProvider = vWinCert;
        vSigner->Hash = ahSHA256;
        vSigner->Level = alBES;
        vSigner->Description = "My Application";
        vSigner->URL = "https://www.example.com";
        vSigner->SignFile("app.exe", "app_signed.exe");
    }
    __finally {
        delete vSigner;
    }
}
__finally {
    delete vWinCert;
}
```

### Example: Sign with RFC 3161 Timestamp

```pascal
var
  vSigner: TsgcAuthenticodeSigner;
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

      vSigner := TsgcAuthenticodeSigner.Create(nil);
      try
        vSigner.KeyProvider := vPFX;
        vSigner.TSAClient := vTSA;
        vSigner.Hash := ahSHA256;
        vSigner.Level := alT;
        vSigner.Description := 'My Application';
        vSigner.SignFile('app.exe', 'app_signed.exe');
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

        TsgcAuthenticodeSigner *vSigner = new TsgcAuthenticodeSigner(NULL);
        try {
            vSigner->KeyProvider = vPFX;
            vSigner->TSAClient = vTSA;
            vSigner->Hash = ahSHA256;
            vSigner->Level = alT;
            vSigner->Description = "My Application";
            vSigner->SignFile("app.exe", "app_signed.exe");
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

### Example: Dual Signature (SHA-1 + SHA-256)

For compatibility with legacy Windows verifiers, sign first with SHA-1 and then append a SHA-256 signature to the same PE file.

```pascal
var
  vSigner: TsgcAuthenticodeSigner;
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

      vSigner := TsgcAuthenticodeSigner.Create(nil);
      try
        vSigner.KeyProvider := vPFX;
        vSigner.TSAClient := vTSA;
        vSigner.Level := alT;

        // Primary signature: SHA-1 (legacy)
        vSigner.Hash := ahSHA1;
        vSigner.AppendSignature := False;
        vSigner.SignFile('app.exe', 'app_signed.exe');

        // Nested signature: SHA-256 (modern)
        vSigner.Hash := ahSHA256;
        vSigner.AppendSignature := True;
        vSigner.SignFile('app_signed.exe', 'app_signed.exe');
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

        TsgcAuthenticodeSigner *vSigner = new TsgcAuthenticodeSigner(NULL);
        try {
            vSigner->KeyProvider = vPFX;
            vSigner->TSAClient = vTSA;
            vSigner->Level = alT;

            // Primary signature: SHA-1 (legacy)
            vSigner->Hash = ahSHA1;
            vSigner->AppendSignature = false;
            vSigner->SignFile("app.exe", "app_signed.exe");

            // Nested signature: SHA-256 (modern)
            vSigner->Hash = ahSHA256;
            vSigner->AppendSignature = true;
            vSigner->SignFile("app_signed.exe", "app_signed.exe");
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

### Example: Append a second, independently timestamped signature

Dual-signing a PE locally is three steps: hash the PE with any existing signature stripped, build the new signature and timestamp it on its own, then merge it into the signature that is already there. The timestamp has to be attached **before** the merge. **AddRFC3161Timestamp** always stamps the primary SignerInfo, so stamping after the merge would put the token on the signature that was already in the file instead of on the new one.

```pascal
var
  oSigner: TsgcAuthenticodeSigner;
  oParser: TsgcPEParser;
  oStripped: TsgcPEParser;
  vInput: TBytes;
  vExisting: TBytes;
  vHash: TBytes;
  vNew: TBytes;
  vMerged: TBytes;
  vSigned: TBytes;
begin
  vInput := TFile.ReadAllBytes('app.exe');

  // 1) keep the signature the file already has and hash the PE without it
  oParser := TsgcPEParser.Create;
  try
    oParser.LoadFromBytes(vInput);
    vExisting := oParser.ReadExistingSignature;
    oStripped := TsgcPEParser.Create;
    try
      oStripped.LoadFromBytes(oParser.StripExistingSignature);
      vHash := TsgcPEHasher.ComputeHash(oStripped, paSHA256);
    finally
      oStripped.Free;
    end;
  finally
    oParser.Free;
  end;

  oSigner := TsgcAuthenticodeSigner.Create(nil);
  try
    oSigner.KeyProvider := oProvider;
    oSigner.TSAClient := oTSA;
    oSigner.Level := alBES;

    // 2) build the new signature and timestamp it on its own
    vNew := oSigner.SignHash(vHash, ahSHA256);
    vNew := oSigner.AddRFC3161Timestamp(vNew);

    // 3) merge, then embed the result into the original PE
    vMerged := oSigner.MergeNestedSignature(vExisting, vNew);
  finally
    oSigner.Free;
  end;

  oParser := TsgcPEParser.Create;
  try
    oParser.LoadFromBytes(vInput);
    vSigned := oParser.EmbedSignature(vMerged);
  finally
    oParser.Free;
  end;

  TFile.WriteAllBytes('app.exe', vSigned);
end;
```

```cpp
TBytes vInput = TFile::ReadAllBytes("app.exe");
TBytes vExisting, vHash, vNew, vMerged, vSigned;

// 1) keep the signature the file already has and hash the PE without it
TsgcPEParser *oParser = new TsgcPEParser();
try {
    oParser->LoadFromBytes(vInput);
    vExisting = oParser->ReadExistingSignature();

    TsgcPEParser *oStripped = new TsgcPEParser();
    try {
        oStripped->LoadFromBytes(oParser->StripExistingSignature());
        vHash = TsgcPEHasher::ComputeHash(oStripped, paSHA256);
    }
    __finally {
        delete oStripped;
    }
}
__finally {
    delete oParser;
}

TsgcAuthenticodeSigner *oSigner = new TsgcAuthenticodeSigner(NULL);
try {
    oSigner->KeyProvider = oProvider;
    oSigner->TSAClient = oTSA;
    oSigner->Level = alBES;

    // 2) build the new signature and timestamp it on its own
    vNew = oSigner->SignHash(vHash, ahSHA256);
    vNew = oSigner->AddRFC3161Timestamp(vNew);

    // 3) merge, then embed the result into the original PE
    vMerged = oSigner->MergeNestedSignature(vExisting, vNew);
}
__finally {
    delete oSigner;
}

oParser = new TsgcPEParser();
try {
    oParser->LoadFromBytes(vInput);
    vSigned = oParser->EmbedSignature(vMerged);
}
__finally {
    delete oParser;
}

TFile::WriteAllBytes("app.exe", vSigned);
```

The new signature keeps the timestamp it was given and the signature that was already in the file keeps its own, so `signtool` reports each signature in the resulting PE as timestamped in its own right.

### Embedding additional certificates (cross-signing)

By default the signature carries only the signing certificate. Some scenarios need extra certificates embedded alongside it, most notably kernel-mode driver signing, where the chain to the Microsoft Code Verification Root runs through a cross-certificate that has to travel inside the PKCS#7 itself. Kernel-mode driver validation builds its chain only from the certificates embedded in the signature. It does not pull missing certificates from the machine certificate store the way user-mode verification does. If the cross-certificate is not embedded, the driver can pass `signtool verify` and still fail to load in the kernel.

**AddCertificate**, **AddCertificateFromFile** and **ClearCertificates** add those certificates to the signature, the same job `signtool /ac` does. They are embedded in every signature the component produces, so a certificate added before a **MergeNestedSignature** call is present in the appended nested signature as well.

```pascal
var
  vSigner: TsgcAuthenticodeSigner;
begin
  vSigner := TsgcAuthenticodeSigner.Create(nil);
  try
    vSigner.KeyProvider := vProvider;
    vSigner.Hash := ahSHA256;
    vSigner.AppendSignature := True;

    // signtool /ac equivalent: embed the cross-certificate so the
    // kernel can chain the driver to the Microsoft Code Verification Root
    vSigner.AddCertificateFromFile('MSCV-crosscert.cer');

    vSigner.SignFile('driver.sys', 'driver_signed.sys');
  finally
    vSigner.Free;
  end;
end;
```

```cpp
TsgcAuthenticodeSigner *vSigner = new TsgcAuthenticodeSigner(NULL);
try {
    vSigner->KeyProvider = vProvider;
    vSigner->Hash = ahSHA256;
    vSigner->AppendSignature = true;

    // signtool /ac equivalent: embed the cross-certificate so the
    // kernel can chain the driver to the Microsoft Code Verification Root
    vSigner->AddCertificateFromFile("MSCV-crosscert.cer");

    vSigner->SignFile("driver.sys", "driver_signed.sys");
}
__finally {
    delete vSigner;
}
```

The certificate set is covered by no signature, so this changes only which certificates a verifier can find, never the signature itself. The signing certificate is located by the issuer and serial number its SignerInfo names, so its position in the set does not matter. With no certificates added, or after **ClearCertificates**, the output is byte-identical to a signature produced without the feature.

The certificate set is written in DER `SET OF` order, meaning the member encodings are sorted ascending and compared as octet strings, the shorter one padded at its trailing end with zero octets. That is what X.690 requires, and it is what Windows itself writes in a `.cat` and in a PE alike. The same ordering is applied when the certificates are embedded into a signature that was built elsewhere.

**Upgrade note.** Earlier versions wrote the certificate set in the order the certificates were supplied. **A `.cat` signed with additional certificates by an earlier version is not readable by Windows at all**, which reports `No signature found` and never reaches the SignerInfo, so a catalog that looks signed carries a signature nothing will read. Signing it again with this version repairs it, and that is a repair rather than a regression. A PE with an unsorted set was read without complaint, so nothing has to be signed again for that reason alone. A signature carrying no additional certificates is byte identical to what earlier versions produced, because a set with a single member is returned untouched, so output that never used this feature is unchanged.

### Timestamp an existing signature

**TimestampBytes** adds the timestamp later, to a file that was signed without one or whose timestamp must be replaced. The TSA is reached through **TSAClient**; no key provider is needed, because the signature itself does not change. Nested signatures are stamped one by one, each with its own digest, and a signature that already has a timestamp is left alone unless **aForce** is True. The `sgcsign timestamp` command of the CLI is built on this method, see CLI timestamp command.

```pascal
program ts_sample;

{$APPTYPE CONSOLE}

uses
  Classes, SysUtils, IOUtils,
  sgcSign_TSA, sgcSign_Authenticode;

var
  vSigner: TsgcAuthenticodeSigner;
  vTSA: TsgcTSAClient;
  vData, vStamped: TBytes;
  vCount: Integer;
  vPS: TsgcPowerShellSigner;
begin
  vTSA := TsgcTSAClient.Create(nil);
  try
    vTSA.URL := 'http://timestamp.digicert.com';
    vSigner := TsgcAuthenticodeSigner.Create(nil);
    try
      vSigner.TSAClient := vTSA;
      vData := TFile.ReadAllBytes('app.exe');
      vStamped := vSigner.TimestampBytes(vData, False, vCount);
      if vCount > 0 then
        TFile.WriteAllBytes('app.exe', vStamped)
      else
        WriteLn('Every signature already carries a timestamp');
    finally
      vSigner.Free;
    end;
    vPS := TsgcPowerShellSigner.Create(nil);
    try
      vPS.TSAClient := vTSA;
      vData := TFile.ReadAllBytes('deploy.ps1');
      vStamped := vPS.TimestampBytes(vData, True, vCount);
      TFile.WriteAllBytes('deploy.ps1', vStamped);
    finally
      vPS.Free;
    end;
  finally
    vTSA.Free;
  end;
end.
```

In .NET, namespace `esegece.sgcSign`:

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `KeyProvider: IsgcKeyProvider` | [IsgcKeyProvider](../types/IsgcKeyProvider.md) | `__property _di_IsgcKeyProvider KeyProvider;` | Certificate and private key source used to produce the signature. |
| `TSAClient: IsgcTSAClient` | [IsgcTSAClient](../types/IsgcTSAClient.md) | `__property _di_IsgcTSAClient TSAClient;` | RFC 3161 timestamp authority client. Required when **Level** is `alT`. |
| `Hash: TsgcAuthenticodeHashAlgorithm` | [TsgcAuthenticodeHashAlgorithm](../types/TsgcAuthenticodeHashAlgorithm.md) | `__property TsgcAuthenticodeHashAlgorithm Hash;` | Hash algorithm used for the PE Authenticode digest and the signed attributes. |
| `Level: TsgcAuthenticodeLevel` | [TsgcAuthenticodeLevel](../types/TsgcAuthenticodeLevel.md) | `__property TsgcAuthenticodeLevel Level;` | Signature conformance level (basic or timestamped). |
| `Description: string` | `string` | `__property UnicodeString Description;` | Free-text description stored in the `SpcSpOpusInfo` *programName* field and shown in the Windows UAC/signature dialogs. |
| `URL: string` | `string` | `__property UnicodeString URL;` | Publisher URL stored in the `SpcSpOpusInfo` *moreInfo* field. |
| `AppendSignature: Boolean` | `Boolean` | `__property bool AppendSignature;` | When **True**, adds a nested signature to a PE file that is already signed (dual-signing). When **False**, replaces any existing signature. |
| `IncludeSigningTime: Boolean` | `Boolean` | `__property bool IncludeSigningTime;` | Writes the PKCS#9 *signingTime* signed attribute, which records the clock of the signing machine, or **SigningTime** when that is set. Off by default, matching `signtool`: Windows fills the *Timestamp* column of the Digital Signatures tab from this attribute when the signature carries no countersignature, so a file signed without a TSA would look timestamped while holding no timestamp certificate. Turn it on only when a downstream tool needs the claimed signing time, and remember it is only a claim: nothing but a real TSA token proves when the file was signed. |
| `PageHashes: Boolean` | `Boolean` | `__property bool PageHashes;` | Adds page hashes to the signature, the equivalent of `signtool sign /ph`. Besides the hash of the whole file, the signature then carries one hash for every 4 KB page of the image, so Windows can check each page as it is loaded into memory instead of needing the whole file. The main use is kernel-mode drivers on systems with Memory integrity (HVCI) enabled. SHA-1 signatures carry the version 1 table (OID `1.3.6.1.4.1.311.2.3.1`); SHA-256, SHA-384 and SHA-512 carry version 2 (`1.3.6.1.4.1.311.2.3.2`), the same as signtool. The table is always computed over the unsigned image, also when **AppendSignature** adds a nested signature. It applies to PE files only; the MSI, APPX, catalog and PowerShell signers ignore it. Each page adds 4 bytes plus one digest to the signature, about 9 KB per MB of image with SHA-256. |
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
| `SignFile` | Reads a PE file, computes the Authenticode hash, produces the PKCS#7 signature and writes the signed PE to the output path. Returns **True** on success. |
| `SignStream` | Signs the PE contents of the input stream and writes the signed PE to the output stream. |
| `SignBytes` | Signs the PE image provided as a byte array and returns the signed PE as a byte array. |
| `SignHash` | Builds a complete, standalone Authenticode PKCS#7 from a precomputed Authenticode PE hash, using *aHashAlg* as the digest algorithm regardless of the **Hash** property. This is the pre-hash path, the file itself never has to be read or uploaded, only its hash. The caller computes the hash with `TsgcPEHasher` over a PE whose existing signature has been stripped. |
| `AddCertificate` | Adds one extra certificate to embed in the PKCS#7 certificate set, alongside the signing certificate. This is the component-level equivalent of `signtool /ac`. Pass the raw DER bytes, or a `TsgcX509Certificate` instance (which is cloned, so the caller keeps ownership of the one passed in). Call it once per certificate to add an intermediate CA or a cross-certificate. The added certificates ride into every signature the component builds, including the nested one produced by **MergeNestedSignature**. See Embedding additional certificates. |
| `AddCertificateFromFile` | Loads a certificate from a file and adds it the same way as **AddCertificate**. The file may be PEM or DER; the format is detected from its content. |
| `ClearCertificates` | Removes every certificate added with **AddCertificate** or **AddCertificateFromFile**, returning the certificate set to just the signing certificate. With no additional certificates the signature is byte-identical to one produced without this feature. |
| `MergeNestedSignature` | Appends *aNewPKCS7* to *aOriginalPKCS7* as one more `SPC_NESTED_SIGNATURE` (`1.3.6.1.4.1.311.2.4.1`) unauthenticated attribute on the primary SignerInfo, and returns the rebuilt PKCS#7. Both inputs must be full Authenticode PKCS#7 `ContentInfo` structures, and each keeps whatever it already carries, including its own RFC 3161 timestamp. This is what `signtool` does for the second and every later signature, so calling it repeatedly builds a chain of three or more. It is a pure local DER operation: nothing has to be assigned on the component, neither **KeyProvider** nor **TSAClient**, and no sgcSign Server is involved. |
| `AddRFC3161Timestamp` | Attaches an RFC 3161 timestamp to a PKCS#7 that was produced elsewhere, and returns the rebuilt blob. The token is requested from **TSAClient** over the signature bytes of the primary SignerInfo and stored as the `SPC_RFC3161` unauthenticated attribute, which is what `signtool timestamp` writes. Only **TSAClient** has to be assigned, no key provider is involved. Use it to timestamp a signature that came back from an sgcSign Server or from any other signing service, so the timestamp request leaves your own machine. Raises when the signature already carries a timestamp. |
| `TimestampSignature` | Timestamps a signature that already exists, the way `signtool timestamp` does. Every SignerInfo is visited, nested signatures included, and each one without a timestamp gets an RFC 3161 token over its own signature value, with the digest algorithm it names. **aForce** replaces a timestamp a signer already carries. **aCount** returns how many signers were stamped; when it is 0 the PKCS#7 comes back unchanged. Needs **TSAClient**. See Timestamp an existing signature. |
| `TimestampBytes` | The same for a whole signed file in memory, recognised from its bytes. Delphi: a PE image, a Windows Installer package or a catalog; **TsgcPowerShellSigner** overrides it for scripts. .NET: a PE image or a catalog. MSIX / APPX packages, unsigned files and catalogs without a signer are refused. Returns the file with the stamped signature, or **aData** unchanged when **aCount** is 0. Virtual. |

## Method details

### SignFile

Reads a PE file, computes the Authenticode hash, produces the PKCS#7 signature and writes the signed PE to the output path. Returns **True** on success.

```pascal
function SignFile(const aInputPath, aOutputPath: string): Boolean;
```

```cpp
bool __fastcall SignFile(const UnicodeString aInputPath, const UnicodeString aOutputPath);
```

**Returns:** Boolean

### SignStream

Signs the PE contents of the input stream and writes the signed PE to the output stream.

```pascal
function SignStream(aInput, aOutput: TStream): Boolean;
```

```cpp
bool __fastcall SignStream(TStream * aInput, TStream * aOutput);
```

**Returns:** Boolean

### SignBytes

Signs the PE image provided as a byte array and returns the signed PE as a byte array.

```pascal
function SignBytes(const aData: TBytes): TBytes;
```

```cpp
System::DynamicArray<System::Byte> __fastcall SignBytes(const System::DynamicArray<System::Byte> aData);
```

**Returns:** TBytes

### SignHash

Builds a complete, standalone Authenticode PKCS#7 from a precomputed Authenticode PE hash, using *aHashAlg* as the digest algorithm regardless of the **Hash** property. This is the pre-hash path, the file itself never has to be read or uploaded, only its hash. The caller computes the hash with `TsgcPEHasher` over a PE whose existing signature has been stripped.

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

Adds one extra certificate to embed in the PKCS#7 certificate set, alongside the signing certificate. This is the component-level equivalent of `signtool /ac`. Pass the raw DER bytes, or a `TsgcX509Certificate` instance (which is cloned, so the caller keeps ownership of the one passed in). Call it once per certificate to add an intermediate CA or a cross-certificate. The added certificates ride into every signature the component builds, including the nested one produced by **MergeNestedSignature**. See Embedding additional certificates.

```pascal
procedure AddCertificate(const aCertDER: TBytes);
procedure AddCertificate(aCert: TsgcX509Certificate);
```

```cpp
void __fastcall AddCertificate(const System::DynamicArray<System::Byte> aCertDER);
void __fastcall AddCertificate(TsgcX509Certificate * aCert);
```

### AddCertificateFromFile

Loads a certificate from a file and adds it the same way as **AddCertificate**. The file may be PEM or DER; the format is detected from its content.

```pascal
procedure AddCertificateFromFile(const aFileName: string);
```

```cpp
void __fastcall AddCertificateFromFile(const UnicodeString aFileName);
```

### ClearCertificates

Removes every certificate added with **AddCertificate** or **AddCertificateFromFile**, returning the certificate set to just the signing certificate. With no additional certificates the signature is byte-identical to one produced without this feature.

```pascal
procedure ClearCertificates;
```

```cpp
void __fastcall ClearCertificates();
```

### MergeNestedSignature

Appends *aNewPKCS7* to *aOriginalPKCS7* as one more `SPC_NESTED_SIGNATURE` (`1.3.6.1.4.1.311.2.4.1`) unauthenticated attribute on the primary SignerInfo, and returns the rebuilt PKCS#7. Both inputs must be full Authenticode PKCS#7 `ContentInfo` structures, and each keeps whatever it already carries, including its own RFC 3161 timestamp. This is what `signtool` does for the second and every later signature, so calling it repeatedly builds a chain of three or more. It is a pure local DER operation: nothing has to be assigned on the component, neither **KeyProvider** nor **TSAClient**, and no sgcSign Server is involved.

```pascal
function MergeNestedSignature(const aOriginalPKCS7, aNewPKCS7: TBytes): TBytes;
```

```cpp
System::DynamicArray<System::Byte> __fastcall MergeNestedSignature(const System::DynamicArray<System::Byte> aOriginalPKCS7, const System::DynamicArray<System::Byte> aNewPKCS7);
```

**Returns:** TBytes

### AddRFC3161Timestamp

Attaches an RFC 3161 timestamp to a PKCS#7 that was produced elsewhere, and returns the rebuilt blob. The token is requested from **TSAClient** over the signature bytes of the primary SignerInfo and stored as the `SPC_RFC3161` unauthenticated attribute, which is what `signtool timestamp` writes. Only **TSAClient** has to be assigned, no key provider is involved. Use it to timestamp a signature that came back from an sgcSign Server or from any other signing service, so the timestamp request leaves your own machine. Raises when the signature already carries a timestamp.

```pascal
function AddRFC3161Timestamp(const aPKCS7: TBytes): TBytes;
```

```cpp
System::DynamicArray<System::Byte> __fastcall AddRFC3161Timestamp(const System::DynamicArray<System::Byte> aPKCS7);
```

**Returns:** TBytes

### TimestampSignature

Timestamps a signature that already exists, the way `signtool timestamp` does. Every SignerInfo is visited, nested signatures included, and each one without a timestamp gets an RFC 3161 token over its own signature value, with the digest algorithm it names. **aForce** replaces a timestamp a signer already carries. **aCount** returns how many signers were stamped; when it is 0 the PKCS#7 comes back unchanged. Needs **TSAClient**. See Timestamp an existing signature.

```pascal
function TimestampSignature(const aPKCS7: TBytes; aForce: Boolean; out aCount: Integer): TBytes;
```

```cpp
System::DynamicArray<System::Byte> __fastcall TimestampSignature(const System::DynamicArray<System::Byte> aPKCS7, bool aForce, int &aCount);
```

**Returns:** aPKCS7: TBytes; aForce: Boolean; out aCount: Integer

### TimestampBytes

The same for a whole signed file in memory, recognised from its bytes. Delphi: a PE image, a Windows Installer package or a catalog; **TsgcPowerShellSigner** overrides it for scripts. .NET: a PE image or a catalog. MSIX / APPX packages, unsigned files and catalogs without a signer are refused. Returns the file with the stamped signature, or **aData** unchanged when **aCount** is 0. Virtual.

```pascal
function TimestampBytes(const aData: TBytes; aForce: Boolean; out aCount: Integer): TBytes;
```

```cpp
System::DynamicArray<System::Byte> __fastcall TimestampBytes(const System::DynamicArray<System::Byte> aData, bool aForce, int &aCount);
```

**Returns:** aData: TBytes; aForce: Boolean; out aCount: Integer

