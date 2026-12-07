# TsgcSAFTPTSigner

unit: sgcSign_DocumentSigner

Add `sgcSign_DocumentSigner` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `KeyProvider: IsgcKeyProvider` | [IsgcKeyProvider](../types/IsgcKeyProvider.md) | `__property _di_IsgcKeyProvider KeyProvider;` |
| `Version: string (read-only)` | `string` | `__property UnicodeString Version /* read-only */;` |

## Methods

Delphi

```pascal
class function BuildStringToSign(const aInvoiceDate, aSystemEntryDate, aInvoiceNo, aGrossTotal, aPreviousHash: string): string;
function SignInvoice(const aInvoiceDate, aSystemEntryDate, aInvoiceNo, aGrossTotal, aPreviousHash: string): string;
class function GetPrintableCharacters(const aSignatureBase64 : string): string;
```

C++Builder

```cpp
static UnicodeString __fastcall BuildStringToSign(const UnicodeString aInvoiceDate, const UnicodeString aSystemEntryDate, const UnicodeString aInvoiceNo, const UnicodeString aGrossTotal, const UnicodeString aPreviousHash);
UnicodeString __fastcall SignInvoice(const UnicodeString aInvoiceDate, const UnicodeString aSystemEntryDate, const UnicodeString aInvoiceNo, const UnicodeString aGrossTotal, const UnicodeString aPreviousHash);
static UnicodeString __fastcall GetPrintableCharacters(const UnicodeString aSignatureBase64);
```

