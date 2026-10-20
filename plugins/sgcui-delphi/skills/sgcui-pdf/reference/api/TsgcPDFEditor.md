# TsgcPDFEditor

unit: sgcPDF_Editor

Add `sgcPDF_Editor` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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
function ExtractText(APageIndex: Integer): TsgcPDFAnsiString;
function ExtractAllText: TsgcPDFAnsiString;
procedure AddHeaderText(const AText: TsgcPDFAnsiString; AFont: TsgcPDFStandardFont; AFontSize: Double);
procedure AddFooterText(const AText: TsgcPDFAnsiString; AFont: TsgcPDFStandardFont; AFontSize: Double);
procedure AddPageNumbers(AFont: TsgcPDFStandardFont; AFontSize: Double; const AFormat: TsgcPDFAnsiString);
procedure AddTextAnnotation(APageIndex: Integer; ALeft, ABottom, ARight, ATop: Double; const AText: TsgcPDFWideString);
procedure AddLinkAnnotation(APageIndex: Integer; ALeft, ABottom, ARight, ATop: Double; ADestPage: Integer);
procedure AddHighlightAnnotation(APageIndex: Integer; const AQuadPoints: array of Double);
procedure AddBookmark(const ATitle: TsgcPDFWideString; APageIndex: Integer);
function AddBookmarkChild(AParent: TsgcPDFBookmarkItem; const ATitle: TsgcPDFWideString; APageIndex: Integer) : TsgcPDFBookmarkItem;
procedure AddImageToPage(APageIndex: Integer; const AImageFile: string; X, Y, W, H: Double);
procedure SetEncryption(AMethod: TsgcPDFEncryptionMethod; const AUserPassword, AOwnerPassword: TsgcPDFAnsiString);
procedure AddEncryptionRecipient(const ACertificate: TBytes; APermissions: TsgcPDFPermissions);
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
void __fastcall AddEncryptionRecipient(const System::DynamicArray<System::Byte> ACertificate, TsgcPDFPermissions APermissions);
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

