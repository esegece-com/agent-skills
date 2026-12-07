# TsgcGCloudKMSKeyProvider

unit: sgcSign_KeyProvider_GCloud

Add `sgcSign_KeyProvider_GCloud` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

Unit: **sgcSign_KeyProvider_GCloud**

Cloud signing via Google Cloud Key Management Service (Cloud KMS). The component authenticates with a service account and delegates signing operations to a Cloud KMS asymmetric key. Private keys are managed entirely by Google Cloud and never leave the service.

**Note:** Cloud KMS returns the **public key** of the key version, not an X.509 certificate. A public key carries no subject, no issuer, no serial number and no validity, so it cannot be embedded where a signer needs a certificate. The signing certificate must therefore be supplied separately, with SetCertificate or SetCertificateFromFile. This is required configuration, not an option: until a certificate has been set, the component raises an error naming both methods and no signature is produced.

### Key versions

A Cloud KMS key version signs with one fixed algorithm. `Connect` reads it, and the provider follows it everywhere: in the algorithm `GetSignatureAlgorithm` reports, in the digest each sign request carries (`sha256`, `sha384` or `sha512`) and in the form of the signature it returns.

| Key version algorithm | Reported algorithm | Digest | Signs through |
| --- | --- | --- | --- |
| RSA_SIGN_PKCS1_2048_SHA256 | smRSA_SHA256 | SHA-256 | Signers set to SHA-256, and SignDigest |
| RSA_SIGN_PKCS1_3072_SHA256 | smRSA_SHA256 | SHA-256 | Signers set to SHA-256, and SignDigest |
| RSA_SIGN_PKCS1_4096_SHA256 | smRSA_SHA256 | SHA-256 | Signers set to SHA-256, and SignDigest |
| EC_SIGN_P256_SHA256 | smECDSA_SHA256 | SHA-256 | Signers set to SHA-256, and SignDigest |
| EC_SIGN_P384_SHA384 | smECDSA_SHA384 | SHA-384 | SignDigest only |
| RSA_SIGN_PKCS1_4096_SHA512 | smRSA_SHA512 | SHA-512 | SignDigest only |

Any other algorithm is refused by `Connect` with a message naming it, the RSA-PSS, raw PKCS#1, secp256k1, Ed25519 and post-quantum key versions included. The signers label a signature as RSA PKCS#1 v1.5 or as ECDSA, so a signature from one of those key versions would be declared as something it is not.

The SHA-256 key versions work with every signer, XAdES, CAdES, PAdES, Authenticode, NuGet and the TSA client among them, and with `SignDigest`, the key provider method that signs a digest computed elsewhere. The signers declare SHA-256 for a cloud provider, so `SignData` refuses `EC_SIGN_P384_SHA384` and `RSA_SIGN_PKCS1_4096_SHA512`. Those two sign only through `SignDigest`, with a SHA-384 or a SHA-512 digest respectively, which is what the signing server's POST /api/v1/sign/raw route does.

`SignDigest` refuses a digest the key version does not sign, and the message names the key version algorithm. For a SHA-256 key version the message still says `this provider only supports SHA-256`, which the signing server answers with `400 bad_request`.

**Upgrade note.** Earlier versions labelled every Google Cloud key as RSA with SHA-256, so a signature made with an EC or an RSA-PSS key version was declared as something it was not and did not validate. Such signatures have to be produced again. `Connect` now refuses an RSA-PSS key version, so use one of the key versions above instead.

### Signing certificate

Cloud KMS holds the private key and answers `getPublicKey` with a SubjectPublicKeyInfo, which is the algorithm identifier plus the public key bits and nothing else. Every signature format sgcSign produces needs the X.509 certificate issued for that key, so obtain the certificate from the CA that certified the key version and hand it to the component before signing:

- `SetCertificateFromFile` reads a DER-encoded certificate file (`.cer`, `.der`).
- `SetCertificate` takes the same certificate as DER bytes, for callers that already hold it in memory or read it from a database.

Either call may be made before or after `Connect`. If neither has been called, the first signer that asks for the certificate raises an error naming both methods.

### Authentication

The component reads the service account document assigned to **ServiceAccountJSON**, constructs a **JWT (JSON Web Token)** assertion and exchanges it for an OAuth2 access token via Google's token endpoint. That access token then authorizes all Cloud KMS API requests.

The assertion is signed with RSASSA-PKCS1-v1_5 over SHA-256 using the `private_key` of the service account, which is what the `RS256` value in the JWT header declares and what Google verifies against the registered public key. Earlier releases signed the assertion incorrectly and the token endpoint answered `invalid_grant`, so service account authentication now works where it previously could not complete.

### Example

