# TsgcPFXKeyProvider

unit: sgcSign_KeyProvider_PFX

Add `sgcSign_KeyProvider_PFX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

Unit: **sgcSign_KeyProvider_PFX**

Loads certificates and private keys from PKCS#12 (.pfx, .p12) files. RSA keys and EC keys on the P-256, P-384 and P-521 curves can sign. The component implements the **IsgcKeyProvider** interface and can be assigned to any signer component.

### Key Algorithms

RSA keys and EC keys on the P-256, P-384 and P-521 curves can sign. The key algorithm is read from the private key itself, and the public key of the certificate is used only when the key cannot tell. The algorithm the certificate authority signed the certificate with plays no part, so a certificate holding an EC key issued by an RSA authority signs as ECDSA. `GetSignatureAlgorithm` reports that family paired with `HashAlgorithm`, so an EC key reports `smECDSA_SHA1`, `smECDSA_SHA256`, `smECDSA_SHA384` or `smECDSA_SHA512`, and an RSA key the matching `smRSA_*` value.

**Upgrade note.** Earlier versions treated every key as RSA, so a PFX holding an EC key was reported as RSA and could not sign.

### Certificate Filters

`EnumerateCertificateList` takes a set of filters to narrow the result, the same `TsgcCertificateFilter` type used by TsgcWindowsCertStoreProvider and TsgcPKCS11Provider, declared in **sgcSign_Types**.

| TsgcCertificateFilter value | Effect |
| --- | --- |
| cfNotExpired | Excludes certificates that are expired or not yet valid. |
| cfPrivateKey | Excludes certificates with no associated private key, i.e. certificates you cannot sign with. |

In .NET this set is a `[Flags]` enum, `TsgcCertificateFilters`, combined with `|` instead of `[ ]`.

### TsgcX509Certificate Fields (PFX enumeration)

Each item is a full TsgcX509Certificate, declared in **sgcSign_X509**, so that unit belongs in your uses clause. The certificate is parsed once during enumeration and nothing is copied out of it, so every property of the parser is available on the item, not only the ones listed here.

| Property | Type | Description |
| --- | --- | --- |
| Subject | string | Simple display name. |
| Issuer | string | Issuer display name. |
| SerialNumber | string | Certificate serial number, hex. |
| Thumbprint | string | SHA-1 thumbprint, uppercase hex, no separators. |
| NIF | string | Subject serialNumber attribute (OID 2.5.4.5), falling back to organizationIdentifier (OID 2.5.4.97) when the certificate carries no serialNumber, which is what a qualified company seal does. Empty when it carries neither. |
| NotBefore / NotAfter | TDateTime | Validity period, in UTC. Use `NotBeforeLocal` / `NotAfterLocal` to show it in local time. |
| HasPrivateKey | Boolean | True when this certificate in the PFX has an associated private key. |
| RawData | TBytes | DER-encoded certificate. |
| SlotIndex | Integer | Token slot the certificate was read from. Only meaningful for certificates enumerated from a PKCS#11 token, so it is always `-1` here. See TsgcPKCS11Provider. |
| TokenLabel | string | Token label as reported by the driver. Only meaningful for PKCS#11 tokens, so it is always empty here. |

### Example

```pascal
var
  vPFX: TsgcPFXKeyProvider;
begin
  vPFX := TsgcPFXKeyProvider.Create(nil);
  try
    vPFX.FileName := 'certificate.pfx';
    vPFX.Password := 'mypassword';
    vPFX.LoadFromFile;
    // vPFX now implements IsgcKeyProvider
    // Assign to any signer: vSigner.KeyProvider := vPFX;
  finally
    vPFX.Free;
  end;
