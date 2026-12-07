# TsgcX509Certificate

kind: class
unit: sgcSign_X509

## Properties

| Delphi | Type |
| --- | --- |
| `RawData: TBytes (read-only)` | `TBytes` |
| `TBSCertificate: TBytes (read-only)` | `TBytes` |
| `SignatureValue: TBytes (read-only)` | `TBytes` |
| `Version: Integer (read-only)` | `Integer` |
| `SerialNumber: string (read-only)` | `string` |
| `Issuer: string (read-only)` | `string` |
| `Subject: string` | `string` |
| `NotBefore: TDateTime (read-only)` | `TDateTime` |
| `NotAfter: TDateTime (read-only)` | `TDateTime` |
| `NotBeforeLocal: TDateTime (read-only)` | `TDateTime` |
| `NotAfterLocal: TDateTime (read-only)` | `TDateTime` |
| `PublicKeyAlgorithm: string (read-only)` | `string` |
| `PublicKeyData: TBytes (read-only)` | `TBytes` |
| `PublicKeyParameters: TBytes (read-only)` | `TBytes` |
| `SignatureAlgorithm: string (read-only)` | `string` |
| `PublicKeyAlgorithmName: string (read-only)` | `string` |
| `SignatureAlgorithmName: string (read-only)` | `string` |
| `KeySize: Integer (read-only)` | `Integer` |
| `SubjectCN: string (read-only)` | `string` |
| `SubjectO: string (read-only)` | `string` |
| `SubjectOU: string (read-only)` | `string` |
| `SubjectC: string (read-only)` | `string` |
| `SubjectSerialNumber: string (read-only)` | `string` |
| `SubjectSurname: string (read-only)` | `string` |
| `SubjectGivenName: string (read-only)` | `string` |
| `SubjectOrganizationIdentifier: string (read-only)` | `string` |
| `SubjectPostalAddress: string (read-only)` | `string` |
| `IssuerCN: string (read-only)` | `string` |
| `IssuerO: string (read-only)` | `string` |
| `IssuerOU: string (read-only)` | `string` |
| `IssuerC: string (read-only)` | `string` |
| `IssuerSerialNumber: string (read-only)` | `string` |
| `IssuerSurname: string (read-only)` | `string` |
| `IssuerGivenName: string (read-only)` | `string` |
| `IssuerOrganizationIdentifier: string (read-only)` | `string` |
| `IssuerPostalAddress: string (read-only)` | `string` |
| `SubjectAttributeCount: Integer (read-only)` | `Integer` |
| `SubjectAttributeOID[aIndex: Integer]: string (read-only)` | `string` |
| `SubjectAttributeValue[aIndex: Integer]: string (read-only)` | `string` |
| `IssuerAttributeCount: Integer (read-only)` | `Integer` |
| `IssuerAttributeOID[aIndex: Integer]: string (read-only)` | `string` |
| `IssuerAttributeValue[aIndex: Integer]: string (read-only)` | `string` |
| `SubjectRFC2253: string (read-only)` | `string` |
| `IssuerRFC2253: string (read-only)` | `string` |
| `IsCA: Boolean (read-only)` | `Boolean` |
| `PathLenConstraint: Integer (read-only)` | `Integer` |
| `UnsupportedCriticalExtension: string (read-only)` | `string` |
| `KeyUsage: Cardinal (read-only)` | `Cardinal` |
| `SubjectKeyIdentifier: string (read-only)` | `string` |
| `AuthorityKeyIdentifier: string (read-only)` | `string` |
| `CAIssuersURL: string (read-only)` | `string` |
| `OCSPURL: string (read-only)` | `string` |
| `SerialNumberColon: string (read-only)` | `string` |
| `SerialNumberDecimal: string (read-only)` | `string` |
| `ThumbprintSHA1: string (read-only)` | `string` |
| `ThumbprintSHA256: string (read-only)` | `string` |
| `ThumbprintMD5: string (read-only)` | `string` |
| `ThumbprintSHA1Colon: string (read-only)` | `string` |
| `ThumbprintSHA256Colon: string (read-only)` | `string` |
| `ThumbprintMD5Colon: string (read-only)` | `string` |
| `SPKISHA256Hex: string (read-only)` | `string` |
| `SPKISHA256HexColon: string (read-only)` | `string` |
| `SPKISHA256Base64: string (read-only)` | `string` |
| `Thumbprint: string (read-only)` | `string` |
| `NIF: string (read-only)` | `string` |
| `HasPrivateKey: Boolean` | `Boolean` |
| `SlotIndex: Integer` | `Integer` |
| `TokenLabel: string` | `string` |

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

