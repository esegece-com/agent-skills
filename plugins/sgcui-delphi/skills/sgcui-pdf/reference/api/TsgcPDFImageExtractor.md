# TsgcPDFImageExtractor

unit: sgcPDF_ImageExtract

Add `sgcPDF_ImageExtract` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Count: Integer (read-only)` | `Integer` | `__property int Count /* read-only */;` |
| `Items[AIndex: Integer]: TsgcPDFImageItem (read-only)` | [TsgcPDFImageItem](../types/TsgcPDFImageItem.md) | `__property TsgcPDFImageItem * Items[AIndex: Integer] /* read-only */;` |
| `Errors: TStringList (read-only)` | `TStringList` | `__property TStringList * Errors /* read-only */;` |
| `Parser: TsgcPDFParser` | [TsgcPDFParser](../types/TsgcPDFParser.md) | `__property TsgcPDFParser * Parser;` |
| `Document: TsgcPDFDocument` | [TsgcPDFDocument](../types/TsgcPDFDocument.md) | `__property TsgcPDFDocument * Document;` |
| `IncludeInline: Boolean` | `Boolean` | `__property bool IncludeInline;` |
| `IncludeAnnotations: Boolean` | `Boolean` | `__property bool IncludeAnnotations;` |
| `IncludeUnused: Boolean` | `Boolean` | `__property bool IncludeUnused;` |
| `UniqueOnly: Boolean` | `Boolean` | `__property bool UniqueOnly;` |
| `IncludeAlpha: Boolean` | `Boolean` | `__property bool IncludeAlpha;` |
| `MaxFormDepth: Integer` | `Integer` | `__property int MaxFormDepth;` |
| `FileNamePattern: string` | `string` | `__property UnicodeString FileNamePattern;` |

## Methods

Delphi

```pascal
procedure Clear;
procedure Scan;
procedure ScanPage(APageIndex: Integer);
function PageCount: Integer;
function GetRawBytes(AIndex: Integer): TBytes;
function GetPixels(AIndex: Integer; out AWidth, AHeight, AChannels: Integer): TBytes;
function CanSaveAsJPEG(AIndex: Integer): Boolean;
function GetJPEGBytes(AIndex: Integer): TBytes;
function GetPNGBytes(AIndex: Integer): TBytes;
function GetBMPBytes(AIndex: Integer): TBytes;
procedure SaveAsPNG(AIndex: Integer; const AFileName: string);
procedure SaveAsJPEG(AIndex: Integer; const AFileName: string);
procedure SaveAsBMP(AIndex: Integer; const AFileName: string);
procedure SaveToFile(AIndex: Integer; const AFileName: string);
procedure SaveToStream(AIndex: Integer; AStream: TStream; AFormat: TsgcPDFImageFormat = pifAuto);
function ExtractAll(const AFolder: string; AFormat: TsgcPDFImageFormat = pifAuto): Integer;
```

C++Builder

```cpp
void __fastcall Clear();
void __fastcall Scan();
void __fastcall ScanPage(int APageIndex);
int __fastcall PageCount();
System::DynamicArray<System::Byte> __fastcall GetRawBytes(int AIndex);
System::DynamicArray<System::Byte> __fastcall GetPixels(int AIndex, int &AWidth, int &AHeight, int &AChannels);
bool __fastcall CanSaveAsJPEG(int AIndex);
System::DynamicArray<System::Byte> __fastcall GetJPEGBytes(int AIndex);
System::DynamicArray<System::Byte> __fastcall GetPNGBytes(int AIndex);
System::DynamicArray<System::Byte> __fastcall GetBMPBytes(int AIndex);
void __fastcall SaveAsPNG(int AIndex, const UnicodeString AFileName);
void __fastcall SaveAsJPEG(int AIndex, const UnicodeString AFileName);
void __fastcall SaveAsBMP(int AIndex, const UnicodeString AFileName);
void __fastcall SaveToFile(int AIndex, const UnicodeString AFileName);
void __fastcall SaveToStream(int AIndex, TStream * AStream, TsgcPDFImageFormat AFormat = pifAuto);
int __fastcall ExtractAll(const UnicodeString AFolder, TsgcPDFImageFormat AFormat = pifAuto);
```

