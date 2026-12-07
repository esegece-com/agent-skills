# TsgcPowerShellSigner

unit: sgcSign_Authenticode

Add `sgcSign_Authenticode` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcSign_Authenticode

Microsoft Authenticode signer for PowerShell scripts and the other text files the PowerShell Subject Interface Package (SIP) signs: `.ps1`, `.psm1`, `.psd1`, `.ps1xml`, `.psc1`, `.cdxml` and `.mof`. A script is not signed the way a program file is. There is no container: the PKCS#7 SignedData is written in base64 inside a comment block appended at the end of the file, and what the digest covers is the *text* of the file rather than its bytes.

The component descends from TsgcAuthenticodeSigner and inherits the whole of it. **Hash**, **Level**, **TSAClient**, **Description**, **URL**, **IncludeSigningTime** and **AddCertificate** behave for a script exactly as they behave for a program file. Only the subject, the SIP identifier written into the signature and the place the signature is stored differ. One inherited property does not apply, **AppendSignature**, which is described under Re-signing replaces the block.

No Windows API is called from here, so a Linux or macOS build agent signs a script exactly as it signs a PE image, and Windows `Get-AuthenticodeSignature` accepts the result. **CodePage** is the one place where the platform can still show through.

### Signature Levels

- **alBES**: Basic. Produces an Authenticode PKCS#7 SignedData with the signing certificate and signed attributes. No timestamp is attached. The signature will fail validation once the signing certificate expires.
- **alT**: Timestamped (default). Attaches an RFC 3161 timestamp token as an unsigned attribute. The signature remains valid after the signing certificate expires, provided the timestamp was obtained while the certificate was valid. Requires the **TSAClient** property to be assigned, and signing without it raises `TSAClient is required for Authenticode-T level`.

### File types and block styles

Seven extensions are signed this way and all seven carry the same SIP identifier, so what is signed underneath is identical for the three styles. Only the comment delimiters of the block differ, because the block has to be a comment in the language of the file it is appended to. The style follows from the extension and from nothing else.

| Extensions | TsgcPowerShellBlockStyle | Marker line |
| --- | --- | --- |
| `.ps1`, `.psm1`, `.psd1` | `pbsScript` | `# SIG # Begin signature block` |
| `.ps1xml`, `.psc1`, `.cdxml` | `pbsXML` | `<!-- SIG # Begin signature block -->` |
| `.mof` | `pbsMOF` | `/* SIG # Begin signature block */` |

**SignFile** reads the style off the extension of the input path. **SignStream** and **SignBytes** take it as the *aStyle* argument, because neither a stream nor a byte array carries a name, and both default to `pbsScript`. An extension that is none of the seven is treated as `pbsScript`.

The `.js` and `.vbs` files Windows also signs are handled by a different SIP, with a block of its own, and are not this.

### What is signed

The digest covers the text of the file, not its bytes. The file is read as characters in its own encoding and hashed as UTF-16LE, with no line ending normalised, no trailing whitespace trimmed and no final newline added or removed. Everything from the CRLF that precedes the begin marker line onwards is outside the digest, which is why a signed script re-hashes to the value it carries and can be signed again without keeping the original around.

The signature block itself is appended at the end of the file, written in the encoding the file was read in, at 64 base64 characters per line, and every line inside the block ends with CRLF whatever the rest of the file uses. That is what Windows writes as well.

### How the text is decoded

This is the one thing about a script signature that is not the same on every machine, and it cannot be made so. The PowerShell SIP reads a file with no byte order mark through `CP_ACP`, the ANSI code page of the machine that signs it, so the very same bytes hash to two different values on a Western and on a Central European Windows. There is no `CP_ACP` at all off Windows.

- A **UTF-8 byte order mark** is honoured and the file is read as UTF-8. **CodePage** is not consulted.
- A **UTF-16LE byte order mark** is honoured and the file is read as UTF-16LE. **CodePage** is not consulted.
- A file with **no byte order mark** is read through **CodePage**, which defaults to the system ANSI code page on Windows and to 1252, the Western default, on every other platform. A pure ASCII script, the common case by far, therefore hashes identically on every platform.
- **UTF-16 with no byte order mark** is refused unless **CodePage** is set to `1200`. Windows guesses at such a file with the `IsTextUnicode` heuristic, and a wrong guess produces a valid-looking signature over the wrong characters, so it is not guessed at here. Setting **CodePage** to 1200 declares the file UTF-16LE and is the only way one is signed.
- **UTF-16BE** is not supported and is refused with a message saying so. Windows refuses one as well, with `ERROR_INVALID_DATA`. Save the file as UTF-8 with a byte order mark, or as UTF-16LE.

