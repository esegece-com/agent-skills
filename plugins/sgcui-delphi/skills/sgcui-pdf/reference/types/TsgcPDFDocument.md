# TsgcPDFDocument

kind: class
unit: sgcPDF_Document

## Properties

| Delphi | Type |
| --- | --- |
| `Info: TsgcPDFDocumentInfo (read-only)` | [TsgcPDFDocumentInfo](./TsgcPDFDocumentInfo.md) |
| `ViewerPreferences: TsgcPDFViewerPreferences (read-only)` | [TsgcPDFViewerPreferences](./TsgcPDFViewerPreferences.md) |
| `Pages[AIndex: Integer]: TsgcPDFPage (read-only)` | [TsgcPDFPage](./TsgcPDFPage.md) |
| `IsLoaded: Boolean (read-only)` | `Boolean` |
| `Parser: TsgcPDFParser (read-only)` | [TsgcPDFParser](./TsgcPDFParser.md) |
| `MemoryThreshold: Int64` | `Int64` |
| `Bookmarks: TsgcPDFBookmarks (read-only)` | [TsgcPDFBookmarks](./TsgcPDFBookmarks.md) |
| `Annotations: TsgcPDFAnnotationManager (read-only)` | [TsgcPDFAnnotationManager](./TsgcPDFAnnotationManager.md) |
| `AcroForm: TsgcPDFAcroForm (read-only)` | [TsgcPDFAcroForm](./TsgcPDFAcroForm.md) |
| `Layers: TsgcPDFLayerManager (read-only)` | [TsgcPDFLayerManager](./TsgcPDFLayerManager.md) |
| `GraphicsResources: TsgcPDFGraphicsResources (read-only)` | [TsgcPDFGraphicsResources](./TsgcPDFGraphicsResources.md) |
| `PDFXVersion: string` | `string` |
| `PDFALevel: TsgcPDFALevel (read-only)` | [TsgcPDFALevel](./TsgcPDFALevel.md) |
| `Encryption: TsgcPDFEncryptionHandler (read-only)` | [TsgcPDFEncryptionHandler](./TsgcPDFEncryptionHandler.md) |
| `Attachments: TsgcPDFAttachments (read-only)` | [TsgcPDFAttachments](./TsgcPDFAttachments.md) |
| `StructureTree: TsgcPDFStructureTree (read-only)` | [TsgcPDFStructureTree](./TsgcPDFStructureTree.md) |
| `Tagged: Boolean` | `Boolean` |
| `PDFUA: Boolean` | `Boolean` |
| `PDFUAPart: TsgcPDFUAPart` | [TsgcPDFUAPart](./TsgcPDFUAPart.md) |
| `Version: TsgcPDFAnsiString` | `TsgcPDFAnsiString` |
| `CompressObjects: Boolean` | `Boolean` |
| `CompressStreams: Boolean` | `Boolean` |

## Events

| Delphi | Type |
| --- | --- |
| `OnLoadProgress: TsgcPDFLoadProgressEvent` | [TsgcPDFLoadProgressEvent](./TsgcPDFLoadProgressEvent.md) |
| `OnSaveProgress: TsgcPDFSaveProgressEvent` | [TsgcPDFSaveProgressEvent](./TsgcPDFSaveProgressEvent.md) |

## Methods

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

