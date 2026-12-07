# TIdEncoderQuotedPrintable

unit: IdCoderQuotedPrintable

Add `IdCoderQuotedPrintable` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Version: string (read-only)` | `string` | `__property UnicodeString Version /* read-only */;` |

## Methods

Delphi

```pascal
procedure Encode(ASrcStream, ADestStream: TStream; const ABytes: Integer = -1);
class function EncodeString(const AIn: string; AByteEncoding: IIdTextEncoding = nil ; ASrcEncoding: IIdTextEncoding = nil ): string;
class function EncodeBytes(const ABytes: TIdBytes): string;
class function EncodeStream(ASrcStream: TStream; const ABytes: Integer = -1): string;
procedure RemoveFreeNotification(AComponent: TComponent);
```

C++Builder

```cpp
void __fastcall Encode(TStream * ASrcStream, TStream * ADestStream, const int ABytes = -1);
static UnicodeString __fastcall EncodeString(const UnicodeString AIn, _di_IIdTextEncoding AByteEncoding = nil, _di_IIdTextEncoding ASrcEncoding = nil);
static UnicodeString __fastcall EncodeBytes(const TIdBytes ABytes);
static UnicodeString __fastcall EncodeStream(TStream * ASrcStream, const int ABytes = -1);
void __fastcall RemoveFreeNotification(TComponent * AComponent);
```

