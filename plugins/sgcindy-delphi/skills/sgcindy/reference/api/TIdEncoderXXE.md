# TIdEncoderXXE

unit: IdCoderXXE

Add `IdCoderXXE` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `CodingTable: TIdBytes (read-only)` | `TIdBytes` | `__property TIdBytes CodingTable /* read-only */;` |
| `FillChar: Char` | `Char` | `__property wchar_t FillChar;` |
| `Version: string (read-only)` | `string` | `__property UnicodeString Version /* read-only */;` |

## Methods

Delphi

```pascal
procedure Encode(ASrcStream, ADestStream: TStream; const ABytes: Integer = -1);
procedure Encode(ASrcStream: TStream; ADestStream: TStream; const ABytes: Integer = -1);
function Encode(const AIn: string; AByteEncoding: IIdTextEncoding = nil; ASrcEncoding: IIdTextEncoding = nil): string;
procedure Encode(const AIn: string; ADestStrings: TStrings; AByteEncoding: IIdTextEncoding = nil; ASrcEncoding: IIdTextEncoding = nil);
procedure Encode(const AIn: string; ADestStream: TStream; AByteEncoding: IIdTextEncoding = nil; ASrcEncoding: IIdTextEncoding = nil);
function Encode(ASrcStream: TStream; const ABytes: Integer = -1): string;
procedure Encode(ASrcStream: TStream; ADestStrings: TStrings; const ABytes: Integer = -1);
class function EncodeString(const AIn: string; AByteEncoding: IIdTextEncoding = nil; ASrcEncoding: IIdTextEncoding = nil): string;
class procedure EncodeString(const AIn: string; ADestStrings: TStrings; AByteEncoding: IIdTextEncoding = nil; ASrcEncoding: IIdTextEncoding = nil);
class procedure EncodeString(const AIn: string; ADestStream: TStream; AByteEncoding: IIdTextEncoding = nil; ASrcEncoding: IIdTextEncoding = nil);
class function EncodeBytes(const ABytes: TIdBytes): string;
class procedure EncodeBytes(const ABytes: TIdBytes; ADestStrings: TStrings);
class procedure EncodeBytes(const ABytes: TIdBytes; ADestStream: TStream);
class function EncodeStream(ASrcStream: TStream; const ABytes: Integer = -1): string;
class procedure EncodeStream(ASrcStream: TStream; ADestStrings: TStrings; const ABytes: Integer = -1);
class procedure EncodeStream(ASrcStream: TStream; ADestStream: TStream; const ABytes: Integer = -1);
procedure RemoveFreeNotification(AComponent: TComponent);
```

C++Builder

```cpp
void __fastcall Encode(TStream * ASrcStream, TStream * ADestStream, const int ABytes = -1);
void __fastcall Encode(TStream * ASrcStream, TStream * ADestStream, const int ABytes = -1);
UnicodeString __fastcall Encode(const UnicodeString AIn, _di_IIdTextEncoding AByteEncoding = nil, _di_IIdTextEncoding ASrcEncoding = nil);
void __fastcall Encode(const UnicodeString AIn, TStrings * ADestStrings, _di_IIdTextEncoding AByteEncoding = nil, _di_IIdTextEncoding ASrcEncoding = nil);
void __fastcall Encode(const UnicodeString AIn, TStream * ADestStream, _di_IIdTextEncoding AByteEncoding = nil, _di_IIdTextEncoding ASrcEncoding = nil);
UnicodeString __fastcall Encode(TStream * ASrcStream, const int ABytes = -1);
void __fastcall Encode(TStream * ASrcStream, TStrings * ADestStrings, const int ABytes = -1);
static UnicodeString __fastcall EncodeString(const UnicodeString AIn, _di_IIdTextEncoding AByteEncoding = nil, _di_IIdTextEncoding ASrcEncoding = nil);
static void __fastcall EncodeString(const UnicodeString AIn, TStrings * ADestStrings, _di_IIdTextEncoding AByteEncoding = nil, _di_IIdTextEncoding ASrcEncoding = nil);
static void __fastcall EncodeString(const UnicodeString AIn, TStream * ADestStream, _di_IIdTextEncoding AByteEncoding = nil, _di_IIdTextEncoding ASrcEncoding = nil);
static UnicodeString __fastcall EncodeBytes(const TIdBytes ABytes);
static void __fastcall EncodeBytes(const TIdBytes ABytes, TStrings * ADestStrings);
static void __fastcall EncodeBytes(const TIdBytes ABytes, TStream * ADestStream);
static UnicodeString __fastcall EncodeStream(TStream * ASrcStream, const int ABytes = -1);
static void __fastcall EncodeStream(TStream * ASrcStream, TStrings * ADestStrings, const int ABytes = -1);
static void __fastcall EncodeStream(TStream * ASrcStream, TStream * ADestStream, const int ABytes = -1);
void __fastcall RemoveFreeNotification(TComponent * AComponent);
```