Anything holding non-ASCII text is better saved as UTF-8 with a byte order mark, because such a file ignores **CodePage** entirely and is machine-independent. 1252, 28591 and 65001 are always available; any other code page is resolved through the RTL and a value the platform does not carry raises an error naming it.

### Re-signing replaces the block

**AppendSignature** is ignored. A script carries one signature block, there is no nested form for one, and a second block appended by hand makes Windows report the file as not signed. Signing a file that already carries a block therefore keeps everything above the block, and only that, and writes a new block in place of the old one. Signing the same script twice in a row gives a file with exactly one signature both times.

To carry more than one signature over the same material, sign a catalog with TsgcAuthenticodeSigner instead, where nesting is available.

### A stray marker line is refused

The scan that finds an existing block cannot tell a real block apart from a marker line written into the text of the script, a here-string or a documentation example for instance. Signing such a file would silently drop everything below that line and produce a file Windows calls not signed, so it is refused instead. The check runs before anything is cut, and `EsgcAuthenticodeError` carries the marker text it found:

```bash
The script content contains a "# SIG # Begin signature block" marker line that
does not start a signature block at the end of the file, so the script cannot
be signed
```

Windows refuses such files too. A marker line that *does* head a well formed block at the end of the file is an ordinary signed script and is signed again with no complaint.

### Verifying a signed script

TsgcAuthenticodeVerifier verifies a signed script. A script is the one subject whose kind cannot be read out of its bytes, since it is text and carries no header, so the verifier recognises one **by its extension**, which is what Windows does as well: the PowerShell SIP is registered per extension. The verifier has a **CodePage** property of its own, with the same meaning, the same default and the same `1200` declaration, and it has to be set to the value the script was signed under. A file whose extension is none of the seven is read as a container instead, as a PE image, an installer package, an MSIX package or a catalog.

### Example: Sign a PowerShell script

```pascal
var
  vSigner: TsgcPowerShellSigner;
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

      vSigner := TsgcPowerShellSigner.Create(nil);
      try
        vSigner.KeyProvider := vPFX;
        vSigner.TSAClient := vTSA;
        vSigner.Hash := ahSHA256;
        vSigner.Level := alT;
        vSigner.Description := 'Acme deploy script';
        vSigner.URL := 'https://www.acme.example.com';
        // The block style comes from the .ps1 extension.
        vSigner.SignFile('deploy.ps1', 'deploy_signed.ps1');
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

        TsgcPowerShellSigner *vSigner = new TsgcPowerShellSigner(NULL);
        try {
            vSigner->KeyProvider = vPFX;
            vSigner->TSAClient = vTSA;
            vSigner->Hash = ahSHA256;
            vSigner->Level = alT;
            vSigner->Description = "Acme deploy script";
            vSigner->URL = "https://www.acme.example.com";
            vSigner->SignFile("deploy.ps1", "deploy_signed.ps1");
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

Check the result on a Windows host with `Get-AuthenticodeSignature deploy_signed.ps1`, which reports `Status: Valid` for a script signed by sgcSign, including one signed on Linux.

### Example: Sign a types file and declare the code page

A `.ps1xml` takes the XML comment style, which **SignFile** reads off the extension. The script here holds non-ASCII text and carries no byte order mark, so the code page it was saved in is stated rather than left to the machine.

```pascal
var
  vSigner: TsgcPowerShellSigner;
  vPFX: TsgcPFXKeyProvider;
begin
  vPFX := TsgcPFXKeyProvider.Create(nil);
  try
    vPFX.FileName := 'cert.pfx';
    vPFX.Password := 'secret';
    vPFX.LoadFromFile;

    vSigner := TsgcPowerShellSigner.Create(nil);
    try
      vSigner.KeyProvider := vPFX;
      vSigner.Level := alBES;
      vSigner.CodePage := 1252;
      vSigner.SignFile('Acme.Types.ps1xml',
        'Acme.Types_signed.ps1xml');
    finally
      vSigner.Free;
    end;
  finally
    vPFX.Free;
  end;
end;
```

### Example: Sign a script held in a stream

A stream carries no name, so the block style is passed in. **SignBytes** takes it the same way.

```pascal
var
  vSigner: TsgcPowerShellSigner;
  vPFX: TsgcPFXKeyProvider;
  vInput: TMemoryStream;
  vOutput: TMemoryStream;
