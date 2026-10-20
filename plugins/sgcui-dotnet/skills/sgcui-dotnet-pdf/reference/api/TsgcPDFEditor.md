# TsgcPDFEditor

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF
host: none (model, shared by every host)
delphi: TsgcPDFEditor (unit sgcPDF_Editor)

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcPDFDocument Document { get; }` | `TsgcPDFDocument` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddBlankPage()` | `void` |
| `void AddBlankPage(double AWidth, double AHeight)` | `void` |
| `void AddBookmark(string ATitle, int APageIndex)` | `void` |
| `TsgcPDFBookmarkItem AddBookmarkChild(TsgcPDFBookmarkItem AParent, string ATitle, int APageIndex)` | [TsgcPDFBookmarkItem](../types/TsgcPDFBookmarkItem.md) |
| `void AddEncryptionRecipient(byte[] ACertificate, TsgcPDFPermissions APermissions)` | `void` |
| `void AddEncryptionRecipient(string ACertificateFile, TsgcPDFPermissions APermissions)` | `void` |
| `void AddEncryptionRecipientFromStore(string ACertificateId, TsgcPDFPermissions APermissions, string AStoreName)` | `void` |
| `void AddFooterText(string AText, TsgcPDFStandardFont AFont, double AFontSize)` | `void` |
| `void AddHeaderText(string AText, TsgcPDFStandardFont AFont, double AFontSize)` | `void` |
| `void AddHighlightAnnotation(int APageIndex, double[] AQuadPoints)` | `void` |
| `void AddImageToPage(int APageIndex, string AImageFile, double X, double Y, double W, double H)` | `void` |
| `void AddLine(int APageIndex, double X1, double Y1, double X2, double Y2, double ALineWidth)` | `void` |
| `void AddLinkAnnotation(int APageIndex, double ALeft, double ABottom, double ARight, double ATop, int ADestPage)` | `void` |
| `void AddPageNumbers(TsgcPDFStandardFont AFont, double AFontSize, string AFormat)` | `void` |
| `void AddRectangle(int APageIndex, double X, double Y, double W, double H, double ALineWidth)` | `void` |
| `void AddRectangleFill(int APageIndex, double X, double Y, double W, double H, double R, double G, double B)` | `void` |
| `void AddText(int APageIndex, string AText, double X, double Y, TsgcPDFStandardFont AFont, double AFontSize)` | `void` |
| `void AddTextAnnotation(int APageIndex, double ALeft, double ABottom, double ARight, double ATop, string AText)` | `void` |
| `void AddTextColor(int APageIndex, string AText, double X, double Y, TsgcPDFStandardFont AFont, double AFontSize, double R, double G, double B)` | `void` |
| `void AddTransparentText(int APageIndex, string AText, double X, double Y, TsgcPDFStandardFont AFont, double AFontSize, double AOpacity)` | `void` |
| `void AddWatermark(int APageIndex, TsgcPDFWatermarkOptions AOptions)` | `void` |
| `void AddWatermarkAllPages(TsgcPDFWatermarkOptions AOptions)` | `void` |
| `void ConvertTextToOutlines()` | `void` |
| `void ConvertToPDFA(TsgcPDFALevel ALevel)` | `void` |
| `void DeletePage(int AIndex)` | `void` |
| `void ExportFDF(string AFileName, string ASourceFile)` | `void` |
| `void ExportXFDF(string AFileName, string ASourceFile)` | `void` |
| `string ExtractAllText()` | `string` |
| `void ExtractPages(int AFromIndex, int AToIndex, string AOutputFileName)` | `void` |
| `void ExtractPages(string ARange, string AOutputFileName)` | `void` |
| `string ExtractText(int APageIndex)` | `string` |
| `string ExtractTextUnicode(int APageIndex)` | `string` |
| `void FillFormField(string AFieldName, string AValue)` | `void` |
| `void FlattenForm()` | `void` |
| `int ImportFDF(string AFileName)` | `int` |
| `int ImportXFDF(string AFileName)` | `int` |
| `void LoadFromFile(string AFileName)` | `void` |
| `void MergeFrom(string AFileName)` | `void` |
| `void MovePage(int AFromIndex, int AToIndex)` | `void` |
| `void RotatePage(int AIndex, int ADegrees)` | `void` |
| `void SaveToFile(string AFileName)` | `void` |
| `bool SearchText(int APageIndex, string AText)` | `bool` |
| `void SetCertificateEncryption(TsgcPDFEncryptionMethod AMethod)` | `void` |
| `void SetEncryption(TsgcPDFEncryptionMethod AMethod, string AUserPassword, string AOwnerPassword)` | `void` |
| `void SignDocument(string AOutputFile, string ACertSubjectName, string AReason, string ALocation)` | `void` |

