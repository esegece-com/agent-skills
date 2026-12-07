# TsgcPEMKeyProvider

unit: sgcSign_KeyProvider_PEM

Add `sgcSign_KeyProvider_PEM` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

Unit: **sgcSign_KeyProvider_PEM**

Loads a certificate and private key from PEM-encoded files, either two separate files or one combined file that holds both. Supports standard PEM formats including X.509 certificates and both encrypted and unencrypted private keys. RSA keys and EC keys on the P-256, P-384 and P-521 curves can sign.

### Private Key Storage

The private key is imported into an ephemeral cryptographic context and never written into a named Windows key container, so a normal load leaves nothing behind in the user profile. Where a platform refuses the ephemeral import, the provider falls back to a named container and deletes it when the provider is released, including when signing raised.

**Upgrade note.** Earlier versions created one persisted container per load and released only the handle, so every load left a private key in the user's crypto profile directory. Those containers are still there after upgrading, and nothing in the product removes them. They are named `sgcSign_PEM_<tick>_<guid>` and live under `%APPDATA%\Microsoft\Crypto\`, so a long-running deployment can hold a great many of them. Clearing them out is a housekeeping task for the machine owner.

### Supported PEM Formats

- `BEGIN CERTIFICATE`
- `BEGIN RSA PRIVATE KEY`
- `BEGIN EC PRIVATE KEY`
- `BEGIN PRIVATE KEY`
- `BEGIN ENCRYPTED PRIVATE KEY`

`BEGIN RSA PRIVATE KEY` and `BEGIN EC PRIVATE KEY` are the traditional OpenSSL forms, PKCS#1 for RSA and SEC1 (RFC 5915) for EC, and they are read unencrypted only. A SEC1 key takes its curve from its own parameters, and it is read from a separate key file or from a combined file that also holds the certificate. `BEGIN PRIVATE KEY` and `BEGIN ENCRYPTED PRIVATE KEY` are PKCS#8 and hold either an RSA or an EC key.

### Key Algorithms

RSA keys and EC keys on the P-256, P-384 and P-521 curves can sign. `GetSignatureAlgorithm` reports the family of the loaded key paired with `HashAlgorithm`, so an EC key reports `smECDSA_SHA1`, `smECDSA_SHA256`, `smECDSA_SHA384` or `smECDSA_SHA512`, and an RSA key the matching `smRSA_*` value. The digest follows `HashAlgorithm`, not the curve.

**Upgrade note.** Earlier versions could not load a `BEGIN EC PRIVATE KEY` block, could not save a SEC1 or an encrypted PKCS#8 key with `SaveToP12`, and reported an EC key configured for SHA-1 as a SHA-2 variant, so the signature declared a digest it was not made with. `SaveToP12` called after `LoadCertificateOnly` also exported the private key of the previous `LoadFromFile`.

### Example

```pascal
var
  vPEM: TsgcPEMKeyProvider;
begin
  vPEM := TsgcPEMKeyProvider.Create(nil);
  try
    vPEM.CertificateFile := 'cert.pem';
    vPEM.PrivateKeyFile := 'key.pem';
    vPEM.PrivateKeyPassword := '';
    vPEM.LoadFromFile;
    // Assign to signer: vSigner.KeyProvider := vPEM;
  finally
    vPEM.Free;
  end;
end;
```

