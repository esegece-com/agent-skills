# TsgcHashiCorpVaultKeyProvider

unit: sgcSign_KeyProvider_Vault

Add `sgcSign_KeyProvider_Vault` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

Unit: **sgcSign_KeyProvider_Vault**

Signing via HashiCorp Vault Transit secrets engine. The component connects to a Vault server, authenticates with a token, and uses the Transit engine to perform signing operations. Private keys are managed by Vault and never leave the server.

**Note:** The Vault Transit engine only manages cryptographic keys, it does not store certificates. You must provide the signing certificate externally using the SetCertificateFromFile method. The file must be DER encoded (.cer, .der).

### Supported key types

Only **RSA** Transit keys can be used for signing: `rsa-2048`, `rsa-3072` and `rsa-4096`. `Connect` reads the key type from Vault and refuses anything else, so an `ecdsa-p256`, `ecdsa-p384` or `ed25519` key fails at configuration time with `Vault key type "<type>" is not supported. Only RSA transit keys (rsa-2048, rsa-3072, rsa-4096) can be used for signing`.

The reason is that the whole signing path is RSA. The Transit sign request asks Vault for `pkcs1v15`, and the component reports `smRSA_SHA256` as the signature algorithm, which is what the CMS SignerInfo, the RFC 3161 timestamp request and the `ds:SignatureMethod` URI all record.

**Important.** This is a change in behaviour for existing applications. An ECDSA or Ed25519 Transit key was accepted by earlier releases and appeared to work, but the signature it produced was labelled RSA-SHA256 in every structure that records the algorithm, over bytes that are not an RSA signature, and no validator accepts such a file. Refusing the key at `Connect` reports the problem where it can be acted on. Point the component at an RSA Transit key. Full support for the other key types is a possible future enhancement rather than a defect: it needs per type hash selection, the `signature_algorithm` field omitted for EC keys, DER handling for the returned signature, and `prehashed` turned off for Ed25519.

### Example

```pascal
var
  vVault: TsgcHashiCorpVaultKeyProvider;
begin
  vVault := TsgcHashiCorpVaultKeyProvider.Create(nil);
  try
    vVault.VaultAddress := 'https://vault.example.com:8200';
    vVault.Token := 's.myVaultToken';
    vVault.MountPath := 'transit';
    vVault.KeyName := 'my-signing-key';
    vVault.Connect;
    // Certificate must be provided externally
    vVault.SetCertificateFromFile('C:\certs\signing-cert.cer');
    // Assign to signer: vSigner.KeyProvider := vVault;
  finally
    vVault.Free;
  end;
end;
```

```cpp
TsgcHashiCorpVaultKeyProvider *vVault = new TsgcHashiCorpVaultKeyProvider(NULL);
try {
    vVault->VaultAddress = "https://vault.example.com:8200";
    vVault->Token = "s.myVaultToken";
    vVault->MountPath = "transit";
    vVault->KeyName = "my-signing-key";
    vVault->Connect();
    // Certificate must be provided externally
    vVault->SetCertificateFromFile("C:\\certs\\signing-cert.cer");
    // Assign to signer: vSigner->KeyProvider = vVault;
}
__finally {
    delete vVault;
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `ExternalCertificate: TsgcX509Certificate (read-only)` | [TsgcX509Certificate](../types/TsgcX509Certificate.md) | `__property TsgcX509Certificate * ExternalCertificate /* read-only */;` |  |
| `VaultAddress: string` | `string` | `__property UnicodeString VaultAddress;` | Base URL of the Vault server (e.g. 'https://vault.example.com:8200'). |
| `Token: string` | `string` | `__property UnicodeString Token;` | Vault authentication token. |
| `MountPath: string` | `string` | `__property UnicodeString MountPath;` | Mount path of the Transit secrets engine. |
| `KeyName: string` | `string` | `__property UnicodeString KeyName;` | Name of the Transit key to use for signing. Must be an RSA key. |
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
procedure Connect;
procedure SetCertificate(const aCertDER: TBytes);
procedure SetCertificateFromFile(const aFileName: string);
function SupportsSignDigest: Boolean;
function GetIssuerCertificate: TBytes;
function GetIssuerCertificate(const aCertDER: TBytes): TBytes;
function GetCertificateChain: TsgcCertificateChain;
function GetCertificateChain(const aCertDER: TBytes): TsgcCertificateChain;
function SignDigest(const aDigest: TBytes; aHashAlg: TsgcHashAlgorithm): TBytes;
function SignDataWithHash(const aData: TBytes; aHashAlg: TsgcHashAlgorithm): TBytes;
```

C++Builder

```cpp
void __fastcall Connect();
void __fastcall SetCertificate(const System::DynamicArray<System::Byte> aCertDER);
void __fastcall SetCertificateFromFile(const UnicodeString aFileName);
bool __fastcall SupportsSignDigest();
System::DynamicArray<System::Byte> __fastcall GetIssuerCertificate();
System::DynamicArray<System::Byte> __fastcall GetIssuerCertificate(const System::DynamicArray<System::Byte> aCertDER);
TsgcCertificateChain __fastcall GetCertificateChain();
TsgcCertificateChain __fastcall GetCertificateChain(const System::DynamicArray<System::Byte> aCertDER);
System::DynamicArray<System::Byte> __fastcall SignDigest(const System::DynamicArray<System::Byte> aDigest, TsgcHashAlgorithm aHashAlg);
System::DynamicArray<System::Byte> __fastcall SignDataWithHash(const System::DynamicArray<System::Byte> aData, TsgcHashAlgorithm aHashAlg);
```

| Methods | Description |
| --- | --- |
| `Connect` | Connects to the Vault server, verifies access to the specified Transit key, and checks that the key type is RSA. Raises for any other key type. |
| `SetCertificateFromFile` | Loads the signing certificate from an external DER-encoded file (.cer, .der). Required because Vault Transit does not store certificates. |

## Method details

### Connect

Connects to the Vault server, verifies access to the specified Transit key, and checks that the key type is RSA. Raises for any other key type.

```pascal
procedure Connect;
```

```cpp
void __fastcall Connect();
```

### SetCertificateFromFile

Loads the signing certificate from an external DER-encoded file (.cer, .der). Required because Vault Transit does not store certificates.

```pascal
procedure SetCertificateFromFile(const aFileName: string);
```

```cpp
void __fastcall SetCertificateFromFile(const UnicodeString aFileName);
```