end;
```

```cpp
TsgcPFXKeyProvider *vPFX = new TsgcPFXKeyProvider(NULL);
try {
    vPFX->FileName = "certificate.pfx";
    vPFX->Password = "mypassword";
    vPFX->LoadFromFile();
    // vPFX now implements IsgcKeyProvider
    // Assign to any signer: vSigner->KeyProvider = vPFX;
}
__finally {
    delete vPFX;
}
```

### CNG Support

On Windows, PKCS#12 (.pfx / .p12) files are imported via `PFXImportCertStore`, first with `PKCS12_NO_PERSIST_KEY` and `PKCS12_ALWAYS_CNG_KSP`, which keeps the key in memory for the lifetime of the provider and writes nothing to the user's key store. Where that import is refused, on Windows 7 and on a .p12 whose key only has a legacy keyspec, the provider falls back to `CRYPT_USER_KEYSET` with `PKCS12_PREFER_CNG_KSP` and deletes the container it created when the provider is released, including when signing raised. Either way the key is handled as CNG material where the platform allows it. As a consequence:

- SHA-256 / SHA-384 / SHA-512 signing works regardless of the algorithm capabilities of the legacy CSP that the .pfx was originally exported from. Many older .pfx files declare a CSP that can only sign SHA-1, which is rejected by modern XAdES / PAdES verifiers.
- Multi-cert .pfx files (end-entity certificate plus intermediate CA chain) are iterated automatically until the certificate that owns the private key is found. Earlier versions stopped at the first certificate, which sometimes was an intermediate CA without a key.
- At signing time, the provider decides automatically between **NCryptSignHash** (CNG) and the legacy **CryptSignHash** (CryptoAPI) based on the imported keyspec, so old .pfx files that genuinely only have a legacy keyspec still work.
- Exporting the loaded material back out as a PKCS#12 file works off an in-memory store too, so it leaves no exportable copy of the private key behind.

**On Linux, macOS, iOS and Android** there is no certificate store to import into, so the file is parsed in pure Pascal by `sgcSign_PKCS12` and the private key is held as material inside the cryptography seam. The properties, the selected certificate and the signatures are the same, SHA-256 / SHA-384 / SHA-512 and both RSA and EC keys included, and a PKCS#12 export is written by that same native code. Nothing in this section about key containers and keyspecs applies there, because no key is ever written outside the process.

**Upgrade note.** On Windows 8 and later the private key now lives only in memory, so an external tool that read it out of the user's key store after signing will no longer find it there. Anything relying on that has to take the key from the .pfx file itself. Earlier versions persisted a key on every load and deleted none of them, so an installation upgraded from one of those still carries whatever those loads left under `%APPDATA%\Microsoft\Crypto\`, including the exportable copies a PKCS#12 export left behind. Nothing in the product removes them; clearing them out is a housekeeping task for the machine owner.

### Example: Certificates in a Multi-Certificate PFX

A .pfx/.p12 file can bundle more than one certificate with its own private key, for example when it was exported with an old and a renewed signing certificate side by side. `LoadFromFile` auto-selects the first one found; use `EnumerateCertificateList` to see them all and `SelectCertificateByThumbprint` to override the selection.

```pascal
var
  vPFX: TsgcPFXKeyProvider;
  vList: TsgcX509CertificateList;
  I: Integer;
begin
  vPFX := TsgcPFXKeyProvider.Create(nil);
  try
    vPFX.FileName := 'certificate.pfx';
    vPFX.Password := 'mypassword';
    vPFX.LoadFromFile;

    // List every certificate in the file, skipping expired certificates and
    // certificates without a private key
    vList := vPFX.EnumerateCertificateList([cfNotExpired, cfPrivateKey]);
    try
      for I := 0 to vList.Count - 1 do
        memoLog.Lines.Add(vList[I].Subject + ' ' + vList[I].Thumbprint);
    finally
      vList.Free;
    end;

    // Override the auto-selected certificate with a specific one
    vPFX.SelectCertificateByThumbprint('A1B2C3D4E5F6...');
    // Now assign to signer: vSigner.KeyProvider := vPFX;
  finally
    vPFX.Free;
  end;
