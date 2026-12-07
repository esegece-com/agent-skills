# TsgcX509Certificate

kind: class
unit: sgcSign_X509

## Overview

**Unit:** sgcSign_X509

X.509v3 certificate parsing and handling. Load certificates from DER, PEM or file, and access all certificate fields including subject, issuer, validity, extensions, and thumbprints. It also computes certificate fingerprints (including the SubjectPublicKeyInfo key pin), the public-key size, certificate policies, and can recognise and cryptographically verify its issuer.

### Distinguished Name Attributes

The named subject and issuer properties above cover the attributes most certificates carry. A distinguished name can hold any attribute, so every attribute found while parsing is also kept in an indexed list, and any of them can be read by its OID. An unfamiliar OID is therefore usable straight away, without waiting for a release that gives it a property of its own. The usual case is an EU qualified company seal: it often carries no `serialNumber`, and the identity of the legal person lives in `organizationIdentifier` (2.5.4.97) instead.

| Property | Type | Description |
| --- | --- | --- |
| SubjectAttributeCount | Integer | Number of attributes in the subject distinguished name |
| SubjectAttributeOID[aIndex] | string | OID of the subject attribute at the given index, in dotted form. An index out of range returns an empty string |
| SubjectAttributeValue[aIndex] | string | Decoded value of the subject attribute at the given index. An index out of range returns an empty string |
| IssuerAttributeCount | Integer | Number of attributes in the issuer distinguished name |
| IssuerAttributeOID[aIndex] | string | OID of the issuer attribute at the given index, in dotted form |
| IssuerAttributeValue[aIndex] | string | Decoded value of the issuer attribute at the given index |

| Method | Description |
| --- | --- |
| GetSubjectAttribute(aOID: string): string | Value of the first subject attribute whose OID is `aOID`, in dotted form such as `2.5.4.97`, or an empty string when the subject carries no such attribute |
| GetIssuerAttribute(aOID: string): string | The same lookup on the issuer distinguished name |

The indexed list preserves the order in which the attributes were encountered and keeps duplicates, so a distinguished name holding two `OU` entries exposes both, while the single value properties such as `SubjectOU` keep only the last one. `postalAddress` (2.5.4.16) is an ASN.1 SEQUENCE rather than a string, and its address lines are returned joined with a comma and a space.

`Subject` and `Issuer` are display forms. They keep the attributes in the order the certificate encodes them, use a friendly attribute name wherever one is known, and separate the pairs with a comma and a space. `SubjectRFC2253` and `IssuerRFC2253` follow RFC 4514 instead: a short name is used only where RFC 4514 defines one, every other attribute is written with its dotted OID, the RDN order is reversed so the common name comes first, the separator is a plain comma, values are escaped, and a value that is not a string, a constructed `postalAddress` for instance, is written as `#` followed by the hexadecimal of its complete DER encoding. Use `SubjectRFC2253` whenever a DN string has to be compared or exchanged with other software, and keep `Subject` for display.

`NIF` wraps the usual case in a single property: it returns `SubjectSerialNumber`, and falls back to `SubjectOrganizationIdentifier` when the certificate carries no `serialNumber` at all. The value comes back as the certificate spells it, prefix included, so `VATPL-7392309841` stays that way; TsgcKSeFCertHelper is what normalizes it into a bare NIP.

### Certificate Enumeration

The `EnumerateCertificateList` calls of TsgcWindowsCertStoreProvider, TsgcPKCS11Provider, TsgcPFXKeyProvider, TsgcAppleKeychainProvider and TsgcAndroidKeyStoreProvider return a `TsgcX509CertificateList`, an owning list of these objects declared in the same unit. Each certificate is parsed once, while it is enumerated, so every property above is available on every item. The four properties below exist for that use and are the only ones a provider fills in rather than reading from the certificate.

| Property | Type | Description |
| --- | --- | --- |
| Thumbprint | string | Same value as `ThumbprintSHA1`, under the name the enumeration uses. This is what `SelectCertificateByThumbprint` takes. |
| HasPrivateKey | Boolean | True when the store, token or file this certificate came from also holds the matching private key. |
| SlotIndex | Integer | Token slot the certificate was read from, in the index space of `TsgcPKCS11Provider.SlotIndex`, so it can be assigned to that property as is. `-1` for every other source. |
| TokenLabel | string | Token label as reported by the driver for a PKCS#11 token, and the alias of the entry for a certificate enumerated by TsgcAndroidKeyStoreProvider. Empty for every other source. |

