# TsgcPDFEditor

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF
host: none (model, shared by every host)
delphi: TsgcPDFEditor (unit sgcPDF_Editor)

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPDF_Editor

High level editing of an existing PDF. The editor wraps a TsgcPDFDocument (property **Document**) and adds one call operations: watermarks, headers, footers, page numbers, merging, page extraction, form filling and flattening.

### Constructors

| Constructor | Description |
| --- | --- |
| Create / Create(AOwner: TComponent) | Creates the editor with its own document. |
| Create(ADocument: TsgcPDFDocument) | Edits an existing TsgcPDFDocument instance. |

### TsgcPDFWatermarkOptions

Record with the fields Text, Font, FontSize, Rotation (degrees), Opacity (0 to 1) and R, G, B.

### Helper Functions

| Function | Description |
| --- | --- |
| sgcPDFMergeFiles(const AInputFiles: array of string; const AOutputFile: string) | Merges several files. |
| sgcPDFExtractPages(const AInputFile, AOutputFile: string; AFromPage, AToPage: Integer) | Extracts a zero based page range. |
| sgcPDFExtractPages(const AInputFile, AOutputFile, ARange: string) | Extracts the pages of a 1 based page range string, such as '1,3,5-9'. |
| sgcPDFGetPageCount(const AFileName: string): Integer | Number of pages of a file. |

### Example

