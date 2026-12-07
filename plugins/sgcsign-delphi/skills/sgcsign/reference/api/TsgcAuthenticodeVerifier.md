# TsgcAuthenticodeVerifier

unit: sgcSign_Authenticode

Add `sgcSign_Authenticode` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcSign_Authenticode

Verifies Microsoft Authenticode signatures. Three container kinds are recognised, and which one a file is gets worked out from the file itself, with nothing to set: a Windows Portable Executable (PE) file, a Windows Installer package (`.msi` or `.msp`), and an MSIX or APPX package. A PowerShell script is a fourth subject, recognised differently, by its extension, see PowerShell scripts. In each case the verifier extracts the PKCS#7 SignedData from wherever that container keeps it, recomputes the value the signature covers and compares it with the signed digest, and verifies the signature itself under the signing certificate. It reports the signer identity, the hash algorithm and, when one is present, the RFC 3161 timestamp.

**Verify** takes the same single argument for all of them and returns the same TsgcAuthenticodeVerifyResult record, with no new field. See Container kinds for the two places where a package reads differently from a program file.

### What Verify checks

Three checks run on every call, and the result record reports them apart so that a patched payload can be told from a broken signature.

- The Authenticode hash recomputed over the stripped PE image must equal the digest inside `SpcIndirectDataContent`. This is **HashValid**.
- The `messageDigest` signed attribute must cover the content octets of that `SpcIndirectDataContent`, and the RSA or ECDSA SignerInfo signature must verify over the DER SET form of the signed attributes. This is **SignatureValid**.
- The signing certificate is located by matching the SignerInfo issuer and serial number against the certificate set, not by taking the first certificate present, so **SubjectName** and **IssuerName** name the certificate that actually signed. The certificate that signed a timestamp token is named the same way, from the token's own SignerInfo.

A signature can also name a digest algorithm this verifier does not implement, MD5 being the case seen in the wild. The image hash is then not computed at all, and the outcome is reported as a check that could not be made rather than as one that failed: **HashAlgorithmSupported** is False, **SignedHashAlgorithmOID** carries the OID exactly as it was read out of `SpcIndirectDataContent`, **ComputedHash** is left empty, and **ErrorMessage** names the algorithm, for example `Unsupported file digest algorithm 1.2.840.113549.2.5 (MD5), the image hash cannot be checked`. Such a file is neither proven intact nor proven modified. MD5 is not implemented and will not be; Windows rejects MD5 Authenticode as well, so no correctly configured system trusts those files either.

**Upgrade note.** Earlier versions treated any digest OID they did not recognise as SHA-256, so an MD5 signed image was hashed with the wrong algorithm and the resulting mismatch was reported as **HashValid** False with `Computed hash does not match embedded hash`, which reads as a file that has been tampered with. Those files are now named as unsupported instead. **HashValid** keeps exactly the meaning it had and still reports False for them, so a caller that reads only **Valid** or **HashValid** needs no change and can never read an uncheckable file as intact. Read **HashAlgorithmSupported** to tell the two apart.

**Upgrade note.** Earlier versions compared the file hash and nothing else, and reported **Valid** True on that comparison alone. **Valid** is now `HashValid and SignatureValid`, so a file whose payload was patched and whose embedded digest was rewritten to match, which passed before, is now reported as invalid with the reason in **ErrorMessage**.

**Upgrade note.** The Authenticode hash is now computed with a file cursor that only moves forward, so an image whose sections leave a gap between them, which GNU `ld` produces, or one whose sections start below `SizeOfHeaders` and overlap, which UPX produces, is covered exactly once. Earlier versions derived the trailing region from the sum of the section sizes and hashed part of those images twice, reporting **HashValid** False for a file that was correctly signed. Roughly 5% of real signed binaries have one of the two layouts, measured as 552 of 10,458 on one machine, and those files now verify. The other half of this is on the signing side: a PE with either layout signed by an earlier version of TsgcAuthenticodeSigner carries a digest Windows rejects and has to be signed again.

