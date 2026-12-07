# TsgcWindowsCertStoreProvider

unit: sgcSign_KeyProvider_WinCertStore

Add `sgcSign_KeyProvider_WinCertStore` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

Unit: **sgcSign_KeyProvider_WinCertStore**

Accesses certificates from the Windows Certificate Store. Signing operations are performed via the Windows CNG (Cryptography Next Generation) API, so the private key never leaves the store. RSA keys and EC keys on the P-256, P-384 and P-521 curves can sign.

### Certificate Details and Filters

The detail overload of `EnumerateCertificates` and `EnumerateCertificateList` take a set of details to include and a set of filters to apply.

| TsgcCertificateDetail value | Adds to each line |
| --- | --- |
| cdThumbprint | `, HASH:<SHA-1 thumbprint, uppercase hex>` |
| cdNIF | `, NIF:<subject serialNumber attribute, OID 2.5.4.5>` |
| cdSerialNumber | `, SERIAL:<certificate serial number, hex>` |
| cdIssuer | `, ISSUER:<issuer display name>` |
| cdValidity | `, VALID:<NotBefore> - <NotAfter>` (yyyy-mm-dd) |

| TsgcCertificateFilter value | Effect |
| --- | --- |
| cfNotExpired | Excludes certificates that are expired or not yet valid. |
| cfPrivateKey | Excludes certificates with no associated private key, i.e. certificates you cannot sign with. |

A detail with no value for a given certificate, for example a NIF-less certificate under `cdNIF`, is simply skipped on that line. In .NET both sets are `[Flags]` enums, `TsgcCertificateDetails` and `TsgcCertificateFilters`, combined with `|` instead of `[ ]`.

### Entries that do not parse

Windows keeps some of what it stores raw, the name blob among it, so a store can hold an entry that CryptoAPI enumerates happily and that this parser cannot read. An entry like that is passed over and the walk continues, and `SkippedCertificates` counts how many were passed over on the last enumeration.

The count is what tells two identical-looking outcomes apart. `Count = 0` with `SkippedCertificates = 0` means the store really is empty. `Count = 0` with `SkippedCertificates = 40` means the store is full of material this parser cannot read, which is a very different thing to act on, particularly when the store was named as a trust anchor source and is now contributing nothing.

**Upgrade note.** A single unparseable entry used to abandon the whole enumeration, so a store holding one of them returned nothing at all. A store named in `TrustedCertificateStore` on TsgcSignatureVerifier could therefore contribute zero trust anchors without saying so. The enumeration now returns every entry it could read, so a caller that saw an empty list can start seeing certificates in it.

### TsgcX509Certificate Fields (store enumeration)

Each item is a full TsgcX509Certificate, declared in **sgcSign_X509**, so that unit belongs in your uses clause. The certificate is parsed once during enumeration and nothing is copied out of it, so every property of the parser is available on the item, not only the ones listed here.

| Property | Type | Description |
| --- | --- | --- |
| Subject | string | Distinguished name of the subject, parsed from the certificate. `SubjectCN` gives the common name on its own. |
| Issuer | string | Distinguished name of the issuer, parsed from the certificate. `IssuerCN` gives the common name on its own. |
| SerialNumber | string | Certificate serial number, hex. |
| Thumbprint | string | SHA-1 thumbprint, uppercase hex, no separators. |
| NIF | string | Subject serialNumber attribute (OID 2.5.4.5), falling back to organizationIdentifier (OID 2.5.4.97) when the certificate carries no serialNumber, which is what a qualified company seal does. Empty when it carries neither. |
| NotBefore / NotAfter | TDateTime | Validity period, in UTC. Use `NotBeforeLocal` / `NotAfterLocal` to show it in local time. |
| HasPrivateKey | Boolean | True when the certificate has an associated private key in the store. |
| RawData | TBytes | DER-encoded certificate. |
| SlotIndex | Integer | Token slot the certificate was read from. Only meaningful for certificates enumerated from a PKCS#11 token, so it is always `-1` here. See TsgcPKCS11Provider. |
| TokenLabel | string | Token label as reported by the driver. Only meaningful for PKCS#11 tokens, so it is always empty here. |

### Key Algorithms

RSA keys and EC keys on the P-256, P-384 and P-521 curves can sign. The key algorithm is read from the private key itself each time a certificate is selected, by subject or by thumbprint, and the public key of the certificate is used only when the key cannot tell. The algorithm the certificate authority signed the certificate with plays no part, so a certificate holding an EC key issued by an RSA authority signs as ECDSA. `GetSignatureAlgorithm` reports that family paired with `HashAlgorithm`, so an EC key reports `smECDSA_SHA1`, `smECDSA_SHA256`, `smECDSA_SHA384` or `smECDSA_SHA512`, and an RSA key the matching `smRSA_*` value.

