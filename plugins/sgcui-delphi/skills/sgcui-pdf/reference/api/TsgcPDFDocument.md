# TsgcPDFDocument

unit: sgcPDF_Document

Add `sgcPDF_Document` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPDF_Document

The central class of sgcPDF. It holds the pages of a document, draws new content, loads existing files, and saves the result, optionally encrypted or as PDF/A. It also gives access to the bookmarks, annotations, form fields and layers of the document.

### Creating and Loading

| Method | Description |
| --- | --- |
| Create / Create(AOwner) | Creates an empty document. |
| LoadFromFile(const AFileName: string) | Loads a PDF file. Call SetPassword first for encrypted files. |
| LoadFromStream(AStream: TStream) | Loads a PDF from a stream. |
| LoadFromBytes(const AData: TBytes) | Loads a PDF from memory. |
| SaveToFile(const AFileName: string) | Writes the document to a file. |
| SaveToStream(AStream: TStream) | Writes the document to a stream. |

### Pages

| Member | Description |
| --- | --- |
| AddPage: TsgcPDFPage | Adds an A4 page (595 x 842 points). |
| AddPage(AWidth, AHeight: Double): TsgcPDFPage | Adds a page of the given size in points. |
| InsertPage(AIndex: Integer; AWidth, AHeight: Double): TsgcPDFPage | Inserts a page at a position. |
| DeletePage(AIndex: Integer) | Removes a page. |
| GetPage(AIndex: Integer) / Pages[AIndex] | Returns a page (default property). |
| PageCount: Integer | Number of pages. |
| AppendDocument(ADoc: TsgcPDFDocument) | Appends the pages of another document. |
| ClonePage(AIndex: Integer; AInsertAt: Integer = -1): Integer | Duplicates a page as an editable page: content, resources, page boxes, Rotate, UserUnit and annotations (not form field widgets). AInsertAt -1 appends. Returns the new index. |
| ClonePages(const ARange: string; AInsertAt: Integer = -1): Integer | Clones the pages of a 1 based page range, such as '1,3,5-9', in the given order. Returns the index of the first clone, -1 when none. |
| DeletePages(const ARange: string) | Deletes the pages of a 1 based page range, such as '2-3,7'. |
| AddPageAsForm(ASource: TsgcPDFDocument; APageIndex: Integer): Integer | Captures a page of ASource (another document or this one) as a form XObject for TsgcPDFPage.DrawForm and returns its index. The form BBox is the CropBox. Overloads take ABox: TsgcPDFPageBox (the box as defined in the file, so ppbBleedBox keeps the bleed), const ARect: TsgcPDFRect (any rectangle of the page), and AIncludeAnnotations: Boolean (draws the printable annotations into the form). See Imposition. |
| GetFormBBox(AFormIndex: Integer): TsgcPDFRect | Bounding box of a form in its own space, after the /Rotate of the source page. |
| FormCount: Integer | Number of forms added with AddPageAsForm. |

### Resources

| Method | Description |
| --- | --- |
| AddTrueTypeFont(const AFontName: WideString; ABold, AItalic: Boolean): Integer | Loads an installed TrueType font and returns its font index for TsgcPDFPage.DrawTextTT. |
| TextWidthTT(const AText: WideString; AFontIndex: Integer; AFontSize: Double; ADirection: TsgcPDFTextDirection = ptdAuto): Double | Width in points of a text drawn with a TrueType font. |
| TextHeightTT(AFontIndex: Integer; AFontSize: Double): Double | Height in points of a TrueType font at a size: Ascender minus Descender. |
| GetFontMetricsTT(AFontIndex: Integer; AFontSize: Double): TsgcPDFFontMetrics | Metrics of a TrueType font at a size. See Text and Fonts. |
| AddImage(const AFileName: string): Integer | Loads a JPEG, PNG or BMP file and returns its image index. |
| AddImageFromStream(AStream: TStream): Integer | Same as AddImage, from a stream. |

### Text

| Method | Description |
| --- | --- |
| ExtractText(APageIndex: Integer): AnsiString | Text of a page as AnsiString. |
| ExtractTextW(APageIndex: Integer): WideString | Text of a page as Unicode. |
| FindText(APageIndex: Integer; const AText: WideString): Boolean | True when the page contains the text. |
| GetPageContentStream(APageIndex: Integer): TBytes | The decoded content stream of a page. |

### Security and Conformance

| Method | Description |
| --- | --- |
| SetEncryption(AMethod: TsgcPDFEncryptionMethod; const AUserPassword, AOwnerPassword: AnsiString) | Encrypts the document when it is saved. |
| SetEncryption(AMethod: TsgcPDFEncryptionMethod; const AUserPassword, AOwnerPassword: AnsiString; APermissions: TsgcPDFPermissions) | Encrypts the document when it is saved and grants only the permissions in APermissions. See Encryption. |
| SetPassword(const APassword: AnsiString) | Password used to open an encrypted file. Call it before LoadFromFile. |
| SetPDFALevel(ALevel: TsgcPDFALevel) | Saves the document as PDF/A-1b, PDF/A-2b or PDF/A-3b. |
| SetOutputIntent(const AOutputConditionIdentifier, AInfo, ARegistryName: string; AICCProfile: TStream = nil; const ASubtype: string = 'GTS_PDFX') | Sets the PDF/X output intent of the catalog, with an optional embedded ICC profile. See PDF/X Output Intent. |
| ClearOutputIntent | Removes the output intent set with SetOutputIntent and, on the next full save, the output intents loaded from the source file. SetOutputIntent called afterwards works as before. |

### TsgcPDFPage

