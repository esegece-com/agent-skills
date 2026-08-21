# TsgcSAFTPTSigner

unit: sgcSign_DocumentSigner

Add `sgcSign_DocumentSigner` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `KeyProvider: IsgcKeyProvider` | [IsgcKeyProvider](../types/IsgcKeyProvider.md) | `__property IsgcKeyProvider KeyProvider;` |
| `Version: string (read-only)` | `string` | `__property UnicodeString Version /* read-only */;` |

## Methods

Delphi

```pascal
function SignInvoice(const aInvoiceDate, aSystemEntryDate, aInvoiceNo, aGrossTotal, aPreviousHash: string): string;
```

C++Builder

```cpp
UnicodeString __fastcall SignInvoice(const UnicodeString aInvoiceDate, const UnicodeString aSystemEntryDate, const UnicodeString aInvoiceNo, const UnicodeString aGrossTotal, const UnicodeString aPreviousHash);
```