end;
```

```cpp
TsgcPFXKeyProvider *vPFX = new TsgcPFXKeyProvider(NULL);
try {
    vPFX->FileName = "certificate.pfx";
    vPFX->Password = "mypassword";
    vPFX->LoadFromFile();

    // List every certificate in the file, skipping expired certificates and
    // certificates without a private key
    Set<TsgcCertificateFilter, cfNotExpired, cfPrivateKey> vFilters;
    vFilters << cfNotExpired << cfPrivateKey;

    TsgcX509CertificateList *vList = vPFX->EnumerateCertificateList(vFilters);
    try {
        for (int i = 0; i < vList->Count; i++)
            memoLog->Lines->Add(vList->Items[i]->Subject + " " + vList->Items[i]->Thumbprint);
    }
    __finally {
        delete vList;
    }

    // Override the auto-selected certificate with a specific one
    vPFX->SelectCertificateByThumbprint("A1B2C3D4E5F6...");
    // Now assign to signer: vSigner->KeyProvider = vPFX;
}
__finally {
    delete vPFX;
}
```

### Finding the Issuer Certificate

Every key provider inherits two `GetIssuerCertificate` overloads from the common key-provider base class. They resolve the CA certificate that issued a leaf certificate and return it DER-encoded, which is what TsgcPAdESSigner puts in its `IssuerCertificate` property and what an OCSP request has to be built against.

| Method | Description |
| --- | --- |
| GetIssuerCertificate: TBytes | Issuer of the certificate this provider currently has selected. |
| GetIssuerCertificate(const aCertDER: TBytes): TBytes | Issuer of any certificate supplied as DER bytes, wherever it came from. |

This provider searches the certificates bundled inside the loaded PFX/P12 file itself, which is the common case: a file built with `openssl pkcs12 -export -certfile ca-bundle.pem` already carries its issuing chain next to the signing certificate. `LoadFromFile` / `LoadFromBytes` must have been called first.

Both overloads return an empty `TBytes` when no issuer can be resolved, for example when the file holds the signing certificate alone. A self-signed certificate also returns empty: it has no separate issuer, and is deliberately never returned as its own issuer.

Matching is cryptographic, not name-only. The candidate's signature over the target certificate is verified by default, which correctly distinguishes a CA that has rolled its signing key from an older certificate carrying the same subject name.

```pascal
var
  vPFX: TsgcPFXKeyProvider;
  vIssuer: TBytes;
begin
  vPFX := TsgcPFXKeyProvider.Create(nil);
  try
    vPFX.FileName := 'certificate.pfx';
    vPFX.Password := 'mypassword';
    vPFX.LoadFromFile;

    // Issuer of the certificate this provider has selected, taken from the
    // chain bundled in the same .pfx file
    vIssuer := vPFX.GetIssuerCertificate;
    if Length(vIssuer) = 0 then
      memoLog.Lines.Add('The .pfx does not bundle the issuing CA');

    // Nothing else to configure: leaving TsgcPAdESSigner.IssuerCertificate
    // empty makes the signer resolve exactly this on its own
    vSigner.KeyProvider := vPFX;
  finally
    vPFX.Free;
  end;