```cpp
TsgcPEMKeyProvider *vPEM = new TsgcPEMKeyProvider(NULL);
try {
    vPEM->CertificateFile = "cert.pem";
    vPEM->PrivateKeyFile = "key.pem";
    vPEM->PrivateKeyPassword = "";
    vPEM->LoadFromFile();
    // Assign to signer: vSigner->KeyProvider = vPEM;
}
__finally {
    delete vPEM;
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Certificate: TsgcX509Certificate (read-only)` | [TsgcX509Certificate](../types/TsgcX509Certificate.md) | `__property TsgcX509Certificate * Certificate /* read-only */;` | Read-only. The loaded certificate. |
| `CertificateLoaded: Boolean (read-only)` | `Boolean` | `__property bool CertificateLoaded /* read-only */;` | Read-only. True after a successful certificate load. Useful when you only intend to inspect the certificate via `LoadCertificateOnly` without loading a private key. |
| `HashAlgorithm: TsgcHashAlgorithm` | [TsgcHashAlgorithm](../types/TsgcHashAlgorithm.md) | `__property TsgcHashAlgorithm HashAlgorithm;` | Public rather than published, so it is not streamed into the `.dfm` and does not appear in the Object Inspector. Hash algorithm used when signing, with an RSA or an EC key, and the digest half of the algorithm `GetSignatureAlgorithm` reports. The signers set it themselves so that it matches the digest they declare, so only set it when calling `SignData` directly without going through a signer. |
| `CertificateFile: string` | `string` | `__property UnicodeString CertificateFile;` | Path to the certificate file (.pem, .crt). |
| `PrivateKeyFile: string` | `string` | `__property UnicodeString PrivateKeyFile;` | Path to the private key file (.pem, .key). |
| `PrivateKeyPassword: string` | `string` | `__property UnicodeString PrivateKeyPassword;` | Password for the private key, if encrypted. Decrypts encrypted PKCS#8 (`-----BEGIN ENCRYPTED PRIVATE KEY-----`) blocks holding an RSA or an EC key via the Windows BCrypt API (PBES2 / PBKDF2 / AES-CBC). A traditional OpenSSL key encrypted with `Proc-Type` and `DEK-Info` headers is not supported. Convert it to encrypted PKCS#8 first, for example with `openssl pkcs8 -topk8`. |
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
procedure LoadFromFile;
procedure LoadFromFile(const aCertFile, aKeyFile: string; const aKeyPassword: string = '');
procedure LoadCertificateOnly;
procedure LoadCertificateOnly(const aCertFile: string);
function SignDataPSS(const aData: TBytes): TBytes;
function SupportsSignDigest: Boolean;
procedure SaveToP12(const aFileName: string; const aPassword: string);
function SaveToP12Bytes(const aPassword: string): TBytes;
function GetIssuerCertificate: TBytes;
function GetIssuerCertificate(const aCertDER: TBytes): TBytes;
function GetCertificateChain: TsgcCertificateChain;
function GetCertificateChain(const aCertDER: TBytes): TsgcCertificateChain;
function SignDigest(const aDigest: TBytes; aHashAlg: TsgcHashAlgorithm): TBytes;
function SignDataWithHash(const aData: TBytes; aHashAlg: TsgcHashAlgorithm): TBytes;
```

C++Builder

```cpp
void __fastcall LoadFromFile();
void __fastcall LoadFromFile(const UnicodeString aCertFile, const UnicodeString aKeyFile, const UnicodeString aKeyPassword = '');
void __fastcall LoadCertificateOnly();
void __fastcall LoadCertificateOnly(const UnicodeString aCertFile);
System::DynamicArray<System::Byte> __fastcall SignDataPSS(const System::DynamicArray<System::Byte> aData);
bool __fastcall SupportsSignDigest();
void __fastcall SaveToP12(const UnicodeString aFileName, const UnicodeString aPassword);
System::DynamicArray<System::Byte> __fastcall SaveToP12Bytes(const UnicodeString aPassword);
System::DynamicArray<System::Byte> __fastcall GetIssuerCertificate();
System::DynamicArray<System::Byte> __fastcall GetIssuerCertificate(const System::DynamicArray<System::Byte> aCertDER);
TsgcCertificateChain __fastcall GetCertificateChain();
TsgcCertificateChain __fastcall GetCertificateChain(const System::DynamicArray<System::Byte> aCertDER);
System::DynamicArray<System::Byte> __fastcall SignDigest(const System::DynamicArray<System::Byte> aDigest, TsgcHashAlgorithm aHashAlg);
System::DynamicArray<System::Byte> __fastcall SignDataWithHash(const System::DynamicArray<System::Byte> aData, TsgcHashAlgorithm aHashAlg);
```

| Methods | Description |
| --- | --- |
| `LoadFromFile` | Loads the certificate and private key using the current property values. |
| `LoadCertificateOnly` | Loads only the certificate using the current `CertificateFile` property, without requiring a private key. Useful for certificate inspection (chain, validity, thumbprint) when no signing operation is intended. A private key loaded before is released, so signing and `SaveToP12` raise until `LoadFromFile` runs again. |
| `SaveToP12` | Writes the loaded certificate and its private key to a password-protected PKCS#12 (.pfx, .p12) file. `aPassword` is the password of the new file. Every private key format the provider loads can be saved, a SEC1 EC key and an encrypted PKCS#8 key included. Raises an exception when no private key is loaded. |
| `SaveToP12Bytes` | Same as `SaveToP12`, but returns the PKCS#12 bytes instead of writing a file. |

## Method details

### LoadFromFile

Loads the certificate and private key using the current property values.

```pascal
procedure LoadFromFile;
procedure LoadFromFile(const aCertFile, aKeyFile: string; const aKeyPassword: string = '');
```

```cpp
void __fastcall LoadFromFile();
void __fastcall LoadFromFile(const UnicodeString aCertFile, const UnicodeString aKeyFile, const UnicodeString aKeyPassword = '');
```

### LoadCertificateOnly

Loads only the certificate using the current `CertificateFile` property, without requiring a private key. Useful for certificate inspection (chain, validity, thumbprint) when no signing operation is intended. A private key loaded before is released, so signing and `SaveToP12` raise until `LoadFromFile` runs again.

```pascal
procedure LoadCertificateOnly;
procedure LoadCertificateOnly(const aCertFile: string);
```

```cpp
void __fastcall LoadCertificateOnly();
void __fastcall LoadCertificateOnly(const UnicodeString aCertFile);
```

### SaveToP12

Writes the loaded certificate and its private key to a password-protected PKCS#12 (.pfx, .p12) file. `aPassword` is the password of the new file. Every private key format the provider loads can be saved, a SEC1 EC key and an encrypted PKCS#8 key included. Raises an exception when no private key is loaded.

```pascal
procedure SaveToP12(const aFileName: string; const aPassword: string);
```

```cpp
void __fastcall SaveToP12(const UnicodeString aFileName, const UnicodeString aPassword);
```

### SaveToP12Bytes

Same as `SaveToP12`, but returns the PKCS#12 bytes instead of writing a file.

```pascal
function SaveToP12Bytes(const aPassword: string): TBytes;
```

```cpp
System::DynamicArray<System::Byte> __fastcall SaveToP12Bytes(const UnicodeString aPassword);
```