```pascal
var
  vGCloud: TsgcGCloudKMSKeyProvider;
  oJSON: TStringList;
begin
  vGCloud := TsgcGCloudKMSKeyProvider.Create(nil);
  try
    vGCloud.ProjectId := 'my-project';
    vGCloud.LocationId := 'global';
    vGCloud.KeyRingId := 'my-key-ring';
    vGCloud.KeyId := 'my-signing-key';
    vGCloud.KeyVersion := '1';
    // ServiceAccountJSON takes the contents of the file, not its path
    oJSON := TStringList.Create;
    try
      oJSON.LoadFromFile('C:\keys\service-account.json');
      vGCloud.ServiceAccountJSON := oJSON.Text;
    finally
      oJSON.Free;
    end;
    vGCloud.Connect;
    // Cloud KMS returns a public key, so the certificate is supplied here
    vGCloud.SetCertificateFromFile('C:\certs\signing-cert.cer');
    // Assign to signer: vSigner.KeyProvider := vGCloud;
  finally
    vGCloud.Free;
  end;
end;
```

```cpp
TsgcGCloudKMSKeyProvider *vGCloud = new TsgcGCloudKMSKeyProvider(NULL);
TStringList *oJSON = new TStringList();
try {
    vGCloud->ProjectId = "my-project";
    vGCloud->LocationId = "global";
    vGCloud->KeyRingId = "my-key-ring";
    vGCloud->KeyId = "my-signing-key";
    vGCloud->KeyVersion = "1";
    // ServiceAccountJSON takes the contents of the file, not its path
    oJSON->LoadFromFile("C:\\keys\\service-account.json");
    vGCloud->ServiceAccountJSON = oJSON->Text;
    vGCloud->Connect();
    // Cloud KMS returns a public key, so the certificate is supplied here
    vGCloud->SetCertificateFromFile("C:\\certs\\signing-cert.cer");
    // Assign to signer: vSigner->KeyProvider = vGCloud;
}
__finally {
    delete oJSON;
    delete vGCloud;
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Certificate: TsgcX509Certificate (read-only)` | [TsgcX509Certificate](../types/TsgcX509Certificate.md) | `__property TsgcX509Certificate * Certificate /* read-only */;` |  |
| `ProjectId: string` | `string` | `__property UnicodeString ProjectId;` | Google Cloud project ID. |
| `LocationId: string` | `string` | `__property UnicodeString LocationId;` | Cloud KMS location (e.g. 'global', 'us-east1'). |
| `KeyRingId: string` | `string` | `__property UnicodeString KeyRingId;` | Name of the key ring. |
| `KeyId: string` | `string` | `__property UnicodeString KeyId;` | Name of the cryptographic key. |
| `KeyVersion: string` | `string` | `__property UnicodeString KeyVersion;` | Key version number (e.g. '1'). |
| `ServiceAccountJSON: string` | `string` | `__property UnicodeString ServiceAccountJSON;` | Contents of the service account JSON key file. This is the JSON document itself, not a path to it: the component reads `client_email` and `private_key` straight out of the assigned text. Load the file and assign what it contains. |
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
| `Connect` | Authenticates with Google Cloud and fetches the public key of the specified KMS key version together with its algorithm, which Cloud KMS returns in the `algorithm` field of the same answer, so no extra request is made. Raises if that field is missing or names an algorithm the provider does not support, see Key versions. Each call first clears what was cached about the previous key version. Call it again after changing ProjectId, LocationId, KeyRingId, KeyId or KeyVersion, because signing raises until it has run for the new key version. |
| `SetCertificate` | Supplies the X.509 signing certificate that the signers embed, as DER-encoded bytes. Required, because Cloud KMS returns a public key and not a certificate. |
| `SetCertificateFromFile` | Reads the signing certificate from a file and passes it to SetCertificate. The file must be DER encoded (.cer, .der). Raises if the file does not exist. |

## Method details

### Connect

Authenticates with Google Cloud and fetches the public key of the specified KMS key version together with its algorithm, which Cloud KMS returns in the `algorithm` field of the same answer, so no extra request is made. Raises if that field is missing or names an algorithm the provider does not support, see Key versions. Each call first clears what was cached about the previous key version. Call it again after changing ProjectId, LocationId, KeyRingId, KeyId or KeyVersion, because signing raises until it has run for the new key version.

```pascal
procedure Connect;
```

```cpp
void __fastcall Connect();
```

### SetCertificate

Supplies the X.509 signing certificate that the signers embed, as DER-encoded bytes. Required, because Cloud KMS returns a public key and not a certificate.

```pascal
procedure SetCertificate(const aCertDER: TBytes);
```

```cpp
void __fastcall SetCertificate(const System::DynamicArray<System::Byte> aCertDER);
```

### SetCertificateFromFile

Reads the signing certificate from a file and passes it to SetCertificate. The file must be DER encoded (.cer, .der). Raises if the file does not exist.

```pascal
procedure SetCertificateFromFile(const aFileName: string);
```

```cpp
void __fastcall SetCertificateFromFile(const UnicodeString aFileName);
```