begin
  vPFX := TsgcPFXKeyProvider.Create(nil);
  try
    vPFX.FileName := 'cert.pfx';
    vPFX.Password := 'secret';
    vPFX.LoadFromFile;

    vSigner := TsgcPowerShellSigner.Create(nil);
    try
      vSigner.KeyProvider := vPFX;
      vSigner.Level := alBES;

      vInput := TMemoryStream.Create;
      vOutput := TMemoryStream.Create;
      try
        vInput.LoadFromFile('Acme.Format.ps1xml');
        // No name to read, so the XML comment form is named here.
        vSigner.SignStream(vInput, vOutput, pbsXML);
        vOutput.SaveToFile('Acme.Format_signed.ps1xml');
      finally
        vOutput.Free;
        vInput.Free;
      end;
    finally
      vSigner.Free;
    end;
  finally
    vPFX.Free;
  end;
end;
```

### Example: Verify a signed script

```pascal
var
  vVerifier: TsgcAuthenticodeVerifier;
  vResult: TsgcAuthenticodeVerifyResult;
begin
  vVerifier := TsgcAuthenticodeVerifier.Create(nil);
  try
    // The same code page the script was signed under.
    vVerifier.CodePage := 1252;
    vResult := vVerifier.Verify('deploy_signed.ps1');
    if vResult.Valid then
      ShowMessage('Signed by: ' + vResult.SubjectName)
    else
      ShowMessage('Invalid: ' + vResult.ErrorMessage);
  finally
    vVerifier.Free;
  end;
