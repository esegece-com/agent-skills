# TsgcAzureTrustedSigningProvider

unit: sgcSign_KeyProvider_Azure

Add `sgcSign_KeyProvider_Azure` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

Unit: **sgcSign_KeyProvider_Azure**

Cloud signing via Microsoft Azure Trusted Signing. The component authenticates using OAuth2 client credentials and delegates all signing operations to the Azure Trusted Signing service. Private keys are managed entirely by Azure and never leave the cloud.

### Example

```pascal
var
  vAzure: TsgcAzureTrustedSigningProvider;
begin
  vAzure := TsgcAzureTrustedSigningProvider.Create(nil);
  try
    vAzure.TenantId := 'your-tenant-id';
    vAzure.ClientId := 'your-client-id';
    vAzure.ClientSecret := 'your-client-secret';
    vAzure.AccountName := 'mySigningAccount';
    vAzure.CertificateProfileName := 'default';
    vAzure.Endpoint := 'https://eus.codesigning.azure.net';
    vAzure.Connect;
    // Assign to signer: vSigner.KeyProvider := vAzure;
  finally
    vAzure.Free;
  end;
end;
```

```cpp
TsgcAzureTrustedSigningProvider *vAzure = new TsgcAzureTrustedSigningProvider(NULL);
try {
    vAzure->TenantId = "your-tenant-id";
    vAzure->ClientId = "your-client-id";
    vAzure->ClientSecret = "your-client-secret";
    vAzure->AccountName = "mySigningAccount";
    vAzure->CertificateProfileName = "default";
    vAzure->Endpoint = "https://eus.codesigning.azure.net";
    vAzure->Connect();
    // Assign to signer: vSigner->KeyProvider = vAzure;
}
__finally {
    delete vAzure;
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Certificate: TsgcX509Certificate (read-only)` | [TsgcX509Certificate](../types/TsgcX509Certificate.md) | `__property TsgcX509Certificate * Certificate /* read-only */;` |  |
| `TenantId: string` | `string` | `__property UnicodeString TenantId;` | Azure AD tenant ID (GUID). |
| `ClientId: string` | `string` | `__property UnicodeString ClientId;` | OAuth2 application (client) ID. |
| `ClientSecret: string` | `string` | `__property UnicodeString ClientSecret;` | OAuth2 client secret. |
| `AccountName: string` | `string` | `__property UnicodeString AccountName;` | Azure Trusted Signing account name. |
| `CertificateProfileName: string` | `string` | `__property UnicodeString CertificateProfileName;` | Certificate profile within the signing account. |
| `Endpoint: string` | `string` | `__property UnicodeString Endpoint;` | Azure Trusted Signing API endpoint URL. |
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
| `Connect` | Authenticates with Azure AD using client credentials and prepares the provider for signing operations. |

## Method details

### Connect

Authenticates with Azure AD using client credentials and prepares the provider for signing operations.

```pascal
procedure Connect;
```

```cpp
void __fastcall Connect();
```

