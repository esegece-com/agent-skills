# TsgcPDFEncryptionHandler

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF

## Properties

| Property | Type |
| --- | --- |
| `bool EncryptMetadata { get; set; }` | `bool` |
| `byte[] EncryptionKey { get; }` | `byte[]` |
| `byte[] FileID { get; set; }` | `byte[]` |
| `TsgcPDFEncryptionMethod Method { get; }` | [TsgcPDFEncryptionMethod](TsgcPDFEncryptionMethod.md) |
| `TsgcPDFPermissions Permissions { get; }` | [TsgcPDFPermissions](TsgcPDFPermissions.md) |
| `int Revision { get; }` | `int` |
| `TsgcPDFSecurityHandler SecurityHandler { get; }` | [TsgcPDFSecurityHandler](TsgcPDFSecurityHandler.md) |
| `string SubFilter { get; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddRecipient(byte[] ACertificate, TsgcPDFPermissions APermissions)` | `void` |
| `void AddRecipientFromFile(string AFileName, TsgcPDFPermissions APermissions)` | `void` |
| `void AddRecipientFromStore(string ACertificateId, TsgcPDFPermissions APermissions, string AStoreName)` | `void` |
| `bool Authenticate(string APassword)` | `bool` |
| `bool AuthenticateCertificate()` | `bool` |
| `void ClearRecipients()` | `void` |
| `TsgcPDFDictionary CreateEncryptDictionary()` | [TsgcPDFDictionary](TsgcPDFDictionary.md) |
| `byte[] DecryptStream(byte[] AData, int AObjNum, int AGenNum)` | `byte[]` |
| `byte[] DecryptString(byte[] AData, int AObjNum, int AGenNum)` | `byte[]` |
| `byte[] EncryptStream(byte[] AData, int AObjNum, int AGenNum)` | `byte[]` |
| `byte[] EncryptString(byte[] AData, int AObjNum, int AGenNum)` | `byte[]` |
| `bool IsOwnerPassword(string APassword)` | `bool` |
| `bool IsUserPassword(string APassword)` | `bool` |
| `void LoadFromEncryptDict(TsgcPDFDictionary ADict, byte[] AFileID)` | `void` |
| `int RecipientCount()` | `int` |
| `void SetDecryptionPFX(byte[] APFX, string APassword)` | `void` |
| `void SetDecryptionPFXFile(string AFileName, string APassword)` | `void` |
| `void SetDecryptionStore(string AStoreName)` | `void` |
| `void SetupCertificateEncryption(TsgcPDFEncryptionMethod AMethod)` | `void` |
| `void SetupEncryption(TsgcPDFEncryptionMethod AMethod, string AUserPassword, string AOwnerPassword, TsgcPDFPermissions APermissions)` | `void` |

