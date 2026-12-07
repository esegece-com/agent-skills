# TsgcCertumSimplySignProvider

unit: sgcSign_KeyProvider_Certum

Add `sgcSign_KeyProvider_Certum` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

Unit: **sgcSign_KeyProvider_Certum**

Cloud signing via the Certum SimplySign service. The component authenticates using OAuth2 credentials and a user PIN, then performs signing operations through the Certum SimplySign REST API. Private keys are stored securely on Certum's cloud infrastructure.

### Example

```pascal
var
  vCertum: TsgcCertumSimplySignProvider;
begin
  vCertum := TsgcCertumSimplySignProvider.Create(nil);
  try
    vCertum.ClientId := 'your-client-id';
    vCertum.ClientSecret := 'your-client-secret';
    vCertum.Username := 'user@example.com';
    vCertum.Password := 'account-password';
    vCertum.PIN := '123456';
    vCertum.BaseURL := 'https://cloudsign.certum.pl';
    vCertum.Connect;
    // Assign to signer: vSigner.KeyProvider := vCertum;
  finally
    vCertum.Free;
  end;
end;
```

```cpp
TsgcCertumSimplySignProvider *vCertum = new TsgcCertumSimplySignProvider(NULL);
try {
    vCertum->ClientId = "your-client-id";
    vCertum->ClientSecret = "your-client-secret";
    vCertum->Username = "user@example.com";
    vCertum->Password = "account-password";
    vCertum->PIN = "123456";
    vCertum->BaseURL = "https://cloudsign.certum.pl";
    vCertum->Connect();
    // Assign to signer: vSigner->KeyProvider = vCertum;
}
__finally {
    delete vCertum;
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Certificate: TsgcX509Certificate (read-only)` | [TsgcX509Certificate](../types/TsgcX509Certificate.md) | `__property TsgcX509Certificate * Certificate /* read-only */;` |  |
| `CertificateId: string (read-only)` | `string` | `__property UnicodeString CertificateId /* read-only */;` |  |
| `ClientId: string` | `string` | `__property UnicodeString ClientId;` | OAuth2 client ID provided by Certum. |
| `ClientSecret: string` | `string` | `__property UnicodeString ClientSecret;` | OAuth2 client secret. |
| `Username: string` | `string` | `__property UnicodeString Username;` | SimplySign account username. |
| `Password: string` | `string` | `__property UnicodeString Password;` | SimplySign account password. |
| `PIN: string` | `string` | `__property UnicodeString PIN;` | PIN for the cloud-stored certificate. |
| `BaseURL: string` | `string` | `__property UnicodeString BaseURL;` | SimplySign API base URL. |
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
function ListCertificates: string;
procedure SelectCertificate(const aCertId: string);
function GetIssuerCertificate: TBytes;
function GetIssuerCertificate(const aCertDER: TBytes): TBytes;
function GetCertificateChain: TsgcCertificateChain;
function GetCertificateChain(const aCertDER: TBytes): TsgcCertificateChain;
function SupportsSignDigest: Boolean;
function SignDigest(const aDigest: TBytes; aHashAlg: TsgcHashAlgorithm): TBytes;
function SignDataWithHash(const aData: TBytes; aHashAlg: TsgcHashAlgorithm): TBytes;
```

C++Builder

```cpp
void __fastcall Connect();
UnicodeString __fastcall ListCertificates();
void __fastcall SelectCertificate(const UnicodeString aCertId);
System::DynamicArray<System::Byte> __fastcall GetIssuerCertificate();
System::DynamicArray<System::Byte> __fastcall GetIssuerCertificate(const System::DynamicArray<System::Byte> aCertDER);
TsgcCertificateChain __fastcall GetCertificateChain();
TsgcCertificateChain __fastcall GetCertificateChain(const System::DynamicArray<System::Byte> aCertDER);
bool __fastcall SupportsSignDigest();
System::DynamicArray<System::Byte> __fastcall SignDigest(const System::DynamicArray<System::Byte> aDigest, TsgcHashAlgorithm aHashAlg);
System::DynamicArray<System::Byte> __fastcall SignDataWithHash(const System::DynamicArray<System::Byte> aData, TsgcHashAlgorithm aHashAlg);
```

| Methods | Description |
| --- | --- |
| `Connect` | Authenticates with the SimplySign service using the provided credentials. |
| `ListCertificates` | Returns a list of certificates available in the user's SimplySign account. |

## Method details

### Connect

Authenticates with the SimplySign service using the provided credentials.

```pascal
procedure Connect;
```

```cpp
void __fastcall Connect();
```

### ListCertificates

Returns a list of certificates available in the user's SimplySign account.

```pascal
function ListCertificates: string;
```

```cpp
UnicodeString __fastcall ListCertificates();
```