### Time and Time Zones

All time fields parsed from X.509 ASN.1 (`NotBefore`, `NotAfter`) are stored as **UTC** `TDateTime` values, matching RFC 5280's `UTCTime` and `GeneralizedTime` Z-suffixed forms. Internal comparisons (`IsExpired`, `IsValidAt`) use UTC throughout.

When rendering values to end users, use the `NotBeforeLocal` / `NotAfterLocal` properties, or convert manually with `sgcUTCToLocal` from unit `sgcSign_Time`. Comparing parsed UTC values against `Now` (which is local) is incorrect by the local offset and causes edge-case bugs around DST transitions and at the issuance / expiry boundaries.

### Extension Access

| Method | Description |
| --- | --- |
| GetSubjectAltNameCount: Integer | Number of Subject Alternative Names |
| GetSubjectAltName(aIndex: Integer): string | Get Subject Alternative Name by index |
| GetAIAURLCount: Integer | Number of Authority Info Access URLs |
| GetAIAURL(aIndex: Integer): string | Get AIA URL by index |
| GetCAIssuersURLCount: Integer | Number of AIA caIssuers URLs (accessMethod 1.3.6.1.5.5.7.48.2) |
| GetCAIssuersURL(aIndex: Integer): string | Get AIA caIssuers URL by index (where the issuer certificate can be downloaded) |
| GetOCSPURLCount: Integer | Number of AIA OCSP responder URLs (accessMethod 1.3.6.1.5.5.7.48.1) |
| GetOCSPURL(aIndex: Integer): string | Get AIA OCSP responder URL by index |
| GetCDPURLCount: Integer | Number of CRL Distribution Points |
| GetCDPURL(aIndex: Integer): string | Get CDP URL by index |
| GetExtKeyUsageCount: Integer | Number of Extended Key Usage entries |
| GetExtKeyUsageOID(aIndex: Integer): string | Get Extended Key Usage OID by index |

### Certificate Policies

Access to the Certificate Policies extension (2.5.29.32): the policy OID, the CPS (Certification Practice Statement) URI, and the user notice text.

| Method | Description |
| --- | --- |
| GetCertificatePolicyCount: Integer | Number of certificate policies |
| GetCertificatePolicyOID(aIndex: Integer): string | Get the policy OID for the policy at the given index |
| GetCertificatePolicyCPS(aIndex: Integer): string | Get the CPS URI for the policy at the given index |
| GetCertificatePolicyUserNotice(aIndex: Integer): string | Get the user notice text for the policy at the given index |

### Issuer Recognition

