# TsgcPDFTextOutliner

unit: sgcPDF_TextOutlines

Add `sgcPDF_TextOutlines` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `ConvertedGlyphs: Integer (read-only)` | `Integer` | `__property int ConvertedGlyphs /* read-only */;` |
| `SubstitutedGlyphs: Integer (read-only)` | `Integer` | `__property int SubstitutedGlyphs /* read-only */;` |
| `SkippedGlyphs: Integer (read-only)` | `Integer` | `__property int SkippedGlyphs /* read-only */;` |
| `RemovedGlyphs: Integer (read-only)` | `Integer` | `__property int RemovedGlyphs /* read-only */;` |
| `RemovedFonts: Integer (read-only)` | `Integer` | `__property int RemovedFonts /* read-only */;` |

## Methods

Delphi

```pascal
procedure Apply(ADocument: TsgcPDFDocument);
procedure Apply(const AInputFile, AOutputFile: string);
procedure ApplyToStream(AInput, AOutput: TStream);
function ApplyToBytes(const AData: TBytes): TBytes;
function GetLog: TStringList;
```

C++Builder

```cpp
void __fastcall Apply(TsgcPDFDocument * ADocument);
void __fastcall Apply(const UnicodeString AInputFile, const UnicodeString AOutputFile);
void __fastcall ApplyToStream(TStream * AInput, TStream * AOutput);
System::DynamicArray<System::Byte> __fastcall ApplyToBytes(const System::DynamicArray<System::Byte> AData);
TStringList * __fastcall GetLog();
```