**Upgrade note.** Earlier versions treated every key as RSA, so a certificate with an EC key was reported as RSA and could not sign.

### Store Locations

- **cslCurrentUser**: Opens the current user's personal certificate store. No elevated privileges required.
- **cslLocalMachine**: Opens the machine-wide certificate store. May require administrator privileges.

### Example

```pascal
var
  vWinCert: TsgcWindowsCertStoreProvider;
  vCerts: TStringList;
  I: Integer;
begin
  vWinCert := TsgcWindowsCertStoreProvider.Create(nil);
  try
    // List certificates
    vCerts := vWinCert.EnumerateCertificates;
    try
      for I := 0 to vCerts.Count - 1 do
        memoLog.Lines.Add(vCerts[I]);
    finally
      vCerts.Free;
    end;

    // Select by subject
    vWinCert.SelectCertificateBySubject('My Company');
    // Now assign to signer
  finally
    vWinCert.Free;
  end;
end;
```

```cpp
TsgcWindowsCertStoreProvider *vWinCert = new TsgcWindowsCertStoreProvider(NULL);
try {
    // List certificates
    TStringList *vCerts = vWinCert->EnumerateCertificates();
    try {
        for (int i = 0; i < vCerts->Count; i++)
            memoLog->Lines->Add(vCerts->Strings[i]);
    }
    __finally {
        delete vCerts;
    }

    // Select by subject
    vWinCert->SelectCertificateBySubject("My Company");
    // Now assign to signer
}
__finally {
    delete vWinCert;
}
```

### Example: Disambiguating Certificates with the Same Subject

Several certificates can share the same subject CN, for example when the same person holds certificates from different providers. Use the detail overload to tell them apart and to select one unambiguously by thumbprint.

```pascal
var
  vWinCert: TsgcWindowsCertStoreProvider;
  vCerts: TStringList;
  vList: TsgcX509CertificateList;
  I: Integer;
begin
  vWinCert := TsgcWindowsCertStoreProvider.Create(nil);
  try
    // List certificates with thumbprint, NIF and validity, skipping expired
    // certificates and certificates without a private key
    vCerts := vWinCert.EnumerateCertificates([cdThumbprint, cdNIF, cdValidity],
      [cfNotExpired, cfPrivateKey]);
    try
      for I := 0 to vCerts.Count - 1 do
        memoLog.Lines.Add(vCerts[I]);
    finally
      vCerts.Free;
    end;

    // Same enumeration as certificate objects: pick the one with a given NIF
    vList := vWinCert.EnumerateCertificateList([cfNotExpired, cfPrivateKey]);
    try
      for I := 0 to vList.Count - 1 do
        if vList[I].NIF = '12345678A' then
        begin
          vWinCert.SelectCertificateByThumbprint(vList[I].Thumbprint);
          Break;
        end;
    finally
      vList.Free;
    end;
  finally
    vWinCert.Free;
  end;
end;
```

```cpp
TsgcWindowsCertStoreProvider *vWinCert = new TsgcWindowsCertStoreProvider(NULL);
try {
    // List certificates with thumbprint, NIF and validity, skipping expired
    // certificates and certificates without a private key
    Set<TsgcCertificateDetail, cdThumbprint, cdValidity> vDetails;
    vDetails << cdThumbprint << cdNIF << cdValidity;
    Set<TsgcCertificateFilter, cfNotExpired, cfPrivateKey> vFilters;
    vFilters << cfNotExpired << cfPrivateKey;

    TStringList *vCerts = vWinCert->EnumerateCertificates(vDetails, vFilters);
    try {
        for (int i = 0; i < vCerts->Count; i++)
            memoLog->Lines->Add(vCerts->Strings[i]);
    }
    __finally {
        delete vCerts;
    }

    // Same enumeration as certificate objects: pick the one with a given NIF
    TsgcX509CertificateList *vList = vWinCert->EnumerateCertificateList(vFilters);
    try {
        for (int i = 0; i < vList->Count; i++)
            if (vList->Items[i]->NIF == "12345678A") {
                vWinCert->SelectCertificateByThumbprint(vList->Items[i]->Thumbprint);
                break;
            }
    }
    __finally {
        delete vList;
    }
}
__finally {
    delete vWinCert;
}
```

### Finding the Issuer Certificate