Returned by AddPage and GetPage. Its drawing methods add operators to the page content.

| Method | Description |
| --- | --- |
| DrawText(const AText: AnsiString; X, Y: Double; AFont: TsgcPDFStandardFont; AFontSize: Double) | Text with a standard font, starting at the baseline point X, Y. |
| DrawTextColor(..., R, G, B: Double) | Same with a text color. |
| DrawTextTT(const AText: WideString; X, Y: Double; AFontIndex: Integer; AFontSize: Double) | Unicode text with a TrueType font added with AddTrueTypeFont. |
| DrawTextTTColor(..., R, G, B: Double) | Same with a text color. The ADx values of its overload are in points, at the font size. |
| SaveState / RestoreState | Save and restore the graphics state (q / Q), including the current font of the page. |
| SetFillColor, SetStrokeColor(AGray \| R, G, B \| C, M, Y, K \| const AColorSpace: TsgcPDFAnsiString; const AValues: array of Double) | Fill or stroke colour in gray, RGB, CMYK, or in a colour space added with AddSeparationColorSpace, AddDeviceNColorSpace or an ICC space. |
| SetLineWidth(AWidth: Double) | Line width for the following strokes. |
| SetFont(AFont: TsgcPDFStandardFont; ASize: Double) / SetFont(AFontIndex: Integer; ASize: Double) | Selects the current font, a standard font or a TrueType font index. It only records the font for DrawText, TextWidth and TextHeight. |
| DrawText(const AText: WideString; X, Y: Double[; ADirection: TsgcPDFTextDirection; const ADx: array of Double]) | Text with the current font and the current fill colour. No colour operator is written. |
| TextWidth(const AText: WideString): Double / TextHeight: Double | Width of a text and height of the current font, in points. |
| DrawLine(X1, Y1, X2, Y2: Double; ALineWidth: Double = 1.0) | Line. DrawLineColor adds a color. |
| DrawRectangle(X, Y, W, H: Double; ALineWidth: Double = 1.0) | Rectangle outline. DrawRectangleFill fills it with a color. |
| DrawCircle(CX, CY, Radius: Double; ALineWidth: Double = 1.0) | Circle outline. DrawCircleFill fills it with a color. |
| DrawImageFromIndex(AImageIndex: Integer; X, Y, W, H: Double) | Draws an image added with AddImage. |
| DrawImageFile(const AFileName: string; X, Y, W, H: Double) | Loads and draws an image in one call. |
| SetOpacity(AOpacity: Double) | Opacity (0 to 1) for the following operations. |
| DrawRectangleTransparent(X, Y, W, H: Double; R, G, B, AOpacity: Double) | Semi transparent filled rectangle. |
| DrawLinearGradient(X, Y, W, H: Double; R0, G0, B0, R1, G1, B1: Double) | Rectangle filled with a linear gradient. |
| GetPageBox(ABox: TsgcPDFPageBox[; AClip: Boolean]): TsgcPDFRect | A page boundary. Without AClip, or with True, the effective box, clipped as viewers do; AClip False returns the box as defined in the file. A box not defined falls back to the CropBox, the CropBox to the MediaBox. See Page Boxes. |
| HasPageBox(ABox: TsgcPDFPageBox): Boolean | True when the page defines the box. Always True for the MediaBox. |
| DrawForm(AFormIndex: Integer; X, Y: Double; AScaleX, AScaleY, ARotation: Double[; const AClip: TsgcPDFRect]) | Draws a form added with TsgcPDFDocument.AddPageAsForm with the lower left corner of its BBox at X, Y, scaled and rotated counter clockwise, optionally clipped. |
| DrawFormInRect(AFormIndex: Integer; const ATarget: TsgcPDFRect; AKeepAspect: Boolean = False; ARotation: Double = 0) | Draws a form scaled to fit a rectangle. |
| DrawFormMatrix(AFormIndex: Integer; A, B, C, D, E, F: Double[; const AClip: TsgcPDFRect]) | Draws a form with an arbitrary matrix, for mirroring or skewing. |
| UseForm(AFormIndex: Integer): string | Registers a form with the page and returns its resource name, to draw it through the Content builder. |
| DrawCropMarks, DrawBleedMarks, DrawRegistrationMark, DrawColorBar, DrawSlugText | Printer's marks in the registration colour. See Printer Marks and Spot Colours. |
| AddSeparationColorSpace, AddRegistrationColorSpace, AddDeviceNColorSpace | Spot colour spaces. They return the resource name for SetFillSeparation, SetStrokeSeparation or the Content builder. |
| SetFillSeparation, SetStrokeSeparation(const ACSName: TsgcPDFAnsiString; ATint: Double) | Select a Separation colour space with a tint from 0 to 1. |
| SetOverprint(AStroke, AFill: Boolean; AMode: Integer = 1) | Adds and selects an overprint graphics state. |

Page properties: **Width**, **Height**, **MediaBox** (writable), **CropBox**, **BleedBox**, **TrimBox** and **ArtBox** (the boxes as defined in the file, writable), **Rotate** (any multiple of 90), **UserUnit**, **LastX** and **LastY** (read only, the current point after the last drawing, see Graphics), **PageIndex**, **PageDict** and **Content**, the TsgcPDFContentBuilder that gives access to every drawing operator (see Graphics).

### Example

