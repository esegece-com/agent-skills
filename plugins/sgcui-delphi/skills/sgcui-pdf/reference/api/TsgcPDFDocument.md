# TsgcPDFDocument

unit: sgcPDF_Document

Add `sgcPDF_Document` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Info: TsgcPDFDocumentInfo (read-only)` | [TsgcPDFDocumentInfo](../types/TsgcPDFDocumentInfo.md) | `__property TsgcPDFDocumentInfo * Info /* read-only */;` |
| `ViewerPreferences: TsgcPDFViewerPreferences (read-only)` | [TsgcPDFViewerPreferences](../types/TsgcPDFViewerPreferences.md) | `__property TsgcPDFViewerPreferences * ViewerPreferences /* read-only */;` |
| `Pages[AIndex: Integer]: TsgcPDFPage (read-only)` | [TsgcPDFPage](../types/TsgcPDFPage.md) | `__property TsgcPDFPage * Pages[AIndex: Integer] /* read-only */;` |
| `IsLoaded: Boolean (read-only)` | `Boolean` | `__property bool IsLoaded /* read-only */;` |
| `Parser: TsgcPDFParser (read-only)` | [TsgcPDFParser](../types/TsgcPDFParser.md) | `__property TsgcPDFParser * Parser /* read-only */;` |
| `MemoryThreshold: Int64` | `Int64` | `__property long long MemoryThreshold;` |
| `Bookmarks: TsgcPDFBookmarks (read-only)` | [TsgcPDFBookmarks](../types/TsgcPDFBookmarks.md) | `__property TsgcPDFBookmarks * Bookmarks /* read-only */;` |
| `Annotations: TsgcPDFAnnotationManager (read-only)` | [TsgcPDFAnnotationManager](../types/TsgcPDFAnnotationManager.md) | `__property TsgcPDFAnnotationManager * Annotations /* read-only */;` |
| `AcroForm: TsgcPDFAcroForm (read-only)` | [TsgcPDFAcroForm](../types/TsgcPDFAcroForm.md) | `__property TsgcPDFAcroForm * AcroForm /* read-only */;` |
| `Layers: TsgcPDFLayerManager (read-only)` | [TsgcPDFLayerManager](../types/TsgcPDFLayerManager.md) | `__property TsgcPDFLayerManager * Layers /* read-only */;` |
| `GraphicsResources: TsgcPDFGraphicsResources (read-only)` | [TsgcPDFGraphicsResources](../types/TsgcPDFGraphicsResources.md) | `__property TsgcPDFGraphicsResources * GraphicsResources /* read-only */;` |
| `PDFXVersion: string` | `string` | `__property UnicodeString PDFXVersion;` |
| `PDFALevel: TsgcPDFALevel (read-only)` | [TsgcPDFALevel](../types/TsgcPDFALevel.md) | `__property TsgcPDFALevel PDFALevel /* read-only */;` |
| `Encryption: TsgcPDFEncryptionHandler (read-only)` | [TsgcPDFEncryptionHandler](../types/TsgcPDFEncryptionHandler.md) | `__property TsgcPDFEncryptionHandler * Encryption /* read-only */;` |
| `Attachments: TsgcPDFAttachments (read-only)` | [TsgcPDFAttachments](../types/TsgcPDFAttachments.md) | `__property TsgcPDFAttachments * Attachments /* read-only */;` |
| `StructureTree: TsgcPDFStructureTree (read-only)` | [TsgcPDFStructureTree](../types/TsgcPDFStructureTree.md) | `__property TsgcPDFStructureTree * StructureTree /* read-only */;` |
| `Tagged: Boolean` | `Boolean` | `__property bool Tagged;` |
| `PDFUA: Boolean` | `Boolean` | `__property bool PDFUA;` |
| `PDFUAPart: TsgcPDFUAPart` | [TsgcPDFUAPart](../types/TsgcPDFUAPart.md) | `__property TsgcPDFUAPart PDFUAPart;` |
| `Version: TsgcPDFAnsiString` | `TsgcPDFAnsiString` | `__property TsgcPDFAnsiString Version;` |
| `CompressObjects: Boolean` | `Boolean` | `__property bool CompressObjects;` |
| `CompressStreams: Boolean` | `Boolean` | `__property bool CompressStreams;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnLoadProgress: TsgcPDFLoadProgressEvent` | [TsgcPDFLoadProgressEvent](../types/TsgcPDFLoadProgressEvent.md) | `__property TsgcPDFLoadProgressEvent OnLoadProgress;` |
| `OnSaveProgress: TsgcPDFSaveProgressEvent` | [TsgcPDFSaveProgressEvent](../types/TsgcPDFSaveProgressEvent.md) | `__property TsgcPDFSaveProgressEvent OnSaveProgress;` |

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
function AddPage: TsgcPDFPage;
function GetPage(AIndex: Integer): TsgcPDFPage;
function PageCount: Integer;
procedure DeletePage(AIndex: Integer);
procedure MovePage(AFromIndex, AToIndex: Integer);
function InsertPage(AIndex: Integer; AWidth, AHeight: Double): TsgcPDFPage;
function ClonePage(AIndex: Integer; AInsertAt: Integer = -1): Integer;
function ClonePages(const ARange: string; AInsertAt: Integer = -1): Integer;
procedure DeletePages(const ARange: string);
procedure AppendDocument(ADoc: TsgcPDFDocument);
function AddPageAsForm(ASource: TsgcPDFDocument; APageIndex: Integer) : Integer;
function GetFormBBox(AFormIndex: Integer): TsgcPDFRect;
function FormCount: Integer;
function ExtractText(APageIndex: Integer): TsgcPDFAnsiString;
function GetPageContentStream(APageIndex: Integer): TBytes;
procedure SetEncryption(AMethod: TsgcPDFEncryptionMethod; const AUserPassword, AOwnerPassword: TsgcPDFAnsiString);
procedure SetPassword(const APassword: TsgcPDFAnsiString);
procedure AddEncryptionRecipient(const ACertificate: TBytes; APermissions: TsgcPDFPermissions);
procedure AddEncryptionRecipientFromStore(const ACertificateId: string; APermissions: TsgcPDFPermissions; const AStoreName: string = 'MY');
procedure SetCertificateEncryption(AMethod: TsgcPDFEncryptionMethod);
procedure SetDecryptionCertificate(const APFXFileName: string; const APassword: TsgcPDFWideString);
procedure SetDecryptionCertificateFromStore(const AStoreName : string = 'MY');
procedure SetPDFALevel(ALevel: TsgcPDFALevel);
function AddImage(const AFileName: string): Integer;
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
function GetFontMetricsTT(AFontIndex: Integer; AFontSize: Double) : TsgcPDFFontMetrics;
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
TsgcPDFPage * __fastcall AddPage();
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
TsgcPDFRect __fastcall GetFormBBox(int AFormIndex);
int __fastcall FormCount();
TsgcPDFAnsiString __fastcall ExtractText(int APageIndex);
System::DynamicArray<System::Byte> __fastcall GetPageContentStream(int APageIndex);
void __fastcall SetEncryption(TsgcPDFEncryptionMethod AMethod, const TsgcPDFAnsiString AUserPassword, const TsgcPDFAnsiString AOwnerPassword);
void __fastcall SetPassword(const TsgcPDFAnsiString APassword);
void __fastcall AddEncryptionRecipient(const System::DynamicArray<System::Byte> ACertificate, TsgcPDFPermissions APermissions);
void __fastcall AddEncryptionRecipientFromStore(const UnicodeString ACertificateId, TsgcPDFPermissions APermissions, const UnicodeString AStoreName = 'MY');
void __fastcall SetCertificateEncryption(TsgcPDFEncryptionMethod AMethod);
void __fastcall SetDecryptionCertificate(const UnicodeString APFXFileName, const TsgcPDFWideString APassword);
void __fastcall SetDecryptionCertificateFromStore(const UnicodeString AStoreName = 'MY');
void __fastcall SetPDFALevel(TsgcPDFALevel ALevel);
int __fastcall AddImage(const UnicodeString AFileName);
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