**Tamper checks on the signature container.** Besides the three checks above, **Verify** rejects a signature whose container holds data that neither the file digest nor the signer's signature covers, because such data could hide content inside a signed file. This applies to every format the verifier checks: PE, MSI, MSIX or APPX, catalog and PowerShell. The certificate table checks reject data after the table, non-zero padding, data after the PKCS#7 inside the `WIN_CERTIFICATE`, and a table that holds more than one `WIN_CERTIFICATE` entry. In the last case the error is `Certificate table holds more than one WIN_CERTIFICATE`, surfaced as `Certificate table tampered: ...`. Signtool and sgcSign write exactly one entry, and a second signature belongs in the nested-signature attribute. The primary signer may also carry unauthenticated attributes, but only from this allow list: `1.2.840.113549.1.9.6` (countersignature timestamp), `1.3.6.1.4.1.311.3.3.1` (Microsoft RFC 3161 timestamp), `1.2.840.113549.1.9.16.2.14` (timestamp token), `1.3.6.1.4.1.311.3.3.2` and `1.3.6.1.4.1.311.3.3.3` (Microsoft timestamp attributes found on WHCP-signed driver files), `1.3.6.1.4.1.311.2.4.1` (nested signature). Any other attribute is rejected with `Signature carries an unauthenticated attribute that is not allowed: <OID>`.

**Chain validation is not implemented.** **ChainValidated** is always False, because building a path from the signing certificate to a trust anchor, and checking `id-kp-codeSigning`, is not done for Authenticode. The field exists so that a hash-only or chainless outcome can never be folded into **Valid** and reported as a trusted file. A caller that needs a trust decision, rather than proof that the file has not been altered since it was signed, has to make it separately.

### Container kinds

The container is recognised from the first bytes of the file, so one call covers all three and there is nothing to configure. A PowerShell script is not one of these, since it carries no header to recognise, and is dealt with under PowerShell scripts below.

| Container | Where the signature is | What is recomputed |
| --- | --- | --- |
| Portable Executable | The `IMAGE_DIRECTORY_ENTRY_SECURITY` data directory. | The Authenticode hash of the PE image, see PE Image Hash. |
| Windows Installer package | The root stream of the compound file whose name is the single character U+0005 followed by `DigitalSignature`, which holds the raw PKCS#7 with no prefix. | The Authenticode hash of the compound file tree, taken over stream contents and storage class identifiers with the signature streams excluded. |
| MSIX or APPX package | The `AppxSignature.p7x` entry of the ZIP container, whose four byte `PKCX` prefix is stripped first. | The APPX digest blob, a run of tagged SHA-256 digests that begins with the four bytes `APPX`. |

Two things read differently for an MSIX or APPX package. **ComputedHash** and **EmbeddedHash** carry the digest blob rather than a single hash, because the `OCTET STRING` inside `SpcIndirectDataContent` carries that blob whole instead of a hash of it, so both fields are longer than any digest. Comparing them is still exactly the same test. And a package whose signature declares any digest other than SHA-256 is reported the way an unimplemented algorithm is, with **HashAlgorithmSupported** False, since SHA-256 is the only digest Windows accepts for a package and building the blob with another would produce something no signature could carry.

Everything else is common to the three. **Valid** is `HashValid and SignatureValid` whatever the container, and **ChainValidated** is always False, so verifying a package proves that it has not been altered since it was signed and that the signature belongs to the certificate it names, and nothing more than that.

### PowerShell scripts

A script is the one subject whose kind cannot be read out of its bytes. It is text, it carries no header to recognise, and the comment style of its signature block follows its extension, so it is recognised **by name**, which is what Windows does as well: the PowerShell SIP is registered per extension. The seven names are `.ps1`, `.psm1`, `.psd1`, `.ps1xml`, `.psc1`, `.cdxml` and `.mof`. A file whose extension is none of them is read as one of the containers above instead.

