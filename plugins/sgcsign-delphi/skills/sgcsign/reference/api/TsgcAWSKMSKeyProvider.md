# TsgcAWSKMSKeyProvider

unit: sgcSign_KeyProvider_AWS

Add `sgcSign_KeyProvider_AWS` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

Unit: **sgcSign_KeyProvider_AWS**

Cloud signing via Amazon Web Services Key Management Service (AWS KMS). The component authenticates using AWS Signature V4 and delegates signing operations to a KMS asymmetric key. Private keys are managed entirely by AWS and never leave the service.

**Note:** AWS KMS returns the **public key** of the asymmetric key, not an X.509 certificate. A public key carries no subject, no issuer, no serial number and no validity, so it cannot be embedded where a signer needs a certificate. The signing certificate must therefore be supplied separately, with SetCertificate or SetCertificateFromFile. This is required configuration, not an option: until a certificate has been set, the component raises an error naming both methods and no signature is produced.

### Signing certificate

KMS holds the private key and answers `GetPublicKey` with a SubjectPublicKeyInfo, which is the algorithm identifier plus the public key bits and nothing else. Every signature format sgcSign produces needs the X.509 certificate issued for that key, so obtain the certificate from the CA that certified the KMS key and hand it to the component before signing:

- `SetCertificateFromFile` reads a DER-encoded certificate file (`.cer`, `.der`).
- `SetCertificate` takes the same certificate as DER bytes, for callers that already hold it in memory or read it from a database.

Either call may be made before or after `Connect`. If neither has been called, the first signer that asks for the certificate raises `No signing certificate has been set. AWS KMS returns a public key, not a certificate: call SetCertificate or SetCertificateFromFile with the X.509 certificate issued for KeyId before signing`.

### Authentication

All API requests to AWS KMS are signed using **AWS Signature Version 4**. The component constructs the canonical request, derives the signing key from the secret access key, region, date, and service name, and attaches the resulting signature to each HTTP request header.

### Example

```pascal
var
  vAWS: TsgcAWSKMSKeyProvider;
begin
  vAWS := TsgcAWSKMSKeyProvider.Create(nil);
  try
    vAWS.AccessKeyId := 'AKIAIOSFODNN7EXAMPLE';
    vAWS.SecretAccessKey := 'wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY';
    vAWS.Region := 'us-east-1';
    vAWS.KeyId := 'arn:aws:kms:us-east-1:123456789012:key/my-key-id';
    vAWS.Connect;
    // KMS returns a public key, so the certificate is supplied here
    vAWS.SetCertificateFromFile('C:\certs\signing-cert.cer');
    // Assign to signer: vSigner.KeyProvider := vAWS;
  finally
    vAWS.Free;
  end;
end;
```

```cpp
TsgcAWSKMSKeyProvider *vAWS = new TsgcAWSKMSKeyProvider(NULL);
try {
    vAWS->AccessKeyId = "AKIAIOSFODNN7EXAMPLE";
    vAWS->SecretAccessKey = "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY";
    vAWS->Region = "us-east-1";
    vAWS->KeyId = "arn:aws:kms:us-east-1:123456789012:key/my-key-id";
    vAWS->Connect();
    // KMS returns a public key, so the certificate is supplied here
    vAWS->SetCertificateFromFile("C:\\certs\\signing-cert.cer");
    // Assign to signer: vSigner->KeyProvider = vAWS;
}
__finally {
    delete vAWS;
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Certificate: TsgcX509Certificate (read-only)` | [TsgcX509Certificate](../types/TsgcX509Certificate.md) | `__property TsgcX509Certificate * Certificate /* read-only */;` |  |
| `AccessKeyId: string` | `string` | `__property UnicodeString AccessKeyId;` | AWS IAM access key ID. |
| `SecretAccessKey: string` | `string` | `__property UnicodeString SecretAccessKey;` | AWS IAM secret access key. |
| `Region: string` | `string` | `__property UnicodeString Region;` | AWS region where the KMS key is located. |
| `KeyId: string` | `string` | `__property UnicodeString KeyId;` | KMS key ID, key ARN, or alias ARN. |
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
| `Connect` | Validates the credentials and verifies access to the specified KMS key. |
| `SetCertificate` | Supplies the X.509 signing certificate that the signers embed, as DER-encoded bytes. Required, because AWS KMS returns a public key and not a certificate. |
| `SetCertificateFromFile` | Reads the signing certificate from a file and passes it to SetCertificate. The file must be DER encoded (.cer, .der). Raises if the file does not exist. |

## Method details

### Connect

Validates the credentials and verifies access to the specified KMS key.

```pascal
procedure Connect;
```

```cpp
void __fastcall Connect();
```

### SetCertificate

Supplies the X.509 signing certificate that the signers embed, as DER-encoded bytes. Required, because AWS KMS returns a public key and not a certificate.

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

