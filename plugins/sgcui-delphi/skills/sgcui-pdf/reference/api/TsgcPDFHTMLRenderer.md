# TsgcPDFHTMLRenderer

unit: sgcPDF_HTML

Add `sgcPDF_HTML` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `LastPageCount: Integer (read-only)` | `Integer` | `__property int LastPageCount /* read-only */;` |
| `PageWidth: Double` | `Double` | `__property double PageWidth;` |
| `PageHeight: Double` | `Double` | `__property double PageHeight;` |
| `Margins: TsgcPDFHTMLMargins` | [TsgcPDFHTMLMargins](../types/TsgcPDFHTMLMargins.md) | `__property TsgcPDFHTMLMargins * Margins;` |
| `DefaultFontName: string` | `string` | `__property UnicodeString DefaultFontName;` |
| `DefaultFontSize: Double` | `Double` | `__property double DefaultFontSize;` |
| `TrueTypeFonts: Boolean` | `Boolean` | `__property bool TrueTypeFonts;` |
| `HeaderText: string` | `string` | `__property UnicodeString HeaderText;` |
| `FooterText: string` | `string` | `__property UnicodeString FooterText;` |
| `MaxPages: Integer` | `Integer` | `__property int MaxPages;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnPageHeader: TsgcPDFHTMLPageEvent` | [TsgcPDFHTMLPageEvent](../types/TsgcPDFHTMLPageEvent.md) | `__property TsgcPDFHTMLPageEvent OnPageHeader;` |
| `OnPageFooter: TsgcPDFHTMLPageEvent` | [TsgcPDFHTMLPageEvent](../types/TsgcPDFHTMLPageEvent.md) | `__property TsgcPDFHTMLPageEvent OnPageFooter;` |

## Methods

Delphi

```pascal
function RenderHTML(const AHTML: string; ADocument: TsgcPDFDocument; const ABasePath: string = ''): Integer;
function RenderHTMLW(const AHTML: TsgcPDFWideString; ADocument: TsgcPDFDocument; const ABasePath: string = ''): Integer;
function RenderHTMLBytes(const AData: TBytes; ADocument: TsgcPDFDocument; const ABasePath: string = ''): Integer;
function RenderHTMLFile(const AFileName: string; ADocument: TsgcPDFDocument): Integer;
procedure HTMLToPDFFile(const AHTML, APDFFileName: string; const ABasePath: string = '');
procedure HTMLFileToPDFFile(const AHTMLFileName, APDFFileName: string);
```

C++Builder

```cpp
int __fastcall RenderHTML(const UnicodeString AHTML, TsgcPDFDocument * ADocument, const UnicodeString ABasePath = '');
int __fastcall RenderHTMLW(const TsgcPDFWideString AHTML, TsgcPDFDocument * ADocument, const UnicodeString ABasePath = '');
int __fastcall RenderHTMLBytes(const System::DynamicArray<System::Byte> AData, TsgcPDFDocument * ADocument, const UnicodeString ABasePath = '');
int __fastcall RenderHTMLFile(const UnicodeString AFileName, TsgcPDFDocument * ADocument);
void __fastcall HTMLToPDFFile(const UnicodeString AHTML, const UnicodeString APDFFileName, const UnicodeString ABasePath = '');
void __fastcall HTMLFileToPDFFile(const UnicodeString AHTMLFileName, const UnicodeString APDFFileName);
```

