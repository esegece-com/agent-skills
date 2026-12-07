# TIdDecoderQuotedPrintable

unit: IdCoderQuotedPrintable

Add `IdCoderQuotedPrintable` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Version: string (read-only)` | `string` | `__property UnicodeString Version /* read-only */;` |

## Methods

Delphi

```pascal
procedure Decode(ASrcStream: TStream; const ABytes: Integer = -1);
procedure DecodeBegin(ADestStream: TStream);
procedure DecodeEnd;
procedure Decode(const AIn: string);
class function DecodeString(const AIn: string; AByteEncoding: IIdTextEncoding = nil; ADestEncoding: IIdTextEncoding = nil): string;
class function DecodeBytes(const AIn: string): TIdBytes;
class procedure DecodeStream(const AIn: string; ADestStream: TStream);
procedure RemoveFreeNotification(AComponent: TComponent);
```

C++Builder

```cpp
void __fastcall Decode(TStream * ASrcStream, const int ABytes = -1);
void __fastcall DecodeBegin(TStream * ADestStream);
void __fastcall DecodeEnd();
void __fastcall Decode(const UnicodeString AIn);
static UnicodeString __fastcall DecodeString(const UnicodeString AIn, _di_IIdTextEncoding AByteEncoding = nil, _di_IIdTextEncoding ADestEncoding = nil);
static TIdBytes __fastcall DecodeBytes(const UnicodeString AIn);
static void __fastcall DecodeStream(const UnicodeString AIn, TStream * ADestStream);
void __fastcall RemoveFreeNotification(TComponent * AComponent);
```

