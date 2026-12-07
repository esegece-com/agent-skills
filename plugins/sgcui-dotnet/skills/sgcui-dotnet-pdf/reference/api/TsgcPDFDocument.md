# TsgcPDFDocument

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF
host: none (model, shared by every host)
delphi: TsgcPDFDocument (unit sgcPDF_Document)

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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

```csharp
static void CreateHelloPDF(string AFileName)
{
  using (TsgcPDFDocument oPDF = new TsgcPDFDocument())
  {
    oPDF.Info.Title = "Hello sgcPDF";
    oPDF.Info.Author = "eSeGeCe";
    // A4 portrait: 595 x 842 points, origin at the bottom left corner
    TsgcPDFPage oPage = oPDF.AddPage(595, 842);
    oPage.DrawTextColor("Hello sgcPDF", 50, 780, TsgcPDFStandardFont.sfHelveticaBold, 24, 0, 0.2, 0.6);
    oPage.DrawLine(50, 770, 545, 770, 1.5);
    oPage.DrawText("A PDF written in pure Pascal.", 50, 740, TsgcPDFStandardFont.sfHelvetica, 12);
    oPage.DrawRectangle(40, 40, 515, 762, 1.0);
    oPDF.SaveToFile(AFileName);
  }
}
```

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcPDFAcroForm AcroForm { get; }` | [TsgcPDFAcroForm](../types/TsgcPDFAcroForm.md) | Interactive form fields. See Forms. |
| `TsgcPDFAnnotationManager Annotations { get; }` | [TsgcPDFAnnotationManager](../types/TsgcPDFAnnotationManager.md) | Annotations of all pages. See Annotations. |
| `TsgcPDFAttachments Attachments { get; }` | [TsgcPDFAttachments](../types/TsgcPDFAttachments.md) | |
| `TsgcPDFBookmarks Bookmarks { get; }` | [TsgcPDFBookmarks](../types/TsgcPDFBookmarks.md) | Document outline. See Bookmarks. |
| `bool CompressObjects { get; set; }` | `bool` | |
| `TsgcPDFEncryptionHandler Encryption { get; }` | [TsgcPDFEncryptionHandler](../types/TsgcPDFEncryptionHandler.md) | |
| `TsgcPDFGraphicsResources GraphicsResources { get; }` | [TsgcPDFGraphicsResources](../types/TsgcPDFGraphicsResources.md) | Transparency states, gradients and patterns. |
| `TsgcPDFDocumentInfo Info { get; }` | [TsgcPDFDocumentInfo](../types/TsgcPDFDocumentInfo.md) | Title, Author, Subject, Keywords, Creator, Producer and custom properties. See Custom Properties. |
| `bool IsLoaded { get; }` | `bool` | True after a document was loaded. |
| `TsgcPDFPage this[int AIndex] { get; }` | [TsgcPDFPage](../types/TsgcPDFPage.md) | |
| `TsgcPDFLayerManager Layers { get; }` | [TsgcPDFLayerManager](../types/TsgcPDFLayerManager.md) | Optional content groups. See Layers. |
| `long MemoryThreshold { get; set; }` | `long` | |
| `TsgcPDFLoadProgressEvent OnLoadProgress { get; set; }` | [TsgcPDFLoadProgressEvent](../types/TsgcPDFLoadProgressEvent.md) | Reports the progress of LoadFromFile, LoadFromStream and LoadFromBytes. **plsParse** is called with 0 of 1 before and 1 of 1 after the cross-reference is read. **plsPages** reports the pages read of the /Count of the page tree, at most about 100 times; ATotal is 0 when the file does not give the count. **plsAnnotations** reports the pages scanned for annotations of the page count, and **plsDone** is called with 1 of 1 at the end. Set ACancel to True to stop the load: EAbort is raised (OperationCanceledException in .NET) and the document is left empty, with no pages and IsLoaded False. |
| `TsgcPDFSaveProgressEvent OnSaveProgress { get; set; }` | [TsgcPDFSaveProgressEvent](../types/TsgcPDFSaveProgressEvent.md) | Reports the progress of a full save (SaveToFile, SaveToStream): APosition counts the pages and form XObjects built so far out of ATotal. Set ACancel to True to abandon the save, which raises EAbort. |
| `TsgcPDFALevel PDFALevel { get; }` | [TsgcPDFALevel](../types/TsgcPDFALevel.md) | The PDF/A level set with SetPDFALevel. |
| `bool PDFUA { get; set; }` | `bool` | |
| `TsgcPDFUAPart PDFUAPart { get; set; }` | [TsgcPDFUAPart](../types/TsgcPDFUAPart.md) | |
| `string PDFXVersion { get; set; }` | `string` | PDF/X version, such as 'PDF/X-4'. Written as /GTS_PDFXVersion in the document information and as the XMP property pdfxid:GTS_PDFXVersion in the catalog /Metadata. For X-4 versions /Trapped /False is also written in the information, unless the source file had a /Trapped value. Empty writes none. |
| `TsgcPDFParser Parser { get; }` | [TsgcPDFParser](../types/TsgcPDFParser.md) | The parser of a loaded document, used by the text extractor, the validator and the renderer. |
| `TsgcPDFStructureTree StructureTree { get; }` | [TsgcPDFStructureTree](../types/TsgcPDFStructureTree.md) | |
| `bool Tagged { get; set; }` | `bool` | |
| `string Version { get; set; }` | `string` | PDF version written in the file header. |
| `TsgcPDFViewerPreferences ViewerPreferences { get; }` | [TsgcPDFViewerPreferences](../types/TsgcPDFViewerPreferences.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void AddEncryptionRecipient(byte[] ACertificate, TsgcPDFPermissions APermissions)` | `void` | |
| `void AddEncryptionRecipient(string ACertificateFile, TsgcPDFPermissions APermissions)` | `void` | |
| `void AddEncryptionRecipientFromStore(string ACertificateId, TsgcPDFPermissions APermissions, string AStoreName)` | `void` | |
| `int AddImage(string AFileName)` | `int` | Loads a JPEG, PNG or BMP file and returns its image index. |
| `int AddImage(string AFileName, int APageIndex)` | `int` | Loads a JPEG, PNG or BMP file and returns its image index. |
| `int AddImageFromStream(Stream AStream)` | `int` | Same as AddImage, from a stream. |
| `int AddImageObject(TsgcPDFImage AImage)` | `int` | |
| `TsgcPDFPage AddPage()` | [TsgcPDFPage](../types/TsgcPDFPage.md) | Adds an A4 page (595 x 842 points). |
| `TsgcPDFPage AddPage(double AWidth, double AHeight)` | [TsgcPDFPage](../types/TsgcPDFPage.md) | Adds an A4 page (595 x 842 points). |
| `int AddPageAsForm(TsgcPDFDocument ASource, int APageIndex)` | `int` | Captures a page of ASource (another document or this one) as a form XObject for TsgcPDFPage.DrawForm and returns its index. The form BBox is the CropBox. Overloads take ABox: TsgcPDFPageBox (the box as defined in the file, so ppbBleedBox keeps the bleed), const ARect: TsgcPDFRect (any rectangle of the page), and AIncludeAnnotations: Boolean (draws the printable annotations into the form). See Imposition. |
| `int AddPageAsForm(TsgcPDFDocument ASource, int APageIndex, bool AIncludeAnnotations)` | `int` | Captures a page of ASource (another document or this one) as a form XObject for TsgcPDFPage.DrawForm and returns its index. The form BBox is the CropBox. Overloads take ABox: TsgcPDFPageBox (the box as defined in the file, so ppbBleedBox keeps the bleed), const ARect: TsgcPDFRect (any rectangle of the page), and AIncludeAnnotations: Boolean (draws the printable annotations into the form). See Imposition. |
| `int AddPageAsForm(TsgcPDFDocument ASource, int APageIndex, TsgcPDFPageBox ABox)` | `int` | Captures a page of ASource (another document or this one) as a form XObject for TsgcPDFPage.DrawForm and returns its index. The form BBox is the CropBox. Overloads take ABox: TsgcPDFPageBox (the box as defined in the file, so ppbBleedBox keeps the bleed), const ARect: TsgcPDFRect (any rectangle of the page), and AIncludeAnnotations: Boolean (draws the printable annotations into the form). See Imposition. |
| `int AddPageAsForm(TsgcPDFDocument ASource, int APageIndex, TsgcPDFPageBox ABox, bool AIncludeAnnotations)` | `int` | Captures a page of ASource (another document or this one) as a form XObject for TsgcPDFPage.DrawForm and returns its index. The form BBox is the CropBox. Overloads take ABox: TsgcPDFPageBox (the box as defined in the file, so ppbBleedBox keeps the bleed), const ARect: TsgcPDFRect (any rectangle of the page), and AIncludeAnnotations: Boolean (draws the printable annotations into the form). See Imposition. |
| `int AddPageAsForm(TsgcPDFDocument ASource, int APageIndex, TsgcPDFRect ARect)` | `int` | Captures a page of ASource (another document or this one) as a form XObject for TsgcPDFPage.DrawForm and returns its index. The form BBox is the CropBox. Overloads take ABox: TsgcPDFPageBox (the box as defined in the file, so ppbBleedBox keeps the bleed), const ARect: TsgcPDFRect (any rectangle of the page), and AIncludeAnnotations: Boolean (draws the printable annotations into the form). See Imposition. |
| `int AddPageAsForm(TsgcPDFDocument ASource, int APageIndex, TsgcPDFRect ARect, bool AIncludeAnnotations)` | `int` | Captures a page of ASource (another document or this one) as a form XObject for TsgcPDFPage.DrawForm and returns its index. The form BBox is the CropBox. Overloads take ABox: TsgcPDFPageBox (the box as defined in the file, so ppbBleedBox keeps the bleed), const ARect: TsgcPDFRect (any rectangle of the page), and AIncludeAnnotations: Boolean (draws the printable annotations into the form). See Imposition. |
| `int AddTrueTypeFont(string AFontName, bool ABold, bool AItalic)` | `int` | Loads an installed TrueType font and returns its font index for TsgcPDFPage.DrawTextTT. |
| `int AddTrueTypeFontFromBytes(byte[] AData)` | `int` | |
| `int AddTrueTypeFontFromFile(string AFileName)` | `int` | |
| `int AddTrueTypeFontFromStream(Stream AStream)` | `int` | |
| `void AppendDocument(TsgcPDFDocument ADoc)` | `void` | Appends the pages of another document. |
| `TsgcPDFArray BuildPageAnnotations(int APageIndex)` | [TsgcPDFArray](../types/TsgcPDFArray.md) | |
| `void ClearOutputIntent()` | `void` | Removes the output intent set with SetOutputIntent and, on the next full save, the output intents loaded from the source file. SetOutputIntent called afterwards works as before. |
| `int ClonePage(int AIndex, int AInsertAt)` | `int` | Duplicates a page as an editable page: content, resources, page boxes, Rotate, UserUnit and annotations (not form field widgets). AInsertAt -1 appends. Returns the new index. |
| `int ClonePages(string ARange, int AInsertAt)` | `int` | Clones the pages of a 1 based page range, such as '1,3,5-9', in the given order. Returns the index of the first clone, -1 when none. |
| `void DeletePage(int AIndex)` | `void` | Removes a page. |
| `void DeletePages(string ARange)` | `void` | Deletes the pages of a 1 based page range, such as '2-3,7'. |
| `string ExtractText(int APageIndex)` | `string` | Text of a page as AnsiString. |
| `string ExtractTextW(int APageIndex)` | `string` | Text of a page as Unicode. |
| `bool FindText(int APageIndex, string AText)` | `bool` | True when the page contains the text. |
| `int FindTrueTypeFont(string AFamilyName, bool ABold, bool AItalic)` | `int` | |
| `int FormCount()` | `int` | Number of forms added with AddPageAsForm. |
| `TsgcPDFRect GetFormBBox(int AFormIndex)` | [TsgcPDFRect](../types/TsgcPDFRect.md) | Bounding box of a form in its own space, after the /Rotate of the source page. |
| `TsgcPDFPage GetPage(int AIndex)` | [TsgcPDFPage](../types/TsgcPDFPage.md) | Returns a page (default property). |
| `byte[] GetPageContentStream(int APageIndex)` | `byte[]` | The decoded content stream of a page. |
| `TsgcTrueTypeFont GetTrueTypeFont(int AFontIndex)` | [TsgcTrueTypeFont](../types/TsgcTrueTypeFont.md) | |
| `string ImageResourceName(int AImageIndex)` | `string` | |
| `TsgcPDFPage InsertPage(int AIndex, double AWidth, double AHeight)` | [TsgcPDFPage](../types/TsgcPDFPage.md) | Inserts a page at a position. |
| `void LoadFromBytes(byte[] AData)` | `void` | Loads a PDF from memory. |
| `void LoadFromFile(string AFileName)` | `void` | Loads a PDF file. Call SetPassword first for encrypted files. |
| `void LoadFromStream(Stream AStream)` | `void` | Loads a PDF from a stream. |
| `void MovePage(int AFromIndex, int AToIndex)` | `void` | |
| `int PageCount()` | `int` | Number of pages. |
| `void SaveIncremental(Stream AStream)` | `void` | |
| `void SaveIncremental(string AFileName)` | `void` | |
| `void SaveToFile(string AFileName)` | `void` | Writes the document to a file. |
| `void SaveToStream(Stream AStream)` | `void` | Writes the document to a stream. |
| `void SaveToStreamUnencrypted(Stream AStream)` | `void` | |
| `void SetCertificateEncryption(TsgcPDFEncryptionMethod AMethod)` | `void` | |
| `void SetDecryptionCertificate(string APFXFileName, string APassword)` | `void` | |
| `void SetDecryptionCertificate(byte[] APFX, string APassword)` | `void` | |
| `void SetDecryptionCertificateFromStore(string AStoreName)` | `void` | |
| `void SetEncryption(TsgcPDFEncryptionMethod AMethod, string AUserPassword, string AOwnerPassword)` | `void` | Encrypts the document when it is saved. |
| `void SetEncryption(TsgcPDFEncryptionMethod AMethod, string AUserPassword, string AOwnerPassword, TsgcPDFPermissions APermissions)` | `void` | Encrypts the document when it is saved. |
| `void SetOutputIntent(string AOutputConditionIdentifier, string AInfo, string ARegistryName, Stream AICCProfile, string ASubtype)` | `void` | Sets the PDF/X output intent of the catalog, with an optional embedded ICC profile. See PDF/X Output Intent. |
| `void SetPDFALevel(TsgcPDFALevel ALevel)` | `void` | Saves the document as PDF/A-1b, PDF/A-2b or PDF/A-3b. |
| `void SetPassword(string APassword)` | `void` | Password used to open an encrypted file. Call it before LoadFromFile. |
| `double TextWidthTT(string AText, int AFontIndex, double AFontSize, TsgcPDFTextDirection ADirection)` | `double` | Width in points of a text drawn with a TrueType font. |
| `string TrueTypeFontResourceName(int AFontIndex)` | `string` | |

