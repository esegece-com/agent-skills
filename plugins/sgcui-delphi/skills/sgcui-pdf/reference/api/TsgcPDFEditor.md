# TsgcPDFEditor

unit: sgcPDF_Editor

Add `sgcPDF_Editor` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

**Events**

TsgcPDFEditor has no events.

### Example

```pascal
procedure StampExistingPDF(const AInput, AOutput: string);
var
  oEditor: TsgcPDFEditor;
  oWatermark: TsgcPDFWatermarkOptions;
begin
  oEditor := TsgcPDFEditor.Create;
  try
    oEditor.LoadFromFile(AInput);
    oWatermark.Text := 'CONFIDENTIAL';
    oWatermark.Font := sfHelveticaBold;
    oWatermark.FontSize := 48;
    oWatermark.Rotation := 45;
    oWatermark.Opacity := 0.3;
    oWatermark.R := 0.5;
    oWatermark.G := 0.5;
    oWatermark.B := 0.5;
    oEditor.AddWatermarkAllPages(oWatermark);
    oEditor.AddHeaderText('Internal report', sfHelvetica, 9);
    oEditor.AddPageNumbers(sfHelvetica, 10, 'Page %d of %d');
    oEditor.AddText(0, 'Reviewed', 450, 60, sfHelveticaOblique, 11);
    oEditor.SaveToFile(AOutput);
  finally
    oEditor.Free;
  end;
end;
```