The signature is the base64 comment block at the end of the file. What is recomputed is the digest of the text above that block, decoded per **CodePage** and hashed as UTF-16LE, and it is compared with the digest the block declares exactly as for any other subject. A file that carries no well formed block comes back with **Valid** False and `File is not signed`. See TsgcPowerShellSigner for the signing side.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| CodePage | Integer | system ANSI code page on Windows, 1252 elsewhere | The code page a script that carries no byte order mark is read in, with the same meaning, the same default and the same `1200` declaration as TsgcPowerShellSigner.CodePage. It has to be the value the script was signed under, or a sound signature is reported as broken. It is consulted for a script and for nothing else: a PE image, a package and a catalog are digested over bytes and no text encoding takes part in it. |

### TsgcAuthenticodeVerifyResult

Record returned by **Verify**.

| Field | Type | Description |
| --- | --- | --- |
| Valid | Boolean | The whole verdict, and nothing but: `HashValid and SignatureValid`. Never one of the two on its own, and **ChainValidated** takes no part in it. |
| HashValid | Boolean | True when the Authenticode hash recomputed over the PE image equals the digest carried inside `SpcIndirectDataContent`. It says the file has not been altered since the digest was written, and on its own says nothing about who wrote it. It is also False when the hash could not be computed at all, so read **HashAlgorithmSupported** before taking a False here as a modified file. |
| SignatureValid | Boolean | True when the `messageDigest` signed attribute covers the signed content and the SignerInfo signature verifies under the signing certificate's public key. This is the check that ties the file to the holder of the private key. |
| CertificateExpired | Boolean | True when the signing certificate is outside its validity period now. It does not invalidate the signature and takes no part in **Valid**: a signature made while the certificate was current stays a valid signature after the certificate expires. |
| ChainValidated | Boolean | Always False. Path building to a trust anchor is not implemented for Authenticode. The field is present so that a chainless outcome can never be reported as a trusted one, see What Verify checks. |
| SubjectName | string | Subject distinguished name of the signing certificate. |
| IssuerName | string | Issuer distinguished name of the signing certificate. |
| SignedHashAlgorithm | TsgcAuthenticodeHashAlgorithm | Hash algorithm reported by the signature's `SpcIndirectDataContent` structure. It carries no meaning while **HashAlgorithmSupported** is False, where it holds its `ahSHA256` default only because the field has to hold something; read **SignedHashAlgorithmOID** in that case. |
| HashAlgorithmSupported | Boolean | True unless the signature declares a digest algorithm this verifier cannot compute. When it is False no image hash was computed, so **ComputedHash** is empty and **HashValid** is False because the comparison could not be made, not because it failed. The field is additive and **HashValid** was deliberately left alone, so that a caller written against an earlier version cannot start reading an unverifiable file as an intact one. |
| SignedHashAlgorithmOID | string | The digest algorithm OID exactly as it was read out of `SpcIndirectDataContent`, for example `1.2.840.113549.2.5` for MD5. Empty when the signature could not be read far enough to reach it. |
| ComputedHash | TBytes | Authenticode hash recomputed over the file by the verifier. Empty when **HashAlgorithmSupported** is False, since hashing with a substitute algorithm would produce a digest that could not be compared with the embedded one. For an MSIX or APPX package it holds the digest blob rather than a hash, see Container kinds. |
| EmbeddedHash | TBytes | Authenticode hash extracted from the signature's `SpcIndirectDataContent` structure. For an MSIX or APPX package it holds the digest blob the signature carries whole, see Container kinds. |
| HasTimestamp | Boolean | True when the primary SignerInfo carries a timestamp as an unauthenticated attribute, either an RFC 3161 token (`SPC_RFC3161`) or the older PKCS#9 countersignature. A *signingTime* signed attribute is not a timestamp and does not set this flag, and neither does a token that only a nested signature carries. |
| TimestampTime | TDateTime | UTC time asserted by the timestamp token, read from the RFC 3161 *genTime* or from the countersignature's signing time. Zero when **HasTimestamp** is False. |
| TimestampSubject | string | Subject of the certificate that signed the timestamp token, so a real timestamp can be told apart from a claimed signing time. Empty when the file carries no timestamp, and for the older PKCS#9 countersignature form. |
| ErrorMessage | string | Human-readable description of the failure when **Valid** is False. Empty on success. For a digest algorithm that is not implemented it names the algorithm, as in `Unsupported file digest algorithm 1.2.840.113549.2.5 (MD5), the image hash cannot be checked`. |

