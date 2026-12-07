# TsgcPDFDocument

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF

## Properties

| Property | Type |
| --- | --- |
| `TsgcPDFAcroForm AcroForm { get; }` | `TsgcPDFAcroForm` |
| `TsgcPDFAnnotationManager Annotations { get; }` | `TsgcPDFAnnotationManager` |
| `TsgcPDFAttachments Attachments { get; }` | `TsgcPDFAttachments` |
| `TsgcPDFBookmarks Bookmarks { get; }` | `TsgcPDFBookmarks` |
| `bool CompressObjects { get; set; }` | `bool` |
| `TsgcPDFEncryptionHandler Encryption { get; }` | `TsgcPDFEncryptionHandler` |
| `TsgcPDFGraphicsResources GraphicsResources { get; }` | `TsgcPDFGraphicsResources` |
| `TsgcPDFDocumentInfo Info { get; }` | `TsgcPDFDocumentInfo` |
| `bool IsLoaded { get; }` | `bool` |
| `TsgcPDFPage this[int AIndex] { get; }` | `TsgcPDFPage` |
| `TsgcPDFLayerManager Layers { get; }` | `TsgcPDFLayerManager` |
| `long MemoryThreshold { get; set; }` | `long` |
| `TsgcPDFLoadProgressEvent OnLoadProgress { get; set; }` | [TsgcPDFLoadProgressEvent](TsgcPDFLoadProgressEvent.md) |
| `TsgcPDFSaveProgressEvent OnSaveProgress { get; set; }` | `TsgcPDFSaveProgressEvent` |
| `TsgcPDFALevel PDFALevel { get; }` | `TsgcPDFALevel` |
| `bool PDFUA { get; set; }` | `bool` |
| `TsgcPDFUAPart PDFUAPart { get; set; }` | `TsgcPDFUAPart` |
| `string PDFXVersion { get; set; }` | `string` |
| `TsgcPDFParser Parser { get; }` | `TsgcPDFParser` |
| `TsgcPDFStructureTree StructureTree { get; }` | `TsgcPDFStructureTree` |
| `bool Tagged { get; set; }` | `bool` |
| `string Version { get; set; }` | `string` |
| `TsgcPDFViewerPreferences ViewerPreferences { get; }` | `TsgcPDFViewerPreferences` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddEncryptionRecipient(byte[] ACertificate, TsgcPDFPermissions APermissions)` | `void` |
| `void AddEncryptionRecipient(string ACertificateFile, TsgcPDFPermissions APermissions)` | `void` |
| `void AddEncryptionRecipientFromStore(string ACertificateId, TsgcPDFPermissions APermissions, string AStoreName)` | `void` |
| `int AddImage(string AFileName)` | `int` |
| `int AddImage(string AFileName, int APageIndex)` | `int` |
| `int AddImageFromStream(Stream AStream)` | `int` |
| `int AddImageObject(TsgcPDFImage AImage)` | `int` |
| `TsgcPDFPage AddPage()` | `TsgcPDFPage` |
| `TsgcPDFPage AddPage(double AWidth, double AHeight)` | `TsgcPDFPage` |
| `int AddPageAsForm(TsgcPDFDocument ASource, int APageIndex)` | `int` |
| `int AddPageAsForm(TsgcPDFDocument ASource, int APageIndex, bool AIncludeAnnotations)` | `int` |
| `int AddPageAsForm(TsgcPDFDocument ASource, int APageIndex, TsgcPDFPageBox ABox)` | `int` |
| `int AddPageAsForm(TsgcPDFDocument ASource, int APageIndex, TsgcPDFPageBox ABox, bool AIncludeAnnotations)` | `int` |
| `int AddPageAsForm(TsgcPDFDocument ASource, int APageIndex, TsgcPDFRect ARect)` | `int` |
| `int AddPageAsForm(TsgcPDFDocument ASource, int APageIndex, TsgcPDFRect ARect, bool AIncludeAnnotations)` | `int` |
| `int AddTrueTypeFont(string AFontName, bool ABold, bool AItalic)` | `int` |
| `int AddTrueTypeFontFromBytes(byte[] AData)` | `int` |
| `int AddTrueTypeFontFromFile(string AFileName)` | `int` |
| `int AddTrueTypeFontFromStream(Stream AStream)` | `int` |
| `void AppendDocument(TsgcPDFDocument ADoc)` | `void` |
| `TsgcPDFArray BuildPageAnnotations(int APageIndex)` | `TsgcPDFArray` |
| `void ClearOutputIntent()` | `void` |
| `int ClonePage(int AIndex, int AInsertAt)` | `int` |
| `int ClonePages(string ARange, int AInsertAt)` | `int` |
| `void DeletePage(int AIndex)` | `void` |
| `void DeletePages(string ARange)` | `void` |
| `string ExtractText(int APageIndex)` | `string` |
| `string ExtractTextW(int APageIndex)` | `string` |
| `bool FindText(int APageIndex, string AText)` | `bool` |
| `int FindTrueTypeFont(string AFamilyName, bool ABold, bool AItalic)` | `int` |
| `int FormCount()` | `int` |
| `TsgcPDFRect GetFormBBox(int AFormIndex)` | [TsgcPDFRect](TsgcPDFRect.md) |
| `TsgcPDFPage GetPage(int AIndex)` | `TsgcPDFPage` |
| `byte[] GetPageContentStream(int APageIndex)` | `byte[]` |
| `TsgcTrueTypeFont GetTrueTypeFont(int AFontIndex)` | `TsgcTrueTypeFont` |
| `string ImageResourceName(int AImageIndex)` | `string` |
| `TsgcPDFPage InsertPage(int AIndex, double AWidth, double AHeight)` | `TsgcPDFPage` |
| `void LoadFromBytes(byte[] AData)` | `void` |
| `void LoadFromFile(string AFileName)` | `void` |
| `void LoadFromStream(Stream AStream)` | `void` |
| `void MovePage(int AFromIndex, int AToIndex)` | `void` |
| `int PageCount()` | `int` |
| `void SaveIncremental(Stream AStream)` | `void` |
| `void SaveIncremental(string AFileName)` | `void` |
| `void SaveToFile(string AFileName)` | `void` |
| `void SaveToStream(Stream AStream)` | `void` |
| `void SaveToStreamUnencrypted(Stream AStream)` | `void` |
| `void SetCertificateEncryption(TsgcPDFEncryptionMethod AMethod)` | `void` |
| `void SetDecryptionCertificate(string APFXFileName, string APassword)` | `void` |
| `void SetDecryptionCertificate(byte[] APFX, string APassword)` | `void` |
| `void SetDecryptionCertificateFromStore(string AStoreName)` | `void` |
| `void SetEncryption(TsgcPDFEncryptionMethod AMethod, string AUserPassword, string AOwnerPassword)` | `void` |
| `void SetEncryption(TsgcPDFEncryptionMethod AMethod, string AUserPassword, string AOwnerPassword, TsgcPDFPermissions APermissions)` | `void` |
| `void SetOutputIntent(string AOutputConditionIdentifier, string AInfo, string ARegistryName, Stream AICCProfile, string ASubtype)` | `void` |
| `void SetPDFALevel(TsgcPDFALevel ALevel)` | `void` |
| `void SetPassword(string APassword)` | `void` |
| `double TextWidthTT(string AText, int AFontIndex, double AFontSize, TsgcPDFTextDirection ADirection)` | `double` |
| `string TrueTypeFontResourceName(int AFontIndex)` | `string` |