end;
```

### Timestamp a signed script

A script signed without a timestamp gets one later with **TimestampBytes** and a **TSAClient**. Set **CodePage** first for a script without a byte order mark, as for signing. The program below stamps an executable with **TsgcAuthenticodeSigner** and then replaces the timestamp of a script with **TsgcPowerShellSigner**.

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

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `CodePage: Integer` | `Integer` | `__property int CodePage;` | The code page a file that carries no byte order mark is read in. See How the text is decoded. |
| `KeyProvider: IsgcKeyProvider` | [IsgcKeyProvider](../types/IsgcKeyProvider.md) | `__property _di_IsgcKeyProvider KeyProvider;` | Certificate and private key source used to produce the signature. Signing with no provider assigned raises `EsgcAuthenticodeError` with the message `KeyProvider is not assigned`. |
| `TSAClient: IsgcTSAClient` | [IsgcTSAClient](../types/IsgcTSAClient.md) | `__property _di_IsgcTSAClient TSAClient;` | RFC 3161 timestamp authority client. Required when **Level** is `alT`. |
| `Hash: TsgcAuthenticodeHashAlgorithm` | [TsgcAuthenticodeHashAlgorithm](../types/TsgcAuthenticodeHashAlgorithm.md) | `__property TsgcAuthenticodeHashAlgorithm Hash;` | Hash algorithm used for the script digest and the signed attributes. All four values are accepted. |
| `Level: TsgcAuthenticodeLevel` | [TsgcAuthenticodeLevel](../types/TsgcAuthenticodeLevel.md) | `__property TsgcAuthenticodeLevel Level;` | Signature conformance level (basic or timestamped). |
| `Description: string` | `string` | `__property UnicodeString Description;` | Free-text description stored in the `SpcSpOpusInfo` *programName* field, the same attribute a program file carries. |
| `URL: string` | `string` | `__property UnicodeString URL;` | Publisher URL stored in the `SpcSpOpusInfo` *moreInfo* field. |
| `AppendSignature: Boolean` | `Boolean` | `__property bool AppendSignature;` | Ignored for a script. A script carries one signature block and there is no nested form for one, so signing a file that already carries a block always replaces that block. See Re-signing replaces the block. |
| `IncludeSigningTime: Boolean` | `Boolean` | `__property bool IncludeSigningTime;` | Writes the PKCS#9 *signingTime* signed attribute, which records the clock of the signing machine, or **SigningTime** when that is set. Off by default, matching `signtool`. It is a claim and not a proof: only a real TSA token proves when the script was signed. |
| `PageHashes: Boolean` | `Boolean` | `__property bool PageHashes;` |  |
| `Version: string (read-only)` | `string` | `__property UnicodeString Version /* read-only */;` |  |

## Methods

Delphi

```pascal
function SignFile(const aInputPath, aOutputPath: string): Boolean;
function SignStream(aInput, aOutput: TStream): Boolean;
function SignStream(aInput, aOutput: TStream; aStyle: TsgcPowerShellBlockStyle): Boolean;
function SignBytes(const aData: TBytes): TBytes;
function SignBytes(const aData: TBytes; aStyle: TsgcPowerShellBlockStyle): TBytes;
function TimestampBytes(const aData: TBytes; aForce: Boolean; out aCount: Integer): TBytes;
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
```

C++Builder

```cpp
bool __fastcall SignFile(const UnicodeString aInputPath, const UnicodeString aOutputPath);
bool __fastcall SignStream(TStream * aInput, TStream * aOutput);
bool __fastcall SignStream(TStream * aInput, TStream * aOutput, TsgcPowerShellBlockStyle aStyle);
System::DynamicArray<System::Byte> __fastcall SignBytes(const System::DynamicArray<System::Byte> aData);
System::DynamicArray<System::Byte> __fastcall SignBytes(const System::DynamicArray<System::Byte> aData, TsgcPowerShellBlockStyle aStyle);
System::DynamicArray<System::Byte> __fastcall TimestampBytes(const System::DynamicArray<System::Byte> aData, bool aForce, int &aCount);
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
```

| Methods | Description |
| --- | --- |
| `SignFile` | Reads a script, computes its Authenticode digest, produces the PKCS#7 signature and writes the signed script to the output path. The block style comes from the extension of *aInputPath*, which is how Windows picks it too, and the output is written in the encoding the input was read in. Returns **True** on success. Raises `EsgcAuthenticodeError` with `File not found: <path>` when the input does not exist. |
| `SignStream` | Signs the script held in the input stream and writes the signed script to the output stream. A stream carries no name, so the block style is passed in and defaults to `pbsScript`. The input stream is read from the beginning and left at the position it had on entry. |
| `SignBytes` | Signs the script provided as a byte array and returns the signed script as a byte array. Raises `EsgcAuthenticodeError` with `Input data cannot be empty` for an empty array. |
| `TimestampBytes` | Override of **TsgcAuthenticodeSigner.TimestampBytes** for a script: the signature block is found in whichever style the script carries, every signature in it without a timestamp is stamped (all of them with **aForce**), and the block is written back in the same style and encoding. The content above the block is kept byte for byte. Delphi only; the .NET library refuses scripts. See Timestamp a signed script. |
| `AddCertificate` | Adds one extra certificate to embed in the PKCS#7 certificate set, alongside the signing certificate. The component-level equivalent of `signtool /ac`. See Embedding additional certificates. |
| `AddCertificateFromFile` | Loads a certificate from a PEM or DER file and adds it the same way as **AddCertificate**. |
| `ClearCertificates` | Removes every certificate added with **AddCertificate** or **AddCertificateFromFile**, returning the certificate set to just the signing certificate. |

## Method details

### SignFile

Reads a script, computes its Authenticode digest, produces the PKCS#7 signature and writes the signed script to the output path. The block style comes from the extension of *aInputPath*, which is how Windows picks it too, and the output is written in the encoding the input was read in. Returns **True** on success. Raises `EsgcAuthenticodeError` with `File not found: <path>` when the input does not exist.

```pascal
function SignFile(const aInputPath, aOutputPath: string): Boolean;
```

```cpp
bool __fastcall SignFile(const UnicodeString aInputPath, const UnicodeString aOutputPath);
```

**Returns:** Boolean

### SignStream

Signs the script held in the input stream and writes the signed script to the output stream. A stream carries no name, so the block style is passed in and defaults to `pbsScript`. The input stream is read from the beginning and left at the position it had on entry.

```pascal
function SignStream(aInput, aOutput: TStream): Boolean;
function SignStream(aInput, aOutput: TStream; aStyle: TsgcPowerShellBlockStyle): Boolean;
```

```cpp
bool __fastcall SignStream(TStream * aInput, TStream * aOutput);
bool __fastcall SignStream(TStream * aInput, TStream * aOutput, TsgcPowerShellBlockStyle aStyle);
```

**Returns:** Boolean

### SignBytes

Signs the script provided as a byte array and returns the signed script as a byte array. Raises `EsgcAuthenticodeError` with `Input data cannot be empty` for an empty array.

```pascal
function SignBytes(const aData: TBytes): TBytes;
function SignBytes(const aData: TBytes; aStyle: TsgcPowerShellBlockStyle): TBytes;
```

```cpp
System::DynamicArray<System::Byte> __fastcall SignBytes(const System::DynamicArray<System::Byte> aData);
System::DynamicArray<System::Byte> __fastcall SignBytes(const System::DynamicArray<System::Byte> aData, TsgcPowerShellBlockStyle aStyle);
```

**Returns:** TBytes

### TimestampBytes

Override of **TsgcAuthenticodeSigner.TimestampBytes** for a script: the signature block is found in whichever style the script carries, every signature in it without a timestamp is stamped (all of them with **aForce**), and the block is written back in the same style and encoding. The content above the block is kept byte for byte. Delphi only; the .NET library refuses scripts. See Timestamp a signed script.

```pascal
function TimestampBytes(const aData: TBytes; aForce: Boolean; out aCount: Integer): TBytes;
```

```cpp
System::DynamicArray<System::Byte> __fastcall TimestampBytes(const System::DynamicArray<System::Byte> aData, bool aForce, int &aCount);
```

**Returns:** aData: TBytes; aForce: Boolean; out aCount: Integer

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