end;
```

```cpp
TsgcPFXKeyProvider *vPFX = new TsgcPFXKeyProvider(NULL);
try {
    vPFX->FileName = "certificate.pfx";
    vPFX->Password = "mypassword";
    vPFX->LoadFromFile();

    // Issuer of the certificate this provider has selected, taken from the
    // chain bundled in the same .pfx file
    TBytes vIssuer = vPFX->GetIssuerCertificate();
    if (vIssuer.Length == 0)
        memoLog->Lines->Add("The .pfx does not bundle the issuing CA");

    // Nothing else to configure: leaving TsgcPAdESSigner->IssuerCertificate
    // empty makes the signer resolve exactly this on its own
    vSigner->KeyProvider = vPFX;
}
__finally {
    delete vPFX;
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Certificate: TsgcX509Certificate (read-only)` | [TsgcX509Certificate](../types/TsgcX509Certificate.md) | `__property TsgcX509Certificate * Certificate /* read-only */;` | Read-only. The loaded certificate after a successful call to LoadFromFile or LoadFromBytes. |
| `FileName: string` | `string` | `__property UnicodeString FileName;` | Path to the .pfx or .p12 file. |
| `Password: string` | `string` | `__property UnicodeString Password;` | Password used to decrypt the file. |
| `HashAlgorithm: TsgcHashAlgorithm` | [TsgcHashAlgorithm](../types/TsgcHashAlgorithm.md) | `__property TsgcHashAlgorithm HashAlgorithm;` | Hash algorithm used when signing, with an RSA or an EC key, and the digest half of the algorithm `GetSignatureAlgorithm` reports. The signers set it themselves so that it matches the digest they declare: the XAdES signer takes it from the active profile (e.g. SHA-1 for FacturaeB2B), and the CAdES, PAdES and Authenticode signers from their own hash setting. Those three put the previous value back once they have signed, so a provider shared between several signers is left as they found it; the XAdES signer leaves its value in place. Most callers do not need to set this manually, only override it when calling `SignData` directly without going through a signer. |
| `IsLoaded: Boolean (read-only)` | `Boolean` | `__property bool IsLoaded /* read-only */;` |  |
| `HasSignHashAlgorithm: Boolean (read-only)` | `Boolean` | `__property bool HasSignHashAlgorithm /* read-only */;` |  |
| `SignHashAlgorithm: TsgcHashAlgorithm` | [TsgcHashAlgorithm](../types/TsgcHashAlgorithm.md) | `__property TsgcHashAlgorithm SignHashAlgorithm;` |  |
| `ProviderType: TsgcKeyProviderType (read-only)` | [TsgcKeyProviderType](../types/TsgcKeyProviderType.md) | `__property TsgcKeyProviderType ProviderType /* read-only */;` |  |
| `IssuerLookup: TsgcIssuerLookupSet` | `TsgcIssuerLookupSet` | `__property TsgcIssuerLookupSet IssuerLookup;` |  |
| `IssuerFiles: TStrings` | `TStrings` | `__property TStrings * IssuerFiles;` |  |
| `HTTPOptions: TsgcSignHTTPOptions` | [TsgcSignHTTPOptions](../types/TsgcSignHTTPOptions.md) | `__property TsgcSignHTTPOptions * HTTPOptions;` |  |
| `Version: string (read-only)` | `string` | `__property UnicodeString Version /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnHTTPRequest: TsgcSignHTTPRequestEvent` | [TsgcSignHTTPRequestEvent](../types/TsgcSignHTTPRequestEvent.md) | `__property TsgcSignHTTPRequestEvent OnHTTPRequest;` |

## Methods

Delphi

```pascal
function SupportsSignDigest: Boolean;
procedure LoadFromFile;
procedure LoadFromFile(const aFileName: string; const aPassword: string);
procedure LoadFromBytes(const aPFXData: TBytes; const aPassword: string);
procedure SaveToP12(const aFileName: string; const aPassword: string);
function SaveToP12Bytes(const aPassword: string): TBytes;
function EnumerateCertificateList (aFilters: sgcSign_Types.TsgcCertificateFilters = []): TsgcX509CertificateList;
procedure SelectCertificateByThumbprint(const aThumbprint: string);
function GetIssuerCertificate: TBytes;
function GetIssuerCertificate(const aCertDER: TBytes): TBytes;
function GetCertificateChain: TsgcCertificateChain;
function GetCertificateChain(const aCertDER: TBytes): TsgcCertificateChain;
function SignDigest(const aDigest: TBytes; aHashAlg: TsgcHashAlgorithm): TBytes;
function SignDataWithHash(const aData: TBytes; aHashAlg: TsgcHashAlgorithm): TBytes;
```

C++Builder

```cpp
bool __fastcall SupportsSignDigest();
void __fastcall LoadFromFile();
void __fastcall LoadFromFile(const UnicodeString aFileName, const UnicodeString aPassword);
void __fastcall LoadFromBytes(const System::DynamicArray<System::Byte> aPFXData, const UnicodeString aPassword);
void __fastcall SaveToP12(const UnicodeString aFileName, const UnicodeString aPassword);
System::DynamicArray<System::Byte> __fastcall SaveToP12Bytes(const UnicodeString aPassword);
TsgcX509CertificateList * __fastcall EnumerateCertificateList(sgcSign_Types.TsgcCertificateFilters aFilters = []);
void __fastcall SelectCertificateByThumbprint(const UnicodeString aThumbprint);
System::DynamicArray<System::Byte> __fastcall GetIssuerCertificate();
System::DynamicArray<System::Byte> __fastcall GetIssuerCertificate(const System::DynamicArray<System::Byte> aCertDER);
TsgcCertificateChain __fastcall GetCertificateChain();
TsgcCertificateChain __fastcall GetCertificateChain(const System::DynamicArray<System::Byte> aCertDER);
System::DynamicArray<System::Byte> __fastcall SignDigest(const System::DynamicArray<System::Byte> aDigest, TsgcHashAlgorithm aHashAlg);
System::DynamicArray<System::Byte> __fastcall SignDataWithHash(const System::DynamicArray<System::Byte> aData, TsgcHashAlgorithm aHashAlg);
```

| Methods | Description |
| --- | --- |
| `LoadFromFile` | Loads the certificate and private key using the current FileName and Password properties. |
| `LoadFromBytes` | Loads from an in-memory byte array. |
| `EnumerateCertificateList` | Lists every certificate contained in the loaded PFX/P12 file, not just the one auto-selected for signing, for example a PFX built with `openssl pkcs12 -export -certfile ca-bundle.pem` bundling a root and intermediate certificate alongside the signing certificate. Each entry is flagged with `HasPrivateKey`. Requires `LoadFromFile` / `LoadFromBytes` to have been called first. The caller is responsible for freeing the returned list, which owns and frees its items. |
| `SelectCertificateByThumbprint` | Overrides the auto-selected signing certificate with the certificate matching the given SHA-1 thumbprint, for the rare case where a PFX contains more than one certificate with its own private key. Call this after `LoadFromFile` / `LoadFromBytes`: it re-scans the already-loaded PFX rather than reopening the file, takes effect immediately, and raises an exception if no certificate with a private key matches the thumbprint. |
| `GetIssuerCertificate` | Returns the DER bytes of the CA certificate that issued the certificate this provider currently has selected, searching the certificates bundled inside the loaded PFX/P12 file. See Finding the Issuer Certificate. |

## Method details

### LoadFromFile

Loads the certificate and private key using the current FileName and Password properties.

```pascal
procedure LoadFromFile;
procedure LoadFromFile(const aFileName: string; const aPassword: string);
```

```cpp
void __fastcall LoadFromFile();
void __fastcall LoadFromFile(const UnicodeString aFileName, const UnicodeString aPassword);
```

### LoadFromBytes

Loads from an in-memory byte array.

```pascal
procedure LoadFromBytes(const aPFXData: TBytes; const aPassword: string);
```

```cpp
void __fastcall LoadFromBytes(const System::DynamicArray<System::Byte> aPFXData, const UnicodeString aPassword);
```

### EnumerateCertificateList

Lists every certificate contained in the loaded PFX/P12 file, not just the one auto-selected for signing, for example a PFX built with `openssl pkcs12 -export -certfile ca-bundle.pem` bundling a root and intermediate certificate alongside the signing certificate. Each entry is flagged with `HasPrivateKey`. Requires `LoadFromFile` / `LoadFromBytes` to have been called first. The caller is responsible for freeing the returned list, which owns and frees its items.

```pascal
function EnumerateCertificateList (aFilters: sgcSign_Types.TsgcCertificateFilters = []): TsgcX509CertificateList;
```

```cpp
TsgcX509CertificateList * __fastcall EnumerateCertificateList(sgcSign_Types.TsgcCertificateFilters aFilters = []);
```

### SelectCertificateByThumbprint

Overrides the auto-selected signing certificate with the certificate matching the given SHA-1 thumbprint, for the rare case where a PFX contains more than one certificate with its own private key. Call this after `LoadFromFile` / `LoadFromBytes`: it re-scans the already-loaded PFX rather than reopening the file, takes effect immediately, and raises an exception if no certificate with a private key matches the thumbprint.

```pascal
procedure SelectCertificateByThumbprint(const aThumbprint: string);
```

```cpp
void __fastcall SelectCertificateByThumbprint(const UnicodeString aThumbprint);
```

### GetIssuerCertificate

Returns the DER bytes of the CA certificate that issued the certificate this provider currently has selected, searching the certificates bundled inside the loaded PFX/P12 file. See Finding the Issuer Certificate.

```pascal
function GetIssuerCertificate: TBytes;
function GetIssuerCertificate(const aCertDER: TBytes): TBytes;
```

```cpp
System::DynamicArray<System::Byte> __fastcall GetIssuerCertificate();
System::DynamicArray<System::Byte> __fastcall GetIssuerCertificate(const System::DynamicArray<System::Byte> aCertDER);
```