```csharp
static void StampExistingPDF(string AInput, string AOutput)
{
  using (TsgcPDFEditor oEditor = new TsgcPDFEditor())
  {
    oEditor.LoadFromFile(AInput);
    TsgcPDFWatermarkOptions oWatermark = new TsgcPDFWatermarkOptions();
    oWatermark.Text = "CONFIDENTIAL";
    oWatermark.Font = TsgcPDFStandardFont.sfHelveticaBold;
    oWatermark.FontSize = 48;
    oWatermark.Rotation = 45;
    oWatermark.Opacity = 0.3;
    oWatermark.R = 0.5;
    oWatermark.G = 0.5;
    oWatermark.B = 0.5;
    oEditor.AddWatermarkAllPages(oWatermark);
    oEditor.AddHeaderText("Internal report", TsgcPDFStandardFont.sfHelvetica, 9);
    oEditor.AddPageNumbers(TsgcPDFStandardFont.sfHelvetica, 10, "Page %d of %d");
    oEditor.AddText(0, "Reviewed", 450, 60, TsgcPDFStandardFont.sfHelveticaOblique, 11);
    oEditor.SaveToFile(AOutput);
  }
}
```

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcPDFDocument Document { get; }` | `TsgcPDFDocument` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void AddBlankPage()` | `void` | Appends an empty page. |
| `void AddBlankPage(double AWidth, double AHeight)` | `void` | Appends an empty page. |
| `void AddBookmark(string ATitle, int APageIndex)` | `void` | Adds a top level bookmark. AddBookmarkChild adds a nested one. |
| `TsgcPDFBookmarkItem AddBookmarkChild(TsgcPDFBookmarkItem AParent, string ATitle, int APageIndex)` | [TsgcPDFBookmarkItem](../types/TsgcPDFBookmarkItem.md) | |
| `void AddEncryptionRecipient(byte[] ACertificate, TsgcPDFPermissions APermissions)` | `void` | |
| `void AddEncryptionRecipient(string ACertificateFile, TsgcPDFPermissions APermissions)` | `void` | |
| `void AddEncryptionRecipientFromStore(string ACertificateId, TsgcPDFPermissions APermissions, string AStoreName)` | `void` | |
| `void AddFooterText(string AText, TsgcPDFStandardFont AFont, double AFontSize)` | `void` | Text at the top or bottom of every page. |
| `void AddHeaderText(string AText, TsgcPDFStandardFont AFont, double AFontSize)` | `void` | Text at the top or bottom of every page. |
| `void AddHighlightAnnotation(int APageIndex, double[] AQuadPoints)` | `void` | Adds annotations. |
| `void AddImageToPage(int APageIndex, string AImageFile, double X, double Y, double W, double H)` | `void` | Draws an image file on a page. |
| `void AddLine(int APageIndex, double X1, double Y1, double X2, double Y2, double ALineWidth)` | `void` | Draws shapes on a page. |
| `void AddLinkAnnotation(int APageIndex, double ALeft, double ABottom, double ARight, double ATop, int ADestPage)` | `void` | Adds annotations. |
| `void AddPageNumbers(TsgcPDFStandardFont AFont, double AFontSize, string AFormat)` | `void` | Page numbers on every page. AFormat takes two %d: current page and page count. |
| `void AddRectangle(int APageIndex, double X, double Y, double W, double H, double ALineWidth)` | `void` | Draws shapes on a page. |
| `void AddRectangleFill(int APageIndex, double X, double Y, double W, double H, double R, double G, double B)` | `void` | Draws shapes on a page. |
| `void AddText(int APageIndex, string AText, double X, double Y, TsgcPDFStandardFont AFont, double AFontSize)` | `void` | Draws text on a page. |
| `void AddTextAnnotation(int APageIndex, double ALeft, double ABottom, double ARight, double ATop, string AText)` | `void` | Adds annotations. |
| `void AddTextColor(int APageIndex, string AText, double X, double Y, TsgcPDFStandardFont AFont, double AFontSize, double R, double G, double B)` | `void` | Draws text on a page. |
| `void AddTransparentText(int APageIndex, string AText, double X, double Y, TsgcPDFStandardFont AFont, double AFontSize, double AOpacity)` | `void` | Draws semi transparent text. |
| `void AddWatermark(int APageIndex, TsgcPDFWatermarkOptions AOptions)` | `void` | Rotated, semi transparent text on one page. |
| `void AddWatermarkAllPages(TsgcPDFWatermarkOptions AOptions)` | `void` | Same on every page. |
| `void ConvertTextToOutlines()` | `void` | Converts all the text to vector outlines, see Text to Outlines. |
| `void ConvertToPDFA(TsgcPDFALevel ALevel)` | `void` | Saves the output as PDF/A. |
| `void DeletePage(int AIndex)` | `void` | Removes a page. |
| `void ExportFDF(string AFileName, string ASourceFile)` | `void` | |
| `void ExportXFDF(string AFileName, string ASourceFile)` | `void` | |
| `string ExtractAllText()` | `string` | Text extraction. |
| `void ExtractPages(int AFromIndex, int AToIndex, string AOutputFileName)` | `void` | Saves a page range to a new file. |
| `void ExtractPages(string ARange, string AOutputFileName)` | `void` | Saves a page range to a new file. |
| `string ExtractText(int APageIndex)` | `string` | Text extraction. |
| `string ExtractTextUnicode(int APageIndex)` | `string` | Text extraction. |
| `void FillFormField(string AFieldName, string AValue)` | `void` | Sets a form field value. |
| `void FlattenForm()` | `void` | Turns form fields into static page content. |
| `int ImportFDF(string AFileName)` | `int` | |
| `int ImportXFDF(string AFileName)` | `int` | |
| `void LoadFromFile(string AFileName)` | `void` | Loads and saves the document. |
| `void MergeFrom(string AFileName)` | `void` | Appends all pages of another PDF. |
| `void MovePage(int AFromIndex, int AToIndex)` | `void` | |
| `void RotatePage(int AIndex, int ADegrees)` | `void` | Sets the /Rotate of a page, absolute and not added to the current value. ADegrees can be any multiple of 90, such as -90 or 450, and is normalized. Works on loaded pages and on pages created with AddPage or AddBlankPage. |
| `void SaveToFile(string AFileName)` | `void` | Loads and saves the document. |
| `bool SearchText(int APageIndex, string AText)` | `bool` | True when the page contains the text. |
| `void SetCertificateEncryption(TsgcPDFEncryptionMethod AMethod)` | `void` | |
| `void SetEncryption(TsgcPDFEncryptionMethod AMethod, string AUserPassword, string AOwnerPassword)` | `void` | Encrypts the output. |
| `void SetEncryption(TsgcPDFEncryptionMethod AMethod, string AUserPassword, string AOwnerPassword, TsgcPDFPermissions APermissions)` | `void` | Encrypts the output. |
| `void SignDocument(string AOutputFile, string ACertSubjectName, string AReason, string ALocation)` | `void` | Saves and signs with a certificate of the Windows store, found by subject name. |