```pascal
procedure CreateHelloPDF(const AFileName: string);
var
  oPDF: TsgcPDFDocument;
  oPage: TsgcPDFPage;
begin
  oPDF := TsgcPDFDocument.Create;
  try
    oPDF.Info.Title := 'Hello sgcPDF';
    oPDF.Info.Author := 'eSeGeCe';
    // A4 portrait: 595 x 842 points, origin at the bottom left corner
    oPage := oPDF.AddPage(595, 842);
    oPage.DrawTextColor('Hello sgcPDF', 50, 780, sfHelveticaBold, 24, 0, 0.2, 0.6);
    oPage.DrawLine(50, 770, 545, 770, 1.5);
    oPage.DrawText('A PDF written in pure Pascal.', 50, 740, sfHelvetica, 12);
    oPage.DrawRectangle(40, 40, 515, 762, 1.0);
    oPDF.SaveToFile(AFileName);
  finally
    oPDF.Free;
  end;
end;
```

```cpp
void CreateHelloPDF(const String AFileName)
{
  TsgcPDFDocument *oPDF = new TsgcPDFDocument();
  try
  {
    oPDF->Info->Title = "Hello sgcPDF";
    oPDF->Info->Author = "eSeGeCe";
    // A4 portrait: 595 x 842 points, origin at the bottom left corner
    TsgcPDFPage *oPage = oPDF->AddPage(595, 842);
    oPage->DrawTextColor("Hello sgcPDF", 50, 780, sfHelveticaBold, 24, 0, 0.2, 0.6);
    oPage->DrawLine(50, 770, 545, 770, 1.5);
    oPage->DrawText("A PDF written in pure Pascal.", 50, 740, sfHelvetica, 12);
    oPage->DrawRectangle(40, 40, 515, 762, 1.0);
    oPDF->SaveToFile(AFileName);
  }
  __finally
  {
    delete oPDF;
  }
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Info: TsgcPDFDocumentInfo (read-only)` | [TsgcPDFDocumentInfo](../types/TsgcPDFDocumentInfo.md) | `__property TsgcPDFDocumentInfo * Info /* read-only */;` | Title, Author, Subject, Keywords, Creator, Producer and custom properties. See Custom Properties. |
| `ViewerPreferences: TsgcPDFViewerPreferences (read-only)` | [TsgcPDFViewerPreferences](../types/TsgcPDFViewerPreferences.md) | `__property TsgcPDFViewerPreferences * ViewerPreferences /* read-only */;` |  |
| `Pages[AIndex: Integer]: TsgcPDFPage (read-only)` | [TsgcPDFPage](../types/TsgcPDFPage.md) | `__property TsgcPDFPage * Pages[AIndex: Integer] /* read-only */;` | Returns a page (default property). |
| `IsLoaded: Boolean (read-only)` | `Boolean` | `__property bool IsLoaded /* read-only */;` | True after a document was loaded. |
| `Parser: TsgcPDFParser (read-only)` | [TsgcPDFParser](../types/TsgcPDFParser.md) | `__property TsgcPDFParser * Parser /* read-only */;` | The parser of a loaded document, used by the text extractor, the validator and the renderer. |
| `MemoryThreshold: Int64` | `Int64` | `__property long long MemoryThreshold;` |  |
| `Bookmarks: TsgcPDFBookmarks (read-only)` | [TsgcPDFBookmarks](../types/TsgcPDFBookmarks.md) | `__property TsgcPDFBookmarks * Bookmarks /* read-only */;` | Document outline. See Bookmarks. |
| `Annotations: TsgcPDFAnnotationManager (read-only)` | [TsgcPDFAnnotationManager](../types/TsgcPDFAnnotationManager.md) | `__property TsgcPDFAnnotationManager * Annotations /* read-only */;` | Annotations of all pages. See Annotations. |
| `AcroForm: TsgcPDFAcroForm (read-only)` | [TsgcPDFAcroForm](../types/TsgcPDFAcroForm.md) | `__property TsgcPDFAcroForm * AcroForm /* read-only */;` | Interactive form fields. See Forms. |
| `Layers: TsgcPDFLayerManager (read-only)` | [TsgcPDFLayerManager](../types/TsgcPDFLayerManager.md) | `__property TsgcPDFLayerManager * Layers /* read-only */;` | Optional content groups. See Layers. |
| `GraphicsResources: TsgcPDFGraphicsResources (read-only)` | [TsgcPDFGraphicsResources](../types/TsgcPDFGraphicsResources.md) | `__property TsgcPDFGraphicsResources * GraphicsResources /* read-only */;` | Transparency states, gradients and patterns. |
| `PDFXVersion: string` | `string` | `__property UnicodeString PDFXVersion;` | PDF/X version, such as 'PDF/X-4'. Written as /GTS_PDFXVersion in the document information and as the XMP property pdfxid:GTS_PDFXVersion in the catalog /Metadata. For X-4 versions /Trapped /False is also written in the information, unless the source file had a /Trapped value. Empty writes none. |
| `PDFALevel: TsgcPDFALevel (read-only)` | [TsgcPDFALevel](../types/TsgcPDFALevel.md) | `__property TsgcPDFALevel PDFALevel /* read-only */;` | The PDF/A level set with SetPDFALevel. |
| `Encryption: TsgcPDFEncryptionHandler (read-only)` | [TsgcPDFEncryptionHandler](../types/TsgcPDFEncryptionHandler.md) | `__property TsgcPDFEncryptionHandler * Encryption /* read-only */;` |  |
| `Attachments: TsgcPDFAttachments (read-only)` | [TsgcPDFAttachments](../types/TsgcPDFAttachments.md) | `__property TsgcPDFAttachments * Attachments /* read-only */;` |  |
| `StructureTree: TsgcPDFStructureTree (read-only)` | [TsgcPDFStructureTree](../types/TsgcPDFStructureTree.md) | `__property TsgcPDFStructureTree * StructureTree /* read-only */;` |  |
| `Tagged: Boolean` | `Boolean` | `__property bool Tagged;` |  |
| `PDFUA: Boolean` | `Boolean` | `__property bool PDFUA;` |  |
| `PDFUAPart: TsgcPDFUAPart` | [TsgcPDFUAPart](../types/TsgcPDFUAPart.md) | `__property TsgcPDFUAPart PDFUAPart;` |  |
| `Version: TsgcPDFAnsiString` | `TsgcPDFAnsiString` | `__property TsgcPDFAnsiString Version;` | PDF version written in the file header. |
| `CompressObjects: Boolean` | `Boolean` | `__property bool CompressObjects;` |  |
| `CompressStreams: Boolean` | `Boolean` | `__property bool CompressStreams;` | Default True. False writes the content streams uncompressed, and a full save of a loaded document also writes its FlateDecode streams decoded, so the PDF can be inspected in a text editor. Images and fonts keep their other filters (DCTDecode, JPXDecode, CCITT). |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnLoadProgress: TsgcPDFLoadProgressEvent` | [TsgcPDFLoadProgressEvent](../types/TsgcPDFLoadProgressEvent.md) | `__property TsgcPDFLoadProgressEvent OnLoadProgress;` | Reports the progress of LoadFromFile, LoadFromStream and LoadFromBytes. **plsParse** is called with 0 of 1 before and 1 of 1 after the cross-reference is read. **plsPages** reports the pages read of the /Count of the page tree, at most about 100 times; ATotal is 0 when the file does not give the count. **plsAnnotations** reports the pages scanned for annotations of the page count, and **plsDone** is called with 1 of 1 at the end. Set ACancel to True to stop the load: EAbort is raised (OperationCanceledException in .NET) and the document is left empty, with no pages and IsLoaded False. |
| `OnSaveProgress: TsgcPDFSaveProgressEvent` | [TsgcPDFSaveProgressEvent](../types/TsgcPDFSaveProgressEvent.md) | `__property TsgcPDFSaveProgressEvent OnSaveProgress;` | Reports the progress of a full save (SaveToFile, SaveToStream): APosition counts the pages and form XObjects built so far out of ATotal. Set ACancel to True to abandon the save, which raises EAbort. |

## Methods

Delphi

```pascal
procedure LoadFromFile(const AFileName: string);
procedure LoadFromStream(AStream: TStream);
procedure LoadFromBytes(const AData: TBytes);
procedure SaveToFile(const AFileName: string);
procedure SaveToStream(AStream: TStream);
procedure SaveToStreamUnencrypted(AStream: TStream);
procedure SaveIncremental(AStream: TStream);
procedure SaveIncremental(const AFileName: string);
function AddPage: TsgcPDFPage;
function AddPage(AWidth, AHeight: Double): TsgcPDFPage;
function GetPage(AIndex: Integer): TsgcPDFPage;
function PageCount: Integer;
procedure DeletePage(AIndex: Integer);
procedure MovePage(AFromIndex, AToIndex: Integer);
function InsertPage(AIndex: Integer; AWidth, AHeight: Double): TsgcPDFPage;
function ClonePage(AIndex: Integer; AInsertAt: Integer = -1): Integer;
function ClonePages(const ARange: string; AInsertAt: Integer = -1): Integer;
procedure DeletePages(const ARange: string);
procedure AppendDocument(ADoc: TsgcPDFDocument);
function AddPageAsForm(ASource: TsgcPDFDocument; APageIndex: Integer): Integer;
function AddPageAsForm(ASource: TsgcPDFDocument; APageIndex: Integer; AIncludeAnnotations: Boolean): Integer;
function AddPageAsForm(ASource: TsgcPDFDocument; APageIndex: Integer; ABox: TsgcPDFPageBox): Integer;
function AddPageAsForm(ASource: TsgcPDFDocument; APageIndex: Integer; ABox: TsgcPDFPageBox; AIncludeAnnotations: Boolean): Integer;
function AddPageAsForm(ASource: TsgcPDFDocument; APageIndex: Integer; const ARect: TsgcPDFRect): Integer;
function AddPageAsForm(ASource: TsgcPDFDocument; APageIndex: Integer; const ARect: TsgcPDFRect; AIncludeAnnotations: Boolean): Integer;
function GetFormBBox(AFormIndex: Integer): TsgcPDFRect;
function FormCount: Integer;
function ExtractText(APageIndex: Integer): TsgcPDFAnsiString;
function GetPageContentStream(APageIndex: Integer): TBytes;
procedure SetEncryption(AMethod: TsgcPDFEncryptionMethod; const AUserPassword, AOwnerPassword: TsgcPDFAnsiString);
procedure SetEncryption(AMethod: TsgcPDFEncryptionMethod; const AUserPassword, AOwnerPassword: TsgcPDFAnsiString; APermissions: TsgcPDFPermissions);
procedure SetPassword(const APassword: TsgcPDFAnsiString);
procedure AddEncryptionRecipient(const ACertificate: TBytes; APermissions: TsgcPDFPermissions);
procedure AddEncryptionRecipient(const ACertificateFile: string; APermissions: TsgcPDFPermissions);
procedure AddEncryptionRecipientFromStore(const ACertificateId: string; APermissions: TsgcPDFPermissions; const AStoreName: string = 'MY');
procedure SetCertificateEncryption(AMethod: TsgcPDFEncryptionMethod);
procedure SetDecryptionCertificate(const APFXFileName: string; const APassword: TsgcPDFWideString);
procedure SetDecryptionCertificate(const APFX: TBytes; const APassword: TsgcPDFWideString);
procedure SetDecryptionCertificateFromStore(const AStoreName: string = 'MY');
procedure SetPDFALevel(ALevel: TsgcPDFALevel);
function AddImage(const AFileName: string): Integer;
function AddImage(const AFileName: string; APageIndex: Integer): Integer;
function AddImageFromStream(AStream: TStream): Integer;
function AddImageObject(AImage: TsgcPDFImage): Integer;
function AddTrueTypeFont(const AFontName: TsgcPDFWideString; ABold, AItalic: Boolean): Integer;
function AddTrueTypeFontFromFile(const AFileName: string): Integer;
function AddTrueTypeFontFromStream(AStream: TStream): Integer;
function AddTrueTypeFontFromBytes(const AData: TBytes): Integer;
function GetTrueTypeFont(AFontIndex: Integer): TsgcTrueTypeFont;
function TrueTypeFontResourceName(AFontIndex: Integer): TsgcPDFAnsiString;
function ImageResourceName(AImageIndex: Integer): TsgcPDFAnsiString;
function FindTrueTypeFont(const AFamilyName: TsgcPDFWideString; ABold, AItalic: Boolean): Integer;
function ExtractTextW(APageIndex: Integer): TsgcPDFWideString;
function TextWidthTT(const AText: TsgcPDFWideString; AFontIndex: Integer; AFontSize: Double; ADirection: TsgcPDFTextDirection = ptdAuto): Double;
function GetFontMetricsTT(AFontIndex: Integer; AFontSize: Double): TsgcPDFFontMetrics;
function TextHeightTT(AFontIndex: Integer; AFontSize: Double): Double;
function FindText(APageIndex: Integer; const AText: TsgcPDFWideString): Boolean;
function BuildPageAnnotations(APageIndex: Integer): TsgcPDFArray;
procedure SetOutputIntent(const AOutputConditionIdentifier, AInfo, ARegistryName: string; AICCProfile: TStream = nil; const ASubtype: string = 'GTS_PDFX');
procedure ClearOutputIntent;
```

C++Builder

```cpp
void __fastcall LoadFromFile(const UnicodeString AFileName);
void __fastcall LoadFromStream(TStream * AStream);
void __fastcall LoadFromBytes(const System::DynamicArray<System::Byte> AData);
void __fastcall SaveToFile(const UnicodeString AFileName);
void __fastcall SaveToStream(TStream * AStream);
void __fastcall SaveToStreamUnencrypted(TStream * AStream);
void __fastcall SaveIncremental(TStream * AStream);
void __fastcall SaveIncremental(const UnicodeString AFileName);
TsgcPDFPage * __fastcall AddPage();
TsgcPDFPage * __fastcall AddPage(double AWidth, double AHeight);
TsgcPDFPage * __fastcall GetPage(int AIndex);
int __fastcall PageCount();
void __fastcall DeletePage(int AIndex);
void __fastcall MovePage(int AFromIndex, int AToIndex);
TsgcPDFPage * __fastcall InsertPage(int AIndex, double AWidth, double AHeight);
int __fastcall ClonePage(int AIndex, int AInsertAt = -1);
int __fastcall ClonePages(const UnicodeString ARange, int AInsertAt = -1);
void __fastcall DeletePages(const UnicodeString ARange);
void __fastcall AppendDocument(TsgcPDFDocument * ADoc);
int __fastcall AddPageAsForm(TsgcPDFDocument * ASource, int APageIndex);
int __fastcall AddPageAsForm(TsgcPDFDocument * ASource, int APageIndex, bool AIncludeAnnotations);
int __fastcall AddPageAsForm(TsgcPDFDocument * ASource, int APageIndex, TsgcPDFPageBox ABox);
int __fastcall AddPageAsForm(TsgcPDFDocument * ASource, int APageIndex, TsgcPDFPageBox ABox, bool AIncludeAnnotations);
int __fastcall AddPageAsForm(TsgcPDFDocument * ASource, int APageIndex, const TsgcPDFRect &ARect);
int __fastcall AddPageAsForm(TsgcPDFDocument * ASource, int APageIndex, const TsgcPDFRect &ARect, bool AIncludeAnnotations);
TsgcPDFRect __fastcall GetFormBBox(int AFormIndex);
int __fastcall FormCount();
TsgcPDFAnsiString __fastcall ExtractText(int APageIndex);
System::DynamicArray<System::Byte> __fastcall GetPageContentStream(int APageIndex);
void __fastcall SetEncryption(TsgcPDFEncryptionMethod AMethod, const TsgcPDFAnsiString AUserPassword, const TsgcPDFAnsiString AOwnerPassword);
void __fastcall SetEncryption(TsgcPDFEncryptionMethod AMethod, const TsgcPDFAnsiString AUserPassword, const TsgcPDFAnsiString AOwnerPassword, TsgcPDFPermissions APermissions);
void __fastcall SetPassword(const TsgcPDFAnsiString APassword);
void __fastcall AddEncryptionRecipient(const System::DynamicArray<System::Byte> ACertificate, TsgcPDFPermissions APermissions);
void __fastcall AddEncryptionRecipient(const UnicodeString ACertificateFile, TsgcPDFPermissions APermissions);
void __fastcall AddEncryptionRecipientFromStore(const UnicodeString ACertificateId, TsgcPDFPermissions APermissions, const UnicodeString AStoreName = 'MY');
void __fastcall SetCertificateEncryption(TsgcPDFEncryptionMethod AMethod);
void __fastcall SetDecryptionCertificate(const UnicodeString APFXFileName, const TsgcPDFWideString APassword);
void __fastcall SetDecryptionCertificate(const System::DynamicArray<System::Byte> APFX, const TsgcPDFWideString APassword);
void __fastcall SetDecryptionCertificateFromStore(const UnicodeString AStoreName = 'MY');
void __fastcall SetPDFALevel(TsgcPDFALevel ALevel);
int __fastcall AddImage(const UnicodeString AFileName);
int __fastcall AddImage(const UnicodeString AFileName, int APageIndex);
int __fastcall AddImageFromStream(TStream * AStream);
int __fastcall AddImageObject(TsgcPDFImage * AImage);
int __fastcall AddTrueTypeFont(const TsgcPDFWideString AFontName, bool ABold, bool AItalic);
int __fastcall AddTrueTypeFontFromFile(const UnicodeString AFileName);
int __fastcall AddTrueTypeFontFromStream(TStream * AStream);
int __fastcall AddTrueTypeFontFromBytes(const System::DynamicArray<System::Byte> AData);
TsgcTrueTypeFont * __fastcall GetTrueTypeFont(int AFontIndex);
TsgcPDFAnsiString __fastcall TrueTypeFontResourceName(int AFontIndex);
TsgcPDFAnsiString __fastcall ImageResourceName(int AImageIndex);
int __fastcall FindTrueTypeFont(const TsgcPDFWideString AFamilyName, bool ABold, bool AItalic);
TsgcPDFWideString __fastcall ExtractTextW(int APageIndex);
double __fastcall TextWidthTT(const TsgcPDFWideString AText, int AFontIndex, double AFontSize, TsgcPDFTextDirection ADirection = ptdAuto);
TsgcPDFFontMetrics __fastcall GetFontMetricsTT(int AFontIndex, double AFontSize);
double __fastcall TextHeightTT(int AFontIndex, double AFontSize);
bool __fastcall FindText(int APageIndex, const TsgcPDFWideString AText);
TsgcPDFArray * __fastcall BuildPageAnnotations(int APageIndex);
void __fastcall SetOutputIntent(const UnicodeString AOutputConditionIdentifier, const UnicodeString AInfo, const UnicodeString ARegistryName, TStream * AICCProfile = nil, const UnicodeString ASubtype = 'GTS_PDFX');
void __fastcall ClearOutputIntent();
```

| Methods | Description |
| --- | --- |
| `LoadFromFile` | Loads a PDF file. Call SetPassword first for encrypted files. |
| `LoadFromStream` | Loads a PDF from a stream. |
| `LoadFromBytes` | Loads a PDF from memory. |
| `SaveToFile` | Writes the document to a file. |
| `SaveToStream` | Writes the document to a stream. |
| `AddPage` | Adds an A4 page (595 x 842 points). |
| `GetPage` | Returns a page (default property). |
| `PageCount` | Number of pages. |
| `DeletePage` | Removes a page. |
| `InsertPage` | Inserts a page at a position. |
| `ClonePage` | Duplicates a page as an editable page: content, resources, page boxes, Rotate, UserUnit and annotations (not form field widgets). AInsertAt -1 appends. Returns the new index. |
| `ClonePages` | Clones the pages of a 1 based page range, such as '1,3,5-9', in the given order. Returns the index of the first clone, -1 when none. |
| `DeletePages` | Deletes the pages of a 1 based page range, such as '2-3,7'. |
| `AppendDocument` | Appends the pages of another document. |
| `AddPageAsForm` | Captures a page of ASource (another document or this one) as a form XObject for TsgcPDFPage.DrawForm and returns its index. The form BBox is the CropBox. Overloads take ABox: TsgcPDFPageBox (the box as defined in the file, so ppbBleedBox keeps the bleed), const ARect: TsgcPDFRect (any rectangle of the page), and AIncludeAnnotations: Boolean (draws the printable annotations into the form). See Imposition. |
| `GetFormBBox` | Bounding box of a form in its own space, after the /Rotate of the source page. |
| `FormCount` | Number of forms added with AddPageAsForm. |
| `ExtractText` | Text of a page as AnsiString. |
| `GetPageContentStream` | The decoded content stream of a page. |
| `SetEncryption` | Encrypts the document when it is saved. |
| `SetPassword` | Password used to open an encrypted file. Call it before LoadFromFile. |
| `SetPDFALevel` | Saves the document as PDF/A-1b, PDF/A-2b or PDF/A-3b. |
| `AddImage` | Loads a JPEG, PNG or BMP file and returns its image index. |
| `AddImageFromStream` | Same as AddImage, from a stream. |
| `AddTrueTypeFont` | Loads an installed TrueType font and returns its font index for TsgcPDFPage.DrawTextTT. |
| `ExtractTextW` | Text of a page as Unicode. |
| `TextWidthTT` | Width in points of a text drawn with a TrueType font. |
| `GetFontMetricsTT` | Metrics of a TrueType font at a size. See Text and Fonts. |
| `TextHeightTT` | Height in points of a TrueType font at a size: Ascender minus Descender. |
| `FindText` | True when the page contains the text. |
| `SetOutputIntent` | Sets the PDF/X output intent of the catalog, with an optional embedded ICC profile. See PDF/X Output Intent. |
| `ClearOutputIntent` | Removes the output intent set with SetOutputIntent and, on the next full save, the output intents loaded from the source file. SetOutputIntent called afterwards works as before. |

## Method details

### LoadFromFile

Loads a PDF file. Call SetPassword first for encrypted files.

```pascal
procedure LoadFromFile(const AFileName: string);
```

```cpp
void __fastcall LoadFromFile(const UnicodeString AFileName);
```

### LoadFromStream

Loads a PDF from a stream.

```pascal
procedure LoadFromStream(AStream: TStream);
```

```cpp
void __fastcall LoadFromStream(TStream * AStream);
```

### LoadFromBytes

Loads a PDF from memory.

```pascal
procedure LoadFromBytes(const AData: TBytes);
```

```cpp
void __fastcall LoadFromBytes(const System::DynamicArray<System::Byte> AData);
```

### SaveToFile

Writes the document to a file.

```pascal
procedure SaveToFile(const AFileName: string);
```

```cpp
void __fastcall SaveToFile(const UnicodeString AFileName);
```

### SaveToStream

Writes the document to a stream.

```pascal
procedure SaveToStream(AStream: TStream);
```

```cpp
void __fastcall SaveToStream(TStream * AStream);
```

### AddPage

Adds an A4 page (595 x 842 points).

```pascal
function AddPage: TsgcPDFPage;
function AddPage(AWidth, AHeight: Double): TsgcPDFPage;
```

```cpp
TsgcPDFPage * __fastcall AddPage();
TsgcPDFPage * __fastcall AddPage(double AWidth, double AHeight);
```

### GetPage

Returns a page (default property).

```pascal
function GetPage(AIndex: Integer): TsgcPDFPage;
```

```cpp
TsgcPDFPage * __fastcall GetPage(int AIndex);
```

### PageCount

Number of pages.

```pascal
function PageCount: Integer;
```

```cpp
int __fastcall PageCount();
```

### DeletePage

Removes a page.

```pascal
procedure DeletePage(AIndex: Integer);
```

```cpp
void __fastcall DeletePage(int AIndex);
```

### InsertPage

Inserts a page at a position.

```pascal
function InsertPage(AIndex: Integer; AWidth, AHeight: Double): TsgcPDFPage;
```

```cpp
TsgcPDFPage * __fastcall InsertPage(int AIndex, double AWidth, double AHeight);
```

### ClonePage

Duplicates a page as an editable page: content, resources, page boxes, Rotate, UserUnit and annotations (not form field widgets). AInsertAt -1 appends. Returns the new index.

```pascal
function ClonePage(AIndex: Integer; AInsertAt: Integer = -1): Integer;
```

```cpp
int __fastcall ClonePage(int AIndex, int AInsertAt = -1);
```

### ClonePages

Clones the pages of a 1 based page range, such as '1,3,5-9', in the given order. Returns the index of the first clone, -1 when none.

```pascal
function ClonePages(const ARange: string; AInsertAt: Integer = -1): Integer;
```

```cpp
int __fastcall ClonePages(const UnicodeString ARange, int AInsertAt = -1);
```

### DeletePages

Deletes the pages of a 1 based page range, such as '2-3,7'.

```pascal
procedure DeletePages(const ARange: string);
```

```cpp
void __fastcall DeletePages(const UnicodeString ARange);
```

### AppendDocument

Appends the pages of another document.

```pascal
procedure AppendDocument(ADoc: TsgcPDFDocument);
```

```cpp
void __fastcall AppendDocument(TsgcPDFDocument * ADoc);
```

### AddPageAsForm

Captures a page of ASource (another document or this one) as a form XObject for TsgcPDFPage.DrawForm and returns its index. The form BBox is the CropBox. Overloads take ABox: TsgcPDFPageBox (the box as defined in the file, so ppbBleedBox keeps the bleed), const ARect: TsgcPDFRect (any rectangle of the page), and AIncludeAnnotations: Boolean (draws the printable annotations into the form). See Imposition.

```pascal
function AddPageAsForm(ASource: TsgcPDFDocument; APageIndex: Integer): Integer;
function AddPageAsForm(ASource: TsgcPDFDocument; APageIndex: Integer; AIncludeAnnotations: Boolean): Integer;
function AddPageAsForm(ASource: TsgcPDFDocument; APageIndex: Integer; ABox: TsgcPDFPageBox): Integer;
function AddPageAsForm(ASource: TsgcPDFDocument; APageIndex: Integer; ABox: TsgcPDFPageBox; AIncludeAnnotations: Boolean): Integer;
function AddPageAsForm(ASource: TsgcPDFDocument; APageIndex: Integer; const ARect: TsgcPDFRect): Integer;
function AddPageAsForm(ASource: TsgcPDFDocument; APageIndex: Integer; const ARect: TsgcPDFRect; AIncludeAnnotations: Boolean): Integer;
```

```cpp
int __fastcall AddPageAsForm(TsgcPDFDocument * ASource, int APageIndex);
int __fastcall AddPageAsForm(TsgcPDFDocument * ASource, int APageIndex, bool AIncludeAnnotations);
int __fastcall AddPageAsForm(TsgcPDFDocument * ASource, int APageIndex, TsgcPDFPageBox ABox);
int __fastcall AddPageAsForm(TsgcPDFDocument * ASource, int APageIndex, TsgcPDFPageBox ABox, bool AIncludeAnnotations);
int __fastcall AddPageAsForm(TsgcPDFDocument * ASource, int APageIndex, const TsgcPDFRect &ARect);
int __fastcall AddPageAsForm(TsgcPDFDocument * ASource, int APageIndex, const TsgcPDFRect &ARect, bool AIncludeAnnotations);
```

### GetFormBBox

Bounding box of a form in its own space, after the /Rotate of the source page.

```pascal
function GetFormBBox(AFormIndex: Integer): TsgcPDFRect;
```

```cpp
TsgcPDFRect __fastcall GetFormBBox(int AFormIndex);
```

### FormCount

Number of forms added with AddPageAsForm.

```pascal
function FormCount: Integer;
```

```cpp
int __fastcall FormCount();
```

### ExtractText

Text of a page as AnsiString.

```pascal
function ExtractText(APageIndex: Integer): TsgcPDFAnsiString;
```

```cpp
TsgcPDFAnsiString __fastcall ExtractText(int APageIndex);
```

### GetPageContentStream

The decoded content stream of a page.

```pascal
function GetPageContentStream(APageIndex: Integer): TBytes;
```

```cpp
System::DynamicArray<System::Byte> __fastcall GetPageContentStream(int APageIndex);
```

### SetEncryption

Encrypts the document when it is saved.

```pascal
procedure SetEncryption(AMethod: TsgcPDFEncryptionMethod; const AUserPassword, AOwnerPassword: TsgcPDFAnsiString);
procedure SetEncryption(AMethod: TsgcPDFEncryptionMethod; const AUserPassword, AOwnerPassword: TsgcPDFAnsiString; APermissions: TsgcPDFPermissions);
```

```cpp
void __fastcall SetEncryption(TsgcPDFEncryptionMethod AMethod, const TsgcPDFAnsiString AUserPassword, const TsgcPDFAnsiString AOwnerPassword);
void __fastcall SetEncryption(TsgcPDFEncryptionMethod AMethod, const TsgcPDFAnsiString AUserPassword, const TsgcPDFAnsiString AOwnerPassword, TsgcPDFPermissions APermissions);
```

### SetPassword

Password used to open an encrypted file. Call it before LoadFromFile.

```pascal
procedure SetPassword(const APassword: TsgcPDFAnsiString);
```

```cpp
void __fastcall SetPassword(const TsgcPDFAnsiString APassword);
```

### SetPDFALevel

Saves the document as PDF/A-1b, PDF/A-2b or PDF/A-3b.

```pascal
procedure SetPDFALevel(ALevel: TsgcPDFALevel);
```

```cpp
void __fastcall SetPDFALevel(TsgcPDFALevel ALevel);
```

### AddImage

Loads a JPEG, PNG or BMP file and returns its image index.

```pascal
function AddImage(const AFileName: string): Integer;
function AddImage(const AFileName: string; APageIndex: Integer): Integer;
```

```cpp
int __fastcall AddImage(const UnicodeString AFileName);
int __fastcall AddImage(const UnicodeString AFileName, int APageIndex);
```

### AddImageFromStream

Same as AddImage, from a stream.

```pascal
function AddImageFromStream(AStream: TStream): Integer;
```

```cpp
int __fastcall AddImageFromStream(TStream * AStream);
```

### AddTrueTypeFont

Loads an installed TrueType font and returns its font index for TsgcPDFPage.DrawTextTT.

```pascal
function AddTrueTypeFont(const AFontName: TsgcPDFWideString; ABold, AItalic: Boolean): Integer;
```

```cpp
int __fastcall AddTrueTypeFont(const TsgcPDFWideString AFontName, bool ABold, bool AItalic);
```

### ExtractTextW

Text of a page as Unicode.

```pascal
function ExtractTextW(APageIndex: Integer): TsgcPDFWideString;
```

```cpp
TsgcPDFWideString __fastcall ExtractTextW(int APageIndex);
```

### TextWidthTT

Width in points of a text drawn with a TrueType font.

```pascal
function TextWidthTT(const AText: TsgcPDFWideString; AFontIndex: Integer; AFontSize: Double; ADirection: TsgcPDFTextDirection = ptdAuto): Double;
```

```cpp
double __fastcall TextWidthTT(const TsgcPDFWideString AText, int AFontIndex, double AFontSize, TsgcPDFTextDirection ADirection = ptdAuto);
```

### GetFontMetricsTT

Metrics of a TrueType font at a size. See Text and Fonts.

```pascal
function GetFontMetricsTT(AFontIndex: Integer; AFontSize: Double): TsgcPDFFontMetrics;
```

```cpp
TsgcPDFFontMetrics __fastcall GetFontMetricsTT(int AFontIndex, double AFontSize);
```

### TextHeightTT

Height in points of a TrueType font at a size: Ascender minus Descender.

```pascal
function TextHeightTT(AFontIndex: Integer; AFontSize: Double): Double;
```

```cpp
double __fastcall TextHeightTT(int AFontIndex, double AFontSize);
```

### FindText

True when the page contains the text.

```pascal
function FindText(APageIndex: Integer; const AText: TsgcPDFWideString): Boolean;
```

```cpp
bool __fastcall FindText(int APageIndex, const TsgcPDFWideString AText);
```

### SetOutputIntent

Sets the PDF/X output intent of the catalog, with an optional embedded ICC profile. See PDF/X Output Intent.

```pascal
procedure SetOutputIntent(const AOutputConditionIdentifier, AInfo, ARegistryName: string; AICCProfile: TStream = nil; const ASubtype: string = 'GTS_PDFX');
```

```cpp
void __fastcall SetOutputIntent(const UnicodeString AOutputConditionIdentifier, const UnicodeString AInfo, const UnicodeString ARegistryName, TStream * AICCProfile = nil, const UnicodeString ASubtype = 'GTS_PDFX');
```

### ClearOutputIntent

Removes the output intent set with SetOutputIntent and, on the next full save, the output intents loaded from the source file. SetOutputIntent called afterwards works as before.

```pascal
procedure ClearOutputIntent;
```

```cpp
void __fastcall ClearOutputIntent();
```

