# TsgcPDFEncryptionHandler

kind: class
unit: sgcPDF_Encryption

## Properties

| Delphi | Type |
| --- | --- |
| `SecurityHandler: TsgcPDFSecurityHandler (read-only)` | [TsgcPDFSecurityHandler](./TsgcPDFSecurityHandler.md) |
| `SubFilter: TsgcPDFAnsiString (read-only)` | `TsgcPDFAnsiString` |
| `Method: TsgcPDFEncryptionMethod (read-only)` | [TsgcPDFEncryptionMethod](./TsgcPDFEncryptionMethod.md) |
| `Revision: Integer (read-only)` | `Integer` |
| `Permissions: TsgcPDFPermissions (read-only)` | `TsgcPDFPermissions` |
| `EncryptionKey: TBytes (read-only)` | `TBytes` |
| `FileID: TBytes` | `TBytes` |
| `EncryptMetadata: Boolean` | `Boolean` |

## Methods

```pascal
procedure SetupEncryption(AMethod: TsgcPDFEncryptionMethod; const AUserPassword, AOwnerPassword: TsgcPDFAnsiString; APermissions: TsgcPDFPermissions);
procedure LoadFromEncryptDict(ADict: TsgcPDFDictionary; const AFileID: TBytes);
function Authenticate(const APassword: TsgcPDFAnsiString): Boolean;
function IsUserPassword(const APassword: TsgcPDFAnsiString): Boolean;
function IsOwnerPassword(const APassword: TsgcPDFAnsiString): Boolean;
function DecryptString(const AData: TBytes; AObjNum, AGenNum: Integer): TBytes;
function EncryptString(const AData: TBytes; AObjNum, AGenNum: Integer): TBytes;
function DecryptStream(const AData: TBytes; AObjNum, AGenNum: Integer): TBytes;
function EncryptStream(const AData: TBytes; AObjNum, AGenNum: Integer): TBytes;
function CreateEncryptDictionary: TsgcPDFDictionary;
procedure ClearRecipients;
procedure AddRecipient(const ACertificate: TBytes; APermissions: TsgcPDFPermissions);
procedure AddRecipientFromFile(const AFileName: string; APermissions: TsgcPDFPermissions);
procedure AddRecipientFromStore(const ACertificateId: string; APermissions: TsgcPDFPermissions; const AStoreName: string = 'MY');
function RecipientCount: Integer;
procedure SetupCertificateEncryption(AMethod: TsgcPDFEncryptionMethod);
procedure SetDecryptionPFX(const APFX: TBytes; const APassword: TsgcPDFWideString);
procedure SetDecryptionPFXFile(const AFileName: string; const APassword: TsgcPDFWideString);
procedure SetDecryptionStore(const AStoreName: string = 'MY');
function AuthenticateCertificate: Boolean;
```

