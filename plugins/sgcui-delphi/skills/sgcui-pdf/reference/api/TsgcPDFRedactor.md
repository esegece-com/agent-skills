# TsgcPDFRedactor

unit: sgcPDF_Redaction

Add `sgcPDF_Redaction` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `AreaCount: Integer (read-only)` | `Integer` | `__property int AreaCount /* read-only */;` |
| `Options: TsgcPDFRedactionOptions` | [TsgcPDFRedactionOptions](../types/TsgcPDFRedactionOptions.md) | `__property TsgcPDFRedactionOptions Options;` |
| `RemovedGlyphs: Integer (read-only)` | `Integer` | `__property int RemovedGlyphs /* read-only */;` |
| `RedactedImages: Integer (read-only)` | `Integer` | `__property int RedactedImages /* read-only */;` |
| `RemovedImages: Integer (read-only)` | `Integer` | `__property int RemovedImages /* read-only */;` |
| `RemovedPaths: Integer (read-only)` | `Integer` | `__property int RemovedPaths /* read-only */;` |
| `RemovedAnnotations: Integer (read-only)` | `Integer` | `__property int RemovedAnnotations /* read-only */;` |
| `TextMatches: Integer (read-only)` | `Integer` | `__property int TextMatches /* read-only */;` |

## Methods

Delphi

```pascal
procedure AddArea(APageIndex: Integer; const ARect: TsgcPDFRect);
procedure AddQuad(APageIndex: Integer; const AQuad: TsgcPDFRedactionQuad);
procedure AddText(const AText: TsgcPDFWideString; ACaseSensitive: Boolean = False; AWholeWord: Boolean = False; APageIndex: Integer = -1);
procedure Clear;
procedure Apply(ADocument: TsgcPDFDocument);
procedure ApplyToStream(AInput, AOutput: TStream);
function ApplyToBytes(const AData: TBytes): TBytes;
function GetLog: TStringList;
```

C++Builder

```cpp
void __fastcall AddArea(int APageIndex, const TsgcPDFRect &ARect);
void __fastcall AddQuad(int APageIndex, const TsgcPDFRedactionQuad &AQuad);
void __fastcall AddText(const TsgcPDFWideString AText, bool ACaseSensitive = False, bool AWholeWord = False, int APageIndex = -1);
void __fastcall Clear();
void __fastcall Apply(TsgcPDFDocument * ADocument);
void __fastcall ApplyToStream(TStream * AInput, TStream * AOutput);
System::DynamicArray<System::Byte> __fastcall ApplyToBytes(const System::DynamicArray<System::Byte> AData);
TStringList * __fastcall GetLog();
```