An issuer is recognised by full Issuer-DN matching, Authority Key Identifier / Subject Key Identifier matching, and cryptographic signature verification (RSA PKCS#1 v1.5, RSASSA-PSS and ECDSA), not by a single DN attribute. This avoids the common mistake of treating two certificates with the same Common Name as related when they are not.

| Method | Description |
| --- | --- |
| VerifySignatureBy(aIssuer: TsgcX509Certificate): Boolean | Verifies this certificate's signature under the candidate issuer's public key (pure cryptographic proof, RSA PKCS#1 v1.5, RSASSA-PSS and ECDSA). |
| IsIssuedBy(aIssuer: TsgcX509Certificate; aVerifySignature: Boolean = True): Boolean | True when `aIssuer` issued this certificate (Issuer DN match + AKI/SKI match + optional signature verification). |
| MatchesIssuer(aIssuer: TsgcX509Certificate; aVerifySignature: Boolean = True): Boolean | Alias of `IsIssuedBy`. |
| IsIssuerOf(aSubject: TsgcX509Certificate; aVerifySignature: Boolean = True): Boolean | True when this (CA) certificate issued `aSubject`. |

### Helper Functions

| Function | Description |
| --- | --- |
| sgcX509OIDName(aOID: string): string | Unit-level function that returns a friendly name for a known OID (public-key and signature algorithms, named curves, extensions, and Extended Key Usage purposes), or the OID itself when unknown. |

### Example

```pascal
var
  vCert: TsgcX509Certificate;
begin
  vCert := TsgcX509Certificate.Create;
  try
    vCert.LoadFromFile('certificate.pem');
    memoLog.Lines.Add('Subject: ' + vCert.Subject);
    memoLog.Lines.Add('Issuer: ' + vCert.Issuer);
    memoLog.Lines.Add('Valid: ' + DateToStr(vCert.NotBeforeLocal) + ' to ' + DateToStr(vCert.NotAfterLocal));
    memoLog.Lines.Add('Expired: ' + BoolToStr(vCert.IsExpired, True));
    memoLog.Lines.Add('Thumbprint: ' + vCert.ThumbprintSHA256);
  finally
    vCert.Free;
  end;
end;
```

```cpp
TsgcX509Certificate *vCert = new TsgcX509Certificate();
try {
    vCert->LoadFromFile("certificate.pem");
    memoLog->Lines->Add("Subject: " + vCert->Subject);
    memoLog->Lines->Add("Issuer: " + vCert->Issuer);
    memoLog->Lines->Add("Valid: " + DateToStr(vCert->NotBeforeLocal) + " to " + DateToStr(vCert->NotAfterLocal));
    memoLog->Lines->Add("Expired: " + BoolToStr(vCert->IsExpired, true));
    memoLog->Lines->Add("Thumbprint: " + vCert->ThumbprintSHA256);
}
__finally {
    delete vCert;
}
```

### Example: Issuer Verification and OCSP

Load a certificate and its issuer, confirm the issuer relationship with cryptographic signature verification, then check revocation status via TsgcOCSPClient.

```pascal
var
  vCert, vIssuer: TsgcX509Certificate;
  vOCSP: TsgcOCSPClient;
  vStatus: TsgcVerificationStatus;
begin
  vCert := TsgcX509Certificate.Create;
  vIssuer := TsgcX509Certificate.Create;
  try
    vCert.LoadFromFile('certificate.der');
    vIssuer.LoadFromFile('issuer.der');

    if vCert.MatchesIssuer(vIssuer, True) then
    begin
      memoLog.Lines.Add('Issuer verified.');

      vOCSP := TsgcOCSPClient.Create(nil);
      try
        vStatus := vOCSP.CheckCertificateAuto(vCert.ToDER, vIssuer.ToDER);
        case vStatus of
          vsValid: memoLog.Lines.Add('Certificate is valid');
          vsCertificateRevoked: memoLog.Lines.Add('Certificate is revoked');
        else
          memoLog.Lines.Add('Could not determine status');
        end;
      finally
        vOCSP.Free;
      end;
    end
    else
      memoLog.Lines.Add('Issuer does not match this certificate.');
  finally
    vCert.Free;
    vIssuer.Free;
  end;
end;
```

```cpp
TsgcX509Certificate *vCert = new TsgcX509Certificate();
TsgcX509Certificate *vIssuer = new TsgcX509Certificate();
try {
    vCert->LoadFromFile("certificate.der");
    vIssuer->LoadFromFile("issuer.der");

    if (vCert->MatchesIssuer(vIssuer, true)) {
        memoLog->Lines->Add("Issuer verified.");

        TsgcOCSPClient *vOCSP = new TsgcOCSPClient(NULL);
        try {
            TsgcVerificationStatus vStatus = vOCSP->CheckCertificateAuto(vCert->ToDER(), vIssuer->ToDER());
            switch (vStatus) {
                case vsValid: memoLog->Lines->Add("Certificate is valid"); break;
                case vsCertificateRevoked: memoLog->Lines->Add("Certificate is revoked"); break;
                default: memoLog->Lines->Add("Could not determine status"); break;
            }
        }
        __finally {
            delete vOCSP;
        }
    } else
        memoLog->Lines->Add("Issuer does not match this certificate.");
}
__finally {
    delete vCert;
    delete vIssuer;
}
```

### Example: Company Seal Certificate

A qualified company seal usually carries no `serialNumber`, so its legal person identity is read from `SubjectOrganizationIdentifier`. The loop then prints every attribute of the subject distinguished name, including the ones with no property of their own.

```pascal
var
  vCert: TsgcX509Certificate;
  i: Integer;
begin
  vCert := TsgcX509Certificate.Create;
  try
    vCert.LoadFromFile('seal.cer');
    memoLog.Lines.Add('Organization: ' + vCert.SubjectO);
    memoLog.Lines.Add('Organization Identifier: ' + vCert.SubjectOrganizationIdentifier);
    memoLog.Lines.Add('Address: ' + vCert.SubjectPostalAddress);
    for i := 0 to vCert.SubjectAttributeCount - 1 do
      memoLog.Lines.Add(vCert.SubjectAttributeOID[i] + ' = ' + vCert.SubjectAttributeValue[i]);
  finally
    vCert.Free;
  end;
end;
```

```cpp
TsgcX509Certificate *vCert = new TsgcX509Certificate();
try {
    vCert->LoadFromFile("seal.cer");
    memoLog->Lines->Add("Organization: " + vCert->SubjectO);
    memoLog->Lines->Add("Organization Identifier: " + vCert->SubjectOrganizationIdentifier);
    memoLog->Lines->Add("Address: " + vCert->SubjectPostalAddress);
    for (int i = 0; i < vCert->SubjectAttributeCount; i++)
        memoLog->Lines->Add(vCert->SubjectAttributeOID[i] + " = " + vCert->SubjectAttributeValue[i]);
}
__finally {
    delete vCert;
}
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `RawData: TBytes (read-only)` | `TBytes` |  |
| `TBSCertificate: TBytes (read-only)` | `TBytes` | The raw tbsCertificate (the signed portion), used for cryptographic signature verification |
| `SignatureValue: TBytes (read-only)` | `TBytes` | The certificate signature bytes over the tbsCertificate |
| `Version: Integer (read-only)` | `Integer` | Certificate version (usually 3) |
| `SerialNumber: string (read-only)` | `string` | Serial number in hexadecimal |
| `Issuer: string (read-only)` | `string` | Full issuer distinguished name |
| `Subject: string` | `string` | Full subject distinguished name |
| `NotBefore: TDateTime (read-only)` | `TDateTime` | Certificate validity start time, UTC (per RFC 5280). Use `NotBeforeLocal` for end-user display. |
| `NotAfter: TDateTime (read-only)` | `TDateTime` | Certificate validity end time, UTC (per RFC 5280). Use `NotAfterLocal` for end-user display. |
| `NotBeforeLocal: TDateTime (read-only)` | `TDateTime` | `NotBefore` converted to local time. Use this when rendering to a user. |
| `NotAfterLocal: TDateTime (read-only)` | `TDateTime` | `NotAfter` converted to local time. Use this when rendering to a user. |
| `PublicKeyAlgorithm: string (read-only)` | `string` | Public key algorithm OID |
| `PublicKeyData: TBytes (read-only)` | `TBytes` |  |
| `PublicKeyParameters: TBytes (read-only)` | `TBytes` |  |
| `SignatureAlgorithm: string (read-only)` | `string` | Signature algorithm OID |
| `PublicKeyAlgorithmName: string (read-only)` | `string` | Friendly public key algorithm name (e.g. id-ecPublicKey), derived from the OID |
| `SignatureAlgorithmName: string (read-only)` | `string` | Friendly signature algorithm name (e.g. ecdsa-with-SHA384), derived from the OID |
| `KeySize: Integer (read-only)` | `Integer` | Public key size in bits (RSA modulus length or EC curve size) |
| `SubjectCN: string (read-only)` | `string` | Common Name |
| `SubjectO: string (read-only)` | `string` | Organization |
| `SubjectOU: string (read-only)` | `string` | Organizational Unit |
| `SubjectC: string (read-only)` | `string` | Country |
| `SubjectSerialNumber: string (read-only)` | `string` | Subject serial number (NIF/CIF) |
| `SubjectSurname: string (read-only)` | `string` | Subject surname, attribute 2.5.4.4 of a natural person |
| `SubjectGivenName: string (read-only)` | `string` | Subject given name, attribute 2.5.4.42 of a natural person |
| `SubjectOrganizationIdentifier: string (read-only)` | `string` | Subject organizationIdentifier (2.5.4.97), where an EU qualified certificate carries the identity of a legal person, for example `VATPL-7392309841` |
| `SubjectPostalAddress: string (read-only)` | `string` | Subject postalAddress (2.5.4.16). The attribute is an ASN.1 SEQUENCE, and its address lines are returned joined with a comma and a space |
| `IssuerCN: string (read-only)` | `string` | Issuer Common Name |
| `IssuerO: string (read-only)` | `string` | Issuer Organization |
| `IssuerOU: string (read-only)` | `string` | Issuer Organizational Unit |
| `IssuerC: string (read-only)` | `string` | Issuer Country |
| `IssuerSerialNumber: string (read-only)` | `string` | Issuer serialNumber attribute |
| `IssuerSurname: string (read-only)` | `string` | Issuer surname (2.5.4.4) |
| `IssuerGivenName: string (read-only)` | `string` | Issuer given name (2.5.4.42) |
| `IssuerOrganizationIdentifier: string (read-only)` | `string` | Issuer organizationIdentifier (2.5.4.97) |
| `IssuerPostalAddress: string (read-only)` | `string` | Issuer postalAddress (2.5.4.16), address lines joined with a comma and a space |
| `SubjectAttributeCount: Integer (read-only)` | `Integer` | Number of attributes in the subject distinguished name |
| `SubjectAttributeOID[aIndex: Integer]: string (read-only)` | `string` | OID of the subject attribute at the given index, in dotted form. An index out of range returns an empty string |
| `SubjectAttributeValue[aIndex: Integer]: string (read-only)` | `string` | Decoded value of the subject attribute at the given index. An index out of range returns an empty string |
| `IssuerAttributeCount: Integer (read-only)` | `Integer` | Number of attributes in the issuer distinguished name |
| `IssuerAttributeOID[aIndex: Integer]: string (read-only)` | `string` | OID of the issuer attribute at the given index, in dotted form |
| `IssuerAttributeValue[aIndex: Integer]: string (read-only)` | `string` | Decoded value of the issuer attribute at the given index |
| `SubjectRFC2253: string (read-only)` | `string` | Subject distinguished name in RFC 4514 (LDAP) form. This is the form to use when a DN has to be compared or exchanged with other software |
| `IssuerRFC2253: string (read-only)` | `string` | Issuer distinguished name in the same RFC 4514 form |
| `IsCA: Boolean (read-only)` | `Boolean` | Is Certificate Authority |
| `PathLenConstraint: Integer (read-only)` | `Integer` |  |
| `UnsupportedCriticalExtension: string (read-only)` | `string` |  |
| `KeyUsage: Cardinal (read-only)` | `Cardinal` | Key usage flags |
| `SubjectKeyIdentifier: string (read-only)` | `string` | Subject Key Identifier (hex), extension 2.5.29.14 |
| `AuthorityKeyIdentifier: string (read-only)` | `string` | Authority Key Identifier (hex), extension 2.5.29.35 |
| `CAIssuersURL: string (read-only)` | `string` | First AIA caIssuers URL (where the issuer certificate can be downloaded), or empty |
| `OCSPURL: string (read-only)` | `string` | First AIA OCSP responder URL, or empty |
| `SerialNumberColon: string (read-only)` | `string` | Serial number as colon-separated hex (01:EE:5F...) |
| `SerialNumberDecimal: string (read-only)` | `string` | Serial number as a decimal integer string |
| `ThumbprintSHA1: string (read-only)` | `string` | SHA-1 thumbprint |
| `ThumbprintSHA256: string (read-only)` | `string` | SHA-256 thumbprint |
| `ThumbprintMD5: string (read-only)` | `string` | MD5 thumbprint |
| `ThumbprintSHA1Colon: string (read-only)` | `string` | SHA-1 thumbprint as colon-separated hex |
| `ThumbprintSHA256Colon: string (read-only)` | `string` | SHA-256 thumbprint as colon-separated hex |
| `ThumbprintMD5Colon: string (read-only)` | `string` | MD5 thumbprint as colon-separated hex |
| `SPKISHA256Hex: string (read-only)` | `string` | SHA-256 of the SubjectPublicKeyInfo (the HPKP-style key pin), in hex |
| `SPKISHA256HexColon: string (read-only)` | `string` | The same SPKI SHA-256 pin as colon-separated hex |
| `SPKISHA256Base64: string (read-only)` | `string` | The same SPKI SHA-256 pin, base64-encoded |
| `Thumbprint: string (read-only)` | `string` | Same value as `ThumbprintSHA1`, under the name the enumeration uses. This is what `SelectCertificateByThumbprint` takes. |
| `NIF: string (read-only)` | `string` |  |
| `HasPrivateKey: Boolean` | `Boolean` | True when the store, token or file this certificate came from also holds the matching private key. |
| `SlotIndex: Integer` | `Integer` | Token slot the certificate was read from, in the index space of `TsgcPKCS11Provider.SlotIndex`, so it can be assigned to that property as is. `-1` for every other source. |
| `TokenLabel: string` | `string` | Token label as reported by the driver for a PKCS#11 token, and the alias of the entry for a certificate enumerated by TsgcAndroidKeyStoreProvider. Empty for every other source. |

## Methods

```pascal
procedure LoadFromDER(const aData: TBytes);
procedure LoadFromPEM(const aPEM: string);
procedure LoadFromFile(const aFileName: string);
procedure LoadFromP12(const aFileName: string; const aPassword: string);
procedure LoadFromP12Bytes(const aData: TBytes; const aPassword: string);
procedure SaveToP12(const aFileName: string; const aPassword: string);
function SaveToP12Bytes(const aPassword: string): TBytes;
function GetP12ChainCount: Integer;
function GetP12ChainCertificate(aIndex: Integer): TBytes;
function ToDER: TBytes;
function ToPEM: string;
function GetDigest(aAlgorithm: TsgcHashAlgorithm): TBytes;
function GetIssuerSerial: string;
function IsExpired: Boolean;
function IsValidAt(aDate: TDateTime): Boolean;
function IsSelfSigned: Boolean;
function GetSubjectAltNameCount: Integer;
function GetSubjectAltName(aIndex: Integer): string;
function GetAIAURLCount: Integer;
function GetAIAURL(aIndex: Integer): string;
function GetCAIssuersURLCount: Integer;
function GetCAIssuersURL(aIndex: Integer): string;
function GetOCSPURLCount: Integer;
function GetOCSPURL(aIndex: Integer): string;
function VerifySignatureBy(const aIssuer: TsgcX509Certificate): Boolean;
function IsIssuedBy(const aIssuer: TsgcX509Certificate; aVerifySignature: Boolean = True): Boolean;
function IsIssuerOf(const aSubject: TsgcX509Certificate; aVerifySignature: Boolean = True): Boolean;
function MatchesIssuer(const aIssuer: TsgcX509Certificate; aVerifySignature: Boolean = True): Boolean;
function GetCDPURLCount: Integer;
function GetCDPURL(aIndex: Integer): string;
function GetExtKeyUsageCount: Integer;
function GetExtKeyUsageOID(aIndex: Integer): string;
function GetCertificatePolicyCount: Integer;
function GetCertificatePolicyOID(aIndex: Integer): string;
function GetCertificatePolicyCPS(aIndex: Integer): string;
function GetCertificatePolicyUserNotice(aIndex: Integer): string;
function GetSubjectAttribute(const aOID: string): string;
function GetIssuerAttribute(const aOID: string): string;
function HasKeyUsageDigitalSignature: Boolean;
function HasKeyUsageNonRepudiation: Boolean;
```

| Methods | Description |
| --- | --- |
| `LoadFromDER` | Load from DER-encoded bytes |
| `LoadFromPEM` | Load from PEM-encoded string |
| `LoadFromFile` | Load from file (auto-detects DER or PEM) |
| `ToDER` | Export to DER-encoded bytes |
| `ToPEM` | Export to PEM-encoded string |
| `IsExpired` | Compares `NotAfter` (UTC) against the system's UTC clock. |
| `IsValidAt` | Returns True when `aDate` (UTC) lies within `[NotBefore, NotAfter]`. Pass `sgcUTCNow` for the current moment. |
| `IsSelfSigned` | Check if the certificate is self-signed |
| `GetSubjectAltNameCount` | Number of Subject Alternative Names |
| `GetSubjectAltName` | Get Subject Alternative Name by index |
| `GetAIAURLCount` | Number of Authority Info Access URLs |
| `GetAIAURL` | Get AIA URL by index |
| `GetCAIssuersURLCount` | Number of AIA caIssuers URLs (accessMethod 1.3.6.1.5.5.7.48.2) |
| `GetCAIssuersURL` | Get AIA caIssuers URL by index (where the issuer certificate can be downloaded) |
| `GetOCSPURLCount` | Number of AIA OCSP responder URLs (accessMethod 1.3.6.1.5.5.7.48.1) |
| `GetOCSPURL` | Get AIA OCSP responder URL by index |
| `VerifySignatureBy` | Verifies this certificate's signature under the candidate issuer's public key (pure cryptographic proof, RSA PKCS#1 v1.5, RSASSA-PSS and ECDSA). |
| `IsIssuedBy` | True when `aIssuer` issued this certificate (Issuer DN match + AKI/SKI match + optional signature verification). |
| `IsIssuerOf` | True when this (CA) certificate issued `aSubject`. |
| `MatchesIssuer` | Alias of `IsIssuedBy`. |
| `GetCDPURLCount` | Number of CRL Distribution Points |
| `GetCDPURL` | Get CDP URL by index |
| `GetExtKeyUsageCount` | Number of Extended Key Usage entries |
| `GetExtKeyUsageOID` | Get Extended Key Usage OID by index |
| `GetCertificatePolicyCount` | Number of certificate policies |
| `GetCertificatePolicyOID` | Get the policy OID for the policy at the given index |
| `GetCertificatePolicyCPS` | Get the CPS URI for the policy at the given index |
| `GetCertificatePolicyUserNotice` | Get the user notice text for the policy at the given index |
| `GetSubjectAttribute` | Value of the first subject attribute whose OID is `aOID`, in dotted form such as `2.5.4.97`, or an empty string when the subject carries no such attribute |
| `GetIssuerAttribute` | The same lookup on the issuer distinguished name |

## Method details

### LoadFromDER

Load from DER-encoded bytes

```pascal
procedure LoadFromDER(const aData: TBytes);
```

```cpp
void __fastcall LoadFromDER(const System::DynamicArray<System::Byte> aData);
```

### LoadFromPEM

Load from PEM-encoded string

```pascal
procedure LoadFromPEM(const aPEM: string);
```

```cpp
void __fastcall LoadFromPEM(const UnicodeString aPEM);
```

### LoadFromFile

Load from file (auto-detects DER or PEM)

```pascal
procedure LoadFromFile(const aFileName: string);
```

```cpp
void __fastcall LoadFromFile(const UnicodeString aFileName);
```

### ToDER

Export to DER-encoded bytes

```pascal
function ToDER: TBytes;
```

```cpp
System::DynamicArray<System::Byte> __fastcall ToDER();
```

### ToPEM

Export to PEM-encoded string

```pascal
function ToPEM: string;
```

```cpp
UnicodeString __fastcall ToPEM();
```

### IsExpired

Compares `NotAfter` (UTC) against the system's UTC clock.

```pascal
function IsExpired: Boolean;
```

```cpp
bool __fastcall IsExpired();
```

### IsValidAt

Returns True when `aDate` (UTC) lies within `[NotBefore, NotAfter]`. Pass `sgcUTCNow` for the current moment.

```pascal
function IsValidAt(aDate: TDateTime): Boolean;
```

```cpp
bool __fastcall IsValidAt(System::TDateTime aDate);
```

### IsSelfSigned

Check if the certificate is self-signed

```pascal
function IsSelfSigned: Boolean;
```

```cpp
bool __fastcall IsSelfSigned();
```

### GetSubjectAltNameCount

Number of Subject Alternative Names

```pascal
function GetSubjectAltNameCount: Integer;
```

```cpp
int __fastcall GetSubjectAltNameCount();
```

### GetSubjectAltName

Get Subject Alternative Name by index

```pascal
function GetSubjectAltName(aIndex: Integer): string;
```

```cpp
UnicodeString __fastcall GetSubjectAltName(int aIndex);
```

### GetAIAURLCount

Number of Authority Info Access URLs

```pascal
function GetAIAURLCount: Integer;
```

```cpp
int __fastcall GetAIAURLCount();
```

### GetAIAURL

Get AIA URL by index

```pascal
function GetAIAURL(aIndex: Integer): string;
```

```cpp
UnicodeString __fastcall GetAIAURL(int aIndex);
```

### GetCAIssuersURLCount

Number of AIA caIssuers URLs (accessMethod 1.3.6.1.5.5.7.48.2)

```pascal
function GetCAIssuersURLCount: Integer;
```

```cpp
int __fastcall GetCAIssuersURLCount();
```

### GetCAIssuersURL

Get AIA caIssuers URL by index (where the issuer certificate can be downloaded)

```pascal
function GetCAIssuersURL(aIndex: Integer): string;
```

```cpp
UnicodeString __fastcall GetCAIssuersURL(int aIndex);
```

### GetOCSPURLCount

Number of AIA OCSP responder URLs (accessMethod 1.3.6.1.5.5.7.48.1)

```pascal
function GetOCSPURLCount: Integer;
```

```cpp
int __fastcall GetOCSPURLCount();
```

### GetOCSPURL

Get AIA OCSP responder URL by index

```pascal
function GetOCSPURL(aIndex: Integer): string;
```

```cpp
UnicodeString __fastcall GetOCSPURL(int aIndex);
```

### VerifySignatureBy

Verifies this certificate's signature under the candidate issuer's public key (pure cryptographic proof, RSA PKCS#1 v1.5, RSASSA-PSS and ECDSA).

```pascal
function VerifySignatureBy(const aIssuer: TsgcX509Certificate): Boolean;
```

```cpp
bool __fastcall VerifySignatureBy(TsgcX509Certificate * const aIssuer);
```

### IsIssuedBy

True when `aIssuer` issued this certificate (Issuer DN match + AKI/SKI match + optional signature verification).

```pascal
function IsIssuedBy(const aIssuer: TsgcX509Certificate; aVerifySignature: Boolean = True): Boolean;
```

```cpp
bool __fastcall IsIssuedBy(TsgcX509Certificate * const aIssuer, bool aVerifySignature = True);
```

### IsIssuerOf

True when this (CA) certificate issued `aSubject`.

```pascal
function IsIssuerOf(const aSubject: TsgcX509Certificate; aVerifySignature: Boolean = True): Boolean;
```

```cpp
bool __fastcall IsIssuerOf(TsgcX509Certificate * const aSubject, bool aVerifySignature = True);
```

### MatchesIssuer

Alias of `IsIssuedBy`.

```pascal
function MatchesIssuer(const aIssuer: TsgcX509Certificate; aVerifySignature: Boolean = True): Boolean;
```

```cpp
bool __fastcall MatchesIssuer(TsgcX509Certificate * const aIssuer, bool aVerifySignature = True);
```

### GetCDPURLCount

Number of CRL Distribution Points

```pascal
function GetCDPURLCount: Integer;
```

```cpp
int __fastcall GetCDPURLCount();
```

### GetCDPURL

Get CDP URL by index

```pascal
function GetCDPURL(aIndex: Integer): string;
```

```cpp
UnicodeString __fastcall GetCDPURL(int aIndex);
```

### GetExtKeyUsageCount

Number of Extended Key Usage entries

```pascal
function GetExtKeyUsageCount: Integer;
```

```cpp
int __fastcall GetExtKeyUsageCount();
```

### GetExtKeyUsageOID

Get Extended Key Usage OID by index

```pascal
function GetExtKeyUsageOID(aIndex: Integer): string;
```

```cpp
UnicodeString __fastcall GetExtKeyUsageOID(int aIndex);
```

### GetCertificatePolicyCount

Number of certificate policies

```pascal
function GetCertificatePolicyCount: Integer;
```

```cpp
int __fastcall GetCertificatePolicyCount();
```

### GetCertificatePolicyOID

Get the policy OID for the policy at the given index

```pascal
function GetCertificatePolicyOID(aIndex: Integer): string;
```

```cpp
UnicodeString __fastcall GetCertificatePolicyOID(int aIndex);
```

### GetCertificatePolicyCPS

Get the CPS URI for the policy at the given index

```pascal
function GetCertificatePolicyCPS(aIndex: Integer): string;
```

```cpp
UnicodeString __fastcall GetCertificatePolicyCPS(int aIndex);
```

### GetCertificatePolicyUserNotice

Get the user notice text for the policy at the given index

```pascal
function GetCertificatePolicyUserNotice(aIndex: Integer): string;
```

```cpp
UnicodeString __fastcall GetCertificatePolicyUserNotice(int aIndex);
```

### GetSubjectAttribute

Value of the first subject attribute whose OID is `aOID`, in dotted form such as `2.5.4.97`, or an empty string when the subject carries no such attribute

```pascal
function GetSubjectAttribute(const aOID: string): string;
```

```cpp
UnicodeString __fastcall GetSubjectAttribute(const UnicodeString aOID);
```

### GetIssuerAttribute

The same lookup on the issuer distinguished name

```pascal
function GetIssuerAttribute(const aOID: string): string;
```

```cpp
UnicodeString __fastcall GetIssuerAttribute(const UnicodeString aOID);
```

