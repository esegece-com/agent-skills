# TsgcPDFHTMLRenderer

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF
host: none (model, shared by every host)
delphi: TsgcPDFHTMLRenderer (unit sgcPDF_HTML)

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `string DefaultFontName { get; set; }` | `string` |
| `double DefaultFontSize { get; set; }` | `double` |
| `string FooterText { get; set; }` | `string` |
| `string HeaderText { get; set; }` | `string` |
| `int LastPageCount { get; }` | `int` |
| `TsgcPDFHTMLMargins Margins { get; set; }` | [TsgcPDFHTMLMargins](../types/TsgcPDFHTMLMargins.md) |
| `int MaxPages { get; set; }` | `int` |
| `TsgcPDFHTMLPageEvent OnPageFooter { get; set; }` | [TsgcPDFHTMLPageEvent](../types/TsgcPDFHTMLPageEvent.md) |
| `TsgcPDFHTMLPageEvent OnPageHeader { get; set; }` | [TsgcPDFHTMLPageEvent](../types/TsgcPDFHTMLPageEvent.md) |
| `double PageHeight { get; set; }` | `double` |
| `double PageWidth { get; set; }` | `double` |
| `bool TrueTypeFonts { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void HTMLFileToPDFFile(string AHTMLFileName, string APDFFileName)` | `void` |
| `void HTMLToPDFFile(string AHTML, string APDFFileName, string ABasePath)` | `void` |
| `int RenderHTML(string AHTML, TsgcPDFDocument ADocument, string ABasePath)` | `int` |
| `int RenderHTMLBytes(byte[] AData, TsgcPDFDocument ADocument, string ABasePath)` | `int` |
| `int RenderHTMLFile(string AFileName, TsgcPDFDocument ADocument)` | `int` |
| `int RenderHTMLW(string AHTML, TsgcPDFDocument ADocument, string ABasePath)` | `int` |