Every key provider inherits two `GetIssuerCertificate` overloads from the common key-provider base class. They resolve the CA certificate that issued a leaf certificate and return it DER-encoded, which is what TsgcPAdESSigner puts in its `IssuerCertificate` property and what an OCSP request has to be built against.

| Method | Description |
| --- | --- |
| GetIssuerCertificate: TBytes | Issuer of the certificate this provider currently has selected. |
| GetIssuerCertificate(const aCertDER: TBytes): TBytes | Issuer of any certificate supplied as DER bytes, wherever it came from. This is the overload that makes the cross-provider case work: the signing certificate can live on a smart card while its CA lives in the Windows certificate store. |

This provider searches the **CA** and **ROOT** system stores in both `CurrentUser` and `LocalMachine`, starting with the location it is configured for, so a machine-wide CA does not shadow a per-user one or the other way round. A store that cannot be opened is skipped rather than treated as fatal.

Both overloads return an empty `TBytes` when no issuer can be resolved. A self-signed certificate also returns empty: it has no separate issuer, and is deliberately never returned as its own issuer.

Matching is cryptographic, not name-only. The candidate's signature over the target certificate is verified by default, which correctly distinguishes a CA that has rolled its signing key from an older certificate carrying the same subject name.

```pascal
var
  vWinCert: TsgcWindowsCertStoreProvider;
  vIssuer: TBytes;
begin
  vWinCert := TsgcWindowsCertStoreProvider.Create(nil);
  try
    vWinCert.SelectCertificateBySubject('My Company');

    // Issuer of the certificate this provider has selected
    vIssuer := vWinCert.GetIssuerCertificate;
    if Length(vIssuer) = 0 then
      memoLog.Lines.Add('Issuer not found in the CA / ROOT stores');

    // Issuer of a certificate that lives in another provider, for example
    // the certificate of a smart card
    vIssuer := vWinCert.GetIssuerCertificate(vPKCS11.Certificate.RawData);
    vSigner.IssuerCertificate := vIssuer;
  finally
    vWinCert.Free;
  end;
end;
```