### Example: Verify a Signed Executable

```pascal
var
  vVerifier: TsgcAuthenticodeVerifier;
  vResult: TsgcAuthenticodeVerifyResult;
begin
  vVerifier := TsgcAuthenticodeVerifier.Create(nil);
  try
    vResult := vVerifier.Verify('app.exe');
    if vResult.Valid then
    begin
      ShowMessage('Signed by: ' + vResult.SubjectName);
      if vResult.HasTimestamp then
        ShowMessage('Timestamp: ' + DateTimeToStr(vResult.TimestampTime));
      if vResult.CertificateExpired then
        ShowMessage('Signer certificate has expired, the signature still verifies');
    end
    else
      ShowMessage('Invalid: ' + vResult.ErrorMessage);
  finally
    vVerifier.Free;
  end;
end;
```

```cpp
TsgcAuthenticodeVerifier *vVerifier = new TsgcAuthenticodeVerifier(NULL);
try {
    TsgcAuthenticodeVerifyResult vResult = vVerifier->Verify("app.exe");
    if (vResult.Valid) {
        ShowMessage("Signed by: " + vResult.SubjectName);
        if (vResult.HasTimestamp)
            ShowMessage("Timestamp: " + DateTimeToStr(vResult.TimestampTime));
        if (vResult.CertificateExpired)
            ShowMessage("Signer certificate has expired, the signature still verifies");
    }
    else {
        ShowMessage("Invalid: " + vResult.ErrorMessage);
    }
}
__finally {
    delete vVerifier;
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `CodePage: Integer` | `Integer` | `__property int CodePage;` | The code page a script that carries no byte order mark is read in, with the same meaning, the same default and the same `1200` declaration as TsgcPowerShellSigner.CodePage. It has to be the value the script was signed under, or a sound signature is reported as broken. It is consulted for a script and for nothing else: a PE image, a package and a catalog are digested over bytes and no text encoding takes part in it. |
| `Version: string (read-only)` | `string` | `__property UnicodeString Version /* read-only */;` |  |

## Methods

Delphi

```pascal
function Verify(const aFilePath: string): TsgcAuthenticodeVerifyResult;
```

C++Builder

```cpp
TsgcAuthenticodeVerifyResult __fastcall Verify(const UnicodeString aFilePath);
```

| Methods | Description |
| --- | --- |
| `Verify` | Verifies the Authenticode signature of a PE file, of a Windows Installer package, of an MSIX or APPX package or of a PowerShell script, and returns a record with the result and metadata. The container is detected from the file, see Container kinds, and a script from its extension, see PowerShell scripts. |

## Method details

### Verify

Verifies the Authenticode signature of a PE file, of a Windows Installer package, of an MSIX or APPX package or of a PowerShell script, and returns a record with the result and metadata. The container is detected from the file, see Container kinds, and a script from its extension, see PowerShell scripts.

```pascal
function Verify(const aFilePath: string): TsgcAuthenticodeVerifyResult;
```

```cpp
TsgcAuthenticodeVerifyResult __fastcall Verify(const UnicodeString aFilePath);
```

**Returns:** TsgcAuthenticodeVerifyResult