```cpp
void StampExistingPDF(const String AInput, const String AOutput)
{
  TsgcPDFEditor *oEditor = new TsgcPDFEditor();
  try
  {
    oEditor->LoadFromFile(AInput);
    TsgcPDFWatermarkOptions oWatermark;
    oWatermark.Text = "CONFIDENTIAL";
    oWatermark.Font = sfHelveticaBold;
    oWatermark.FontSize = 48;
    oWatermark.Rotation = 45;
    oWatermark.Opacity = 0.3;
    oWatermark.R = 0.5;
    oWatermark.G = 0.5;
    oWatermark.B = 0.5;
    oEditor->AddWatermarkAllPages(oWatermark);
    oEditor->AddHeaderText("Internal report", sfHelvetica, 9);
    oEditor->AddPageNumbers(sfHelvetica, 10, "Page %d of %d");
    oEditor->AddText(0, "Reviewed", 450, 60, sfHelveticaOblique, 11);
    oEditor->SaveToFile(AOutput);
  }
  __finally
  {
    delete oEditor;
  }
}
```

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Document: TsgcPDFDocument (read-only)` | [TsgcPDFDocument](../types/TsgcPDFDocument.md) | `__property TsgcPDFDocument * Document /* read-only */;` |

## Methods

Delphi

```pascal
procedure LoadFromFile(const AFileName: string);
procedure SaveToFile(const AFileName: string);
procedure AddBlankPage;
procedure AddBlankPage(AWidth, AHeight: Double);
procedure DeletePage(AIndex: Integer);
procedure MovePage(AFromIndex, AToIndex: Integer);
procedure RotatePage(AIndex: Integer; ADegrees: Integer);
procedure AddText(APageIndex: Integer; const AText: TsgcPDFAnsiString; X, Y: Double; AFont: TsgcPDFStandardFont; AFontSize: Double);
procedure AddTextColor(APageIndex: Integer; const AText: TsgcPDFAnsiString; X, Y: Double; AFont: TsgcPDFStandardFont; AFontSize: Double; R, G, B: Double);
procedure AddWatermark(APageIndex: Integer; const AOptions: TsgcPDFWatermarkOptions);
procedure AddWatermarkAllPages(const AOptions: TsgcPDFWatermarkOptions);
procedure AddLine(APageIndex: Integer; X1, Y1, X2, Y2: Double; ALineWidth: Double);
procedure AddRectangle(APageIndex: Integer; X, Y, W, H: Double; ALineWidth: Double);
procedure AddRectangleFill(APageIndex: Integer; X, Y, W, H: Double; R, G, B: Double);
procedure MergeFrom(const AFileName: string);
procedure ExtractPages(AFromIndex, AToIndex: Integer; const AOutputFileName: string);
procedure ExtractPages(const ARange: string; const AOutputFileName: string);
function ExtractText(APageIndex: Integer): TsgcPDFAnsiString;
function ExtractAllText: TsgcPDFAnsiString;
procedure AddHeaderText(const AText: TsgcPDFAnsiString; AFont: TsgcPDFStandardFont; AFontSize: Double);
procedure AddFooterText(const AText: TsgcPDFAnsiString; AFont: TsgcPDFStandardFont; AFontSize: Double);
procedure AddPageNumbers(AFont: TsgcPDFStandardFont; AFontSize: Double; const AFormat: TsgcPDFAnsiString);
procedure AddTextAnnotation(APageIndex: Integer; ALeft, ABottom, ARight, ATop: Double; const AText: TsgcPDFWideString);
procedure AddLinkAnnotation(APageIndex: Integer; ALeft, ABottom, ARight, ATop: Double; ADestPage: Integer);
procedure AddHighlightAnnotation(APageIndex: Integer; const AQuadPoints: array of Double);
procedure AddBookmark(const ATitle: TsgcPDFWideString; APageIndex: Integer);
function AddBookmarkChild(AParent: TsgcPDFBookmarkItem; const ATitle: TsgcPDFWideString; APageIndex: Integer): TsgcPDFBookmarkItem;
procedure AddImageToPage(APageIndex: Integer; const AImageFile: string; X, Y, W, H: Double);
procedure SetEncryption(AMethod: TsgcPDFEncryptionMethod; const AUserPassword, AOwnerPassword: TsgcPDFAnsiString);
procedure SetEncryption(AMethod: TsgcPDFEncryptionMethod; const AUserPassword, AOwnerPassword: TsgcPDFAnsiString; APermissions: TsgcPDFPermissions);
procedure AddEncryptionRecipient(const ACertificate: TBytes; APermissions: TsgcPDFPermissions);
procedure AddEncryptionRecipient(const ACertificateFile: string; APermissions: TsgcPDFPermissions);
procedure AddEncryptionRecipientFromStore(const ACertificateId: string; APermissions: TsgcPDFPermissions; const AStoreName: string = 'MY');
procedure SetCertificateEncryption(AMethod: TsgcPDFEncryptionMethod);
procedure ConvertToPDFA(ALevel: TsgcPDFALevel);
procedure FillFormField(const AFieldName: TsgcPDFAnsiString; const AValue: TsgcPDFWideString);
procedure FlattenForm;
procedure ConvertTextToOutlines;
procedure ExportFDF(const AFileName: string; const ASourceFile: string = '');
function ImportFDF(const AFileName: string): Integer;
procedure ExportXFDF(const AFileName: string; const ASourceFile: string = '');
function ImportXFDF(const AFileName: string): Integer;
function ExtractTextUnicode(APageIndex: Integer): TsgcPDFWideString;
function SearchText(APageIndex: Integer; const AText: TsgcPDFWideString): Boolean;
procedure AddTransparentText(APageIndex: Integer; const AText: TsgcPDFAnsiString; X, Y: Double; AFont: TsgcPDFStandardFont; AFontSize: Double; AOpacity: Double);
procedure SignDocument(const AOutputFile: string; const ACertSubjectName: TsgcPDFWideString; const AReason, ALocation: TsgcPDFWideString);
```

C++Builder

```cpp
void __fastcall LoadFromFile(const UnicodeString AFileName);
void __fastcall SaveToFile(const UnicodeString AFileName);
void __fastcall AddBlankPage();
void __fastcall AddBlankPage(double AWidth, double AHeight);
void __fastcall DeletePage(int AIndex);
void __fastcall MovePage(int AFromIndex, int AToIndex);
void __fastcall RotatePage(int AIndex, int ADegrees);
void __fastcall AddText(int APageIndex, const TsgcPDFAnsiString AText, double X, double Y, TsgcPDFStandardFont AFont, double AFontSize);
void __fastcall AddTextColor(int APageIndex, const TsgcPDFAnsiString AText, double X, double Y, TsgcPDFStandardFont AFont, double AFontSize, double R, double G, double B);
void __fastcall AddWatermark(int APageIndex, const TsgcPDFWatermarkOptions &AOptions);
void __fastcall AddWatermarkAllPages(const TsgcPDFWatermarkOptions &AOptions);
void __fastcall AddLine(int APageIndex, double X1, double Y1, double X2, double Y2, double ALineWidth);
void __fastcall AddRectangle(int APageIndex, double X, double Y, double W, double H, double ALineWidth);
void __fastcall AddRectangleFill(int APageIndex, double X, double Y, double W, double H, double R, double G, double B);
void __fastcall MergeFrom(const UnicodeString AFileName);
void __fastcall ExtractPages(int AFromIndex, int AToIndex, const UnicodeString AOutputFileName);
void __fastcall ExtractPages(const UnicodeString ARange, const UnicodeString AOutputFileName);
TsgcPDFAnsiString __fastcall ExtractText(int APageIndex);
TsgcPDFAnsiString __fastcall ExtractAllText();
void __fastcall AddHeaderText(const TsgcPDFAnsiString AText, TsgcPDFStandardFont AFont, double AFontSize);
void __fastcall AddFooterText(const TsgcPDFAnsiString AText, TsgcPDFStandardFont AFont, double AFontSize);
void __fastcall AddPageNumbers(TsgcPDFStandardFont AFont, double AFontSize, const TsgcPDFAnsiString AFormat);
void __fastcall AddTextAnnotation(int APageIndex, double ALeft, double ABottom, double ARight, double ATop, const TsgcPDFWideString AText);
void __fastcall AddLinkAnnotation(int APageIndex, double ALeft, double ABottom, double ARight, double ATop, int ADestPage);
void __fastcall AddHighlightAnnotation(int APageIndex, const double *AQuadPoints, const NativeInt AQuadPoints_High);
void __fastcall AddBookmark(const TsgcPDFWideString ATitle, int APageIndex);
TsgcPDFBookmarkItem * __fastcall AddBookmarkChild(TsgcPDFBookmarkItem * AParent, const TsgcPDFWideString ATitle, int APageIndex);
void __fastcall AddImageToPage(int APageIndex, const UnicodeString AImageFile, double X, double Y, double W, double H);
void __fastcall SetEncryption(TsgcPDFEncryptionMethod AMethod, const TsgcPDFAnsiString AUserPassword, const TsgcPDFAnsiString AOwnerPassword);
void __fastcall SetEncryption(TsgcPDFEncryptionMethod AMethod, const TsgcPDFAnsiString AUserPassword, const TsgcPDFAnsiString AOwnerPassword, TsgcPDFPermissions APermissions);
void __fastcall AddEncryptionRecipient(const System::DynamicArray<System::Byte> ACertificate, TsgcPDFPermissions APermissions);
void __fastcall AddEncryptionRecipient(const UnicodeString ACertificateFile, TsgcPDFPermissions APermissions);
void __fastcall AddEncryptionRecipientFromStore(const UnicodeString ACertificateId, TsgcPDFPermissions APermissions, const UnicodeString AStoreName = 'MY');
void __fastcall SetCertificateEncryption(TsgcPDFEncryptionMethod AMethod);
void __fastcall ConvertToPDFA(TsgcPDFALevel ALevel);
void __fastcall FillFormField(const TsgcPDFAnsiString AFieldName, const TsgcPDFWideString AValue);
void __fastcall FlattenForm();
void __fastcall ConvertTextToOutlines();
void __fastcall ExportFDF(const UnicodeString AFileName, const UnicodeString ASourceFile = '');
int __fastcall ImportFDF(const UnicodeString AFileName);
void __fastcall ExportXFDF(const UnicodeString AFileName, const UnicodeString ASourceFile = '');
int __fastcall ImportXFDF(const UnicodeString AFileName);
TsgcPDFWideString __fastcall ExtractTextUnicode(int APageIndex);
bool __fastcall SearchText(int APageIndex, const TsgcPDFWideString AText);
void __fastcall AddTransparentText(int APageIndex, const TsgcPDFAnsiString AText, double X, double Y, TsgcPDFStandardFont AFont, double AFontSize, double AOpacity);
void __fastcall SignDocument(const UnicodeString AOutputFile, const TsgcPDFWideString ACertSubjectName, const TsgcPDFWideString AReason, const TsgcPDFWideString ALocation);
```

| Methods | Description |
| --- | --- |
| `LoadFromFile` | Loads and saves the document. |
| `SaveToFile` | Loads and saves the document. |
| `AddBlankPage` | Appends an empty page. |
| `DeletePage` | Removes a page. |
| `RotatePage` | Sets the /Rotate of a page, absolute and not added to the current value. ADegrees can be any multiple of 90, such as -90 or 450, and is normalized. Works on loaded pages and on pages created with AddPage or AddBlankPage. |
| `AddText` | Draws text on a page. |
| `AddTextColor` | Draws text on a page. |
| `AddWatermark` | Rotated, semi transparent text on one page. |
| `AddWatermarkAllPages` | Same on every page. |
| `AddLine` | Draws shapes on a page. |
| `AddRectangle` | Draws shapes on a page. |
| `AddRectangleFill` | Draws shapes on a page. |
| `MergeFrom` | Appends all pages of another PDF. |
| `ExtractPages` | Saves a page range to a new file. |
| `ExtractText` | Text extraction. |
| `ExtractAllText` | Text extraction. |
| `AddHeaderText` | Text at the top or bottom of every page. |
| `AddFooterText` | Text at the top or bottom of every page. |
| `AddPageNumbers` | Page numbers on every page. AFormat takes two %d: current page and page count. |
| `AddTextAnnotation` | Adds annotations. |
| `AddLinkAnnotation` | Adds annotations. |
| `AddHighlightAnnotation` | Adds annotations. |
| `AddBookmark` | Adds a top level bookmark. AddBookmarkChild adds a nested one. |
| `AddImageToPage` | Draws an image file on a page. |
| `SetEncryption` | Encrypts the output. |
| `ConvertToPDFA` | Saves the output as PDF/A. |
| `FillFormField` | Sets a form field value. |
| `FlattenForm` | Turns form fields into static page content. |
| `ConvertTextToOutlines` | Converts all the text to vector outlines, see Text to Outlines. |
| `ExtractTextUnicode` | Text extraction. |
| `SearchText` | True when the page contains the text. |
| `AddTransparentText` | Draws semi transparent text. |
| `SignDocument` | Saves and signs with a certificate of the Windows store, found by subject name. |

## Method details

### LoadFromFile

Loads and saves the document.

```pascal
procedure LoadFromFile(const AFileName: string);
```

```cpp
void __fastcall LoadFromFile(const UnicodeString AFileName);
```

### SaveToFile

Loads and saves the document.

```pascal
procedure SaveToFile(const AFileName: string);
```

```cpp
void __fastcall SaveToFile(const UnicodeString AFileName);
```

### AddBlankPage

Appends an empty page.

```pascal
procedure AddBlankPage;
procedure AddBlankPage(AWidth, AHeight: Double);
```

```cpp
void __fastcall AddBlankPage();
void __fastcall AddBlankPage(double AWidth, double AHeight);
```

### DeletePage

Removes a page.

```pascal
procedure DeletePage(AIndex: Integer);
```

```cpp
void __fastcall DeletePage(int AIndex);
```

### RotatePage

Sets the /Rotate of a page, absolute and not added to the current value. ADegrees can be any multiple of 90, such as -90 or 450, and is normalized. Works on loaded pages and on pages created with AddPage or AddBlankPage.

```pascal
procedure RotatePage(AIndex: Integer; ADegrees: Integer);
```

```cpp
void __fastcall RotatePage(int AIndex, int ADegrees);
```

### AddText

Draws text on a page.

```pascal
procedure AddText(APageIndex: Integer; const AText: TsgcPDFAnsiString; X, Y: Double; AFont: TsgcPDFStandardFont; AFontSize: Double);
```

```cpp
void __fastcall AddText(int APageIndex, const TsgcPDFAnsiString AText, double X, double Y, TsgcPDFStandardFont AFont, double AFontSize);
```

### AddTextColor

Draws text on a page.

```pascal
procedure AddTextColor(APageIndex: Integer; const AText: TsgcPDFAnsiString; X, Y: Double; AFont: TsgcPDFStandardFont; AFontSize: Double; R, G, B: Double);
```

```cpp
void __fastcall AddTextColor(int APageIndex, const TsgcPDFAnsiString AText, double X, double Y, TsgcPDFStandardFont AFont, double AFontSize, double R, double G, double B);
```

### AddWatermark

Rotated, semi transparent text on one page.

```pascal
procedure AddWatermark(APageIndex: Integer; const AOptions: TsgcPDFWatermarkOptions);
```

```cpp
void __fastcall AddWatermark(int APageIndex, const TsgcPDFWatermarkOptions &AOptions);
```

### AddWatermarkAllPages

Same on every page.

```pascal
procedure AddWatermarkAllPages(const AOptions: TsgcPDFWatermarkOptions);
```

```cpp
void __fastcall AddWatermarkAllPages(const TsgcPDFWatermarkOptions &AOptions);
```

### AddLine

Draws shapes on a page.

```pascal
procedure AddLine(APageIndex: Integer; X1, Y1, X2, Y2: Double; ALineWidth: Double);
```

```cpp
void __fastcall AddLine(int APageIndex, double X1, double Y1, double X2, double Y2, double ALineWidth);
```

### AddRectangle

Draws shapes on a page.

```pascal
procedure AddRectangle(APageIndex: Integer; X, Y, W, H: Double; ALineWidth: Double);
```

```cpp
void __fastcall AddRectangle(int APageIndex, double X, double Y, double W, double H, double ALineWidth);
```

### AddRectangleFill

Draws shapes on a page.

```pascal
procedure AddRectangleFill(APageIndex: Integer; X, Y, W, H: Double; R, G, B: Double);
```

```cpp
void __fastcall AddRectangleFill(int APageIndex, double X, double Y, double W, double H, double R, double G, double B);
```

### MergeFrom

Appends all pages of another PDF.

```pascal
procedure MergeFrom(const AFileName: string);
```

```cpp
void __fastcall MergeFrom(const UnicodeString AFileName);
```

### ExtractPages

Saves a page range to a new file.

```pascal
procedure ExtractPages(AFromIndex, AToIndex: Integer; const AOutputFileName: string);
procedure ExtractPages(const ARange: string; const AOutputFileName: string);
```

```cpp
void __fastcall ExtractPages(int AFromIndex, int AToIndex, const UnicodeString AOutputFileName);
void __fastcall ExtractPages(const UnicodeString ARange, const UnicodeString AOutputFileName);
```

### ExtractText

Text extraction.

```pascal
function ExtractText(APageIndex: Integer): TsgcPDFAnsiString;
```

```cpp
TsgcPDFAnsiString __fastcall ExtractText(int APageIndex);
```

### ExtractAllText

Text extraction.

```pascal
function ExtractAllText: TsgcPDFAnsiString;
```

```cpp
TsgcPDFAnsiString __fastcall ExtractAllText();
```

### AddHeaderText

Text at the top or bottom of every page.

```pascal
procedure AddHeaderText(const AText: TsgcPDFAnsiString; AFont: TsgcPDFStandardFont; AFontSize: Double);
```

```cpp
void __fastcall AddHeaderText(const TsgcPDFAnsiString AText, TsgcPDFStandardFont AFont, double AFontSize);
```

### AddFooterText

Text at the top or bottom of every page.

```pascal
procedure AddFooterText(const AText: TsgcPDFAnsiString; AFont: TsgcPDFStandardFont; AFontSize: Double);
```

```cpp
void __fastcall AddFooterText(const TsgcPDFAnsiString AText, TsgcPDFStandardFont AFont, double AFontSize);
```

### AddPageNumbers

Page numbers on every page. AFormat takes two %d: current page and page count.

```pascal
procedure AddPageNumbers(AFont: TsgcPDFStandardFont; AFontSize: Double; const AFormat: TsgcPDFAnsiString);
```

```cpp
void __fastcall AddPageNumbers(TsgcPDFStandardFont AFont, double AFontSize, const TsgcPDFAnsiString AFormat);
```

### AddTextAnnotation

Adds annotations.

```pascal
procedure AddTextAnnotation(APageIndex: Integer; ALeft, ABottom, ARight, ATop: Double; const AText: TsgcPDFWideString);
```

```cpp
void __fastcall AddTextAnnotation(int APageIndex, double ALeft, double ABottom, double ARight, double ATop, const TsgcPDFWideString AText);
```

### AddLinkAnnotation

Adds annotations.

```pascal
procedure AddLinkAnnotation(APageIndex: Integer; ALeft, ABottom, ARight, ATop: Double; ADestPage: Integer);
```

```cpp
void __fastcall AddLinkAnnotation(int APageIndex, double ALeft, double ABottom, double ARight, double ATop, int ADestPage);
```

### AddHighlightAnnotation

Adds annotations.

```pascal
procedure AddHighlightAnnotation(APageIndex: Integer; const AQuadPoints: array of Double);
```

```cpp
void __fastcall AddHighlightAnnotation(int APageIndex, const double *AQuadPoints, const NativeInt AQuadPoints_High);
```

### AddBookmark

Adds a top level bookmark. AddBookmarkChild adds a nested one.

```pascal
procedure AddBookmark(const ATitle: TsgcPDFWideString; APageIndex: Integer);
```

```cpp
void __fastcall AddBookmark(const TsgcPDFWideString ATitle, int APageIndex);
```

### AddImageToPage

Draws an image file on a page.

```pascal
procedure AddImageToPage(APageIndex: Integer; const AImageFile: string; X, Y, W, H: Double);
```

```cpp
void __fastcall AddImageToPage(int APageIndex, const UnicodeString AImageFile, double X, double Y, double W, double H);
```

### SetEncryption

Encrypts the output.

```pascal
procedure SetEncryption(AMethod: TsgcPDFEncryptionMethod; const AUserPassword, AOwnerPassword: TsgcPDFAnsiString);
procedure SetEncryption(AMethod: TsgcPDFEncryptionMethod; const AUserPassword, AOwnerPassword: TsgcPDFAnsiString; APermissions: TsgcPDFPermissions);
```

```cpp
void __fastcall SetEncryption(TsgcPDFEncryptionMethod AMethod, const TsgcPDFAnsiString AUserPassword, const TsgcPDFAnsiString AOwnerPassword);
void __fastcall SetEncryption(TsgcPDFEncryptionMethod AMethod, const TsgcPDFAnsiString AUserPassword, const TsgcPDFAnsiString AOwnerPassword, TsgcPDFPermissions APermissions);
```

### ConvertToPDFA

Saves the output as PDF/A.

```pascal
procedure ConvertToPDFA(ALevel: TsgcPDFALevel);
```

```cpp
void __fastcall ConvertToPDFA(TsgcPDFALevel ALevel);
```

### FillFormField

Sets a form field value.

```pascal
procedure FillFormField(const AFieldName: TsgcPDFAnsiString; const AValue: TsgcPDFWideString);
```

```cpp
void __fastcall FillFormField(const TsgcPDFAnsiString AFieldName, const TsgcPDFWideString AValue);
```

### FlattenForm

Turns form fields into static page content.

```pascal
procedure FlattenForm;
```

```cpp
void __fastcall FlattenForm();
```

### ConvertTextToOutlines

Converts all the text to vector outlines, see Text to Outlines.

```pascal
procedure ConvertTextToOutlines;
```

```cpp
void __fastcall ConvertTextToOutlines();
```

### ExtractTextUnicode

Text extraction.

```pascal
function ExtractTextUnicode(APageIndex: Integer): TsgcPDFWideString;
```

```cpp
TsgcPDFWideString __fastcall ExtractTextUnicode(int APageIndex);
```

### SearchText

True when the page contains the text.

```pascal
function SearchText(APageIndex: Integer; const AText: TsgcPDFWideString): Boolean;
```

```cpp
bool __fastcall SearchText(int APageIndex, const TsgcPDFWideString AText);
```

### AddTransparentText

Draws semi transparent text.

```pascal
procedure AddTransparentText(APageIndex: Integer; const AText: TsgcPDFAnsiString; X, Y: Double; AFont: TsgcPDFStandardFont; AFontSize: Double; AOpacity: Double);
```

```cpp
void __fastcall AddTransparentText(int APageIndex, const TsgcPDFAnsiString AText, double X, double Y, TsgcPDFStandardFont AFont, double AFontSize, double AOpacity);
```

### SignDocument

Saves and signs with a certificate of the Windows store, found by subject name.

```pascal
procedure SignDocument(const AOutputFile: string; const ACertSubjectName: TsgcPDFWideString; const AReason, ALocation: TsgcPDFWideString);
```

```cpp
void __fastcall SignDocument(const UnicodeString AOutputFile, const TsgcPDFWideString ACertSubjectName, const TsgcPDFWideString AReason, const TsgcPDFWideString ALocation);
```