```cpp
TsgcWindowsCertStoreProvider *vWinCert = new TsgcWindowsCertStoreProvider(NULL);
try {
    vWinCert->SelectCertificateBySubject("My Company");

    // Issuer of the certificate this provider has selected
    TBytes vIssuer = vWinCert->GetIssuerCertificate();
    if (vIssuer.Length == 0)
        memoLog->Lines->Add("Issuer not found in the CA / ROOT stores");

    // Issuer of a certificate that lives in another provider, for example
    // the certificate of a smart card
    vIssuer = vWinCert->GetIssuerCertificate(vPKCS11->Certificate->RawData);
    vSigner->IssuerCertificate = vIssuer;
}
__finally {
    delete vWinCert;
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Certificate: TsgcX509Certificate (read-only)` | [TsgcX509Certificate](../types/TsgcX509Certificate.md) | `__property TsgcX509Certificate * Certificate /* read-only */;` | Read-only. The selected certificate. |
| `SkippedCertificates: Integer (read-only)` | `Integer` | `__property int SkippedCertificates /* read-only */;` | Read-only, public rather than published, so it is not streamed into the `.dfm` and does not appear in the Object Inspector. How many entries the last enumeration passed over because they did not parse as a certificate. Reset by every `EnumerateCertificateList` call, and therefore by `EnumerateCertificates` too, which goes through it. See Entries that do not parse. |
| `HashAlgorithm: TsgcHashAlgorithm` | [TsgcHashAlgorithm](../types/TsgcHashAlgorithm.md) | `__property TsgcHashAlgorithm HashAlgorithm;` | Public rather than published, so it is not streamed into the `.dfm` and does not appear in the Object Inspector. Hash algorithm used when signing, with an RSA or an EC key, and the digest half of the algorithm `GetSignatureAlgorithm` reports. The signers set it themselves so that it matches the digest they declare, so only set it when calling `SignData` directly without going through a signer. |
| `StoreName: string` | `string` | `__property UnicodeString StoreName;` | Name of the certificate store to open. |
| `StoreLocation: TsgcCertStoreLocation` | [TsgcCertStoreLocation](../types/TsgcCertStoreLocation.md) | `__property TsgcCertStoreLocation StoreLocation;` | Store location: current user or local machine. |
| `IsLoaded: Boolean (read-only)` | `Boolean` | `__property bool IsLoaded /* read-only */;` | Read-only. True after a certificate has been successfully selected. |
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
procedure SelectCertificateBySubject(const aSubjectFilter: string);
procedure SelectCertificateByThumbprint(const aThumbprint: string);
function EnumerateCertificates: TStringList;
function EnumerateCertificates(aDetails: TsgcCertificateDetails; aFilters: TsgcCertificateFilters = []): TStringList;
function EnumerateCertificateList(aFilters: TsgcCertificateFilters = []): TsgcX509CertificateList;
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
void __fastcall SelectCertificateBySubject(const UnicodeString aSubjectFilter);
void __fastcall SelectCertificateByThumbprint(const UnicodeString aThumbprint);
TStringList * __fastcall EnumerateCertificates();
TStringList * __fastcall EnumerateCertificates(TsgcCertificateDetails aDetails, TsgcCertificateFilters aFilters = []);
TsgcX509CertificateList * __fastcall EnumerateCertificateList(TsgcCertificateFilters aFilters = []);
System::DynamicArray<System::Byte> __fastcall GetIssuerCertificate();
System::DynamicArray<System::Byte> __fastcall GetIssuerCertificate(const System::DynamicArray<System::Byte> aCertDER);
TsgcCertificateChain __fastcall GetCertificateChain();
TsgcCertificateChain __fastcall GetCertificateChain(const System::DynamicArray<System::Byte> aCertDER);
System::DynamicArray<System::Byte> __fastcall SignDigest(const System::DynamicArray<System::Byte> aDigest, TsgcHashAlgorithm aHashAlg);
System::DynamicArray<System::Byte> __fastcall SignDataWithHash(const System::DynamicArray<System::Byte> aData, TsgcHashAlgorithm aHashAlg);
```

| Methods | Description |
| --- | --- |
| `SelectCertificateBySubject` | Selects a certificate whose subject CN contains the given substring. |
| `SelectCertificateByThumbprint` | Selects a certificate by its SHA-1 thumbprint (hex string). |
| `EnumerateCertificates` | Returns the subject name of every certificate in the store, one per line. The caller is responsible for freeing the returned TStringList. |
| `EnumerateCertificateList` | Same enumeration and filtering as above, returned as a list of certificate objects instead of formatted text. The caller is responsible for freeing the returned list, which owns and frees its items. |
| `GetIssuerCertificate` | Returns the DER bytes of the CA certificate that issued the certificate this provider currently has selected, searching the `CA` and `ROOT` system stores. See Finding the Issuer Certificate. |

## Method details

### SelectCertificateBySubject

Selects a certificate whose subject CN contains the given substring.

```pascal
procedure SelectCertificateBySubject(const aSubjectFilter: string);
```

```cpp
void __fastcall SelectCertificateBySubject(const UnicodeString aSubjectFilter);
```

### SelectCertificateByThumbprint

Selects a certificate by its SHA-1 thumbprint (hex string).

```pascal
procedure SelectCertificateByThumbprint(const aThumbprint: string);
```

```cpp
void __fastcall SelectCertificateByThumbprint(const UnicodeString aThumbprint);
```

### EnumerateCertificates

Returns the subject name of every certificate in the store, one per line. The caller is responsible for freeing the returned TStringList.

```pascal
function EnumerateCertificates: TStringList;
function EnumerateCertificates(aDetails: TsgcCertificateDetails; aFilters: TsgcCertificateFilters = []): TStringList;
```

```cpp
TStringList * __fastcall EnumerateCertificates();
TStringList * __fastcall EnumerateCertificates(TsgcCertificateDetails aDetails, TsgcCertificateFilters aFilters = []);
```

### EnumerateCertificateList

Same enumeration and filtering as above, returned as a list of certificate objects instead of formatted text. The caller is responsible for freeing the returned list, which owns and frees its items.

```pascal
function EnumerateCertificateList(aFilters: TsgcCertificateFilters = []): TsgcX509CertificateList;
```

```cpp
TsgcX509CertificateList * __fastcall EnumerateCertificateList(TsgcCertificateFilters aFilters = []);
```

### GetIssuerCertificate

Returns the DER bytes of the CA certificate that issued the certificate this provider currently has selected, searching the `CA` and `ROOT` system stores. See Finding the Issuer Certificate.

```pascal
function GetIssuerCertificate: TBytes;
function GetIssuerCertificate(const aCertDER: TBytes): TBytes;
```

```cpp
System::DynamicArray<System::Byte> __fastcall GetIssuerCertificate();
System::DynamicArray<System::Byte> __fastcall GetIssuerCertificate(const System::DynamicArray<System::Byte> aCertDER);
```

