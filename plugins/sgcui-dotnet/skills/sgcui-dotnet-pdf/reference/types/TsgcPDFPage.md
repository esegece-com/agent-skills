# TsgcPDFPage

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF

## Properties

| Property | Type |
| --- | --- |
| `TsgcPDFRect ArtBox { get; set; }` | [TsgcPDFRect](TsgcPDFRect.md) |
| `TsgcPDFRect BleedBox { get; set; }` | [TsgcPDFRect](TsgcPDFRect.md) |
| `TsgcPDFContentBuilder Content { get; }` | [TsgcPDFContentBuilder](TsgcPDFContentBuilder.md) |
| `TsgcPDFRect CropBox { get; set; }` | [TsgcPDFRect](TsgcPDFRect.md) |
| `TsgcPDFDocument Document { get; }` | `TsgcPDFDocument` |
| `double Height { get; }` | `double` |
| `TsgcPDFRect MediaBox { get; set; }` | [TsgcPDFRect](TsgcPDFRect.md) |
| `TsgcPDFDictionary PageDict { get; }` | [TsgcPDFDictionary](TsgcPDFDictionary.md) |
| `int PageIndex { get; }` | `int` |
| `int Rotate { get; set; }` | `int` |
| `TsgcPDFPageTagging Tagging { get; }` | [TsgcPDFPageTagging](TsgcPDFPageTagging.md) |
| `TsgcPDFRect TrimBox { get; set; }` | [TsgcPDFRect](TsgcPDFRect.md) |
| `double UserUnit { get; set; }` | `double` |
| `double Width { get; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `string AddDeviceNColorSpace(string[] ANames, double[] ACMYK)` | `string` |
| `string AddRegistrationColorSpace()` | `string` |
| `string AddSeparationColorSpace(string AName, double AC, double AM, double AY, double AK)` | `string` |
| `void DrawBleedMarks(TsgcPDFRect ABleedRect, double AOffset, double ALength, double ALineWidth)` | `void` |
| `void DrawCircle(double CX, double CY, double Radius, double ALineWidth)` | `void` |
| `void DrawCircleFill(double CX, double CY, double Radius, double R, double G, double B)` | `void` |
| `void DrawColorBar(TsgcPDFRect ARect)` | `void` |
| `void DrawCropMarks(TsgcPDFRect ATrimRect, double AOffset, double ALength, double ALineWidth)` | `void` |
| `void DrawForm(int AFormIndex, double X, double Y, double AScaleX, double AScaleY, double ARotation)` | `void` |
| `void DrawForm(int AFormIndex, double X, double Y, double AScaleX, double AScaleY, double ARotation, TsgcPDFRect AClip)` | `void` |
| `void DrawFormInRect(int AFormIndex, TsgcPDFRect ATarget, bool AKeepAspect, double ARotation)` | `void` |
| `void DrawFormMatrix(int AFormIndex, double A, double B, double C, double D, double E, double F)` | `void` |
| `void DrawFormMatrix(int AFormIndex, double A, double B, double C, double D, double E, double F, TsgcPDFRect AClip)` | `void` |
| `void DrawImage(string AImageName, double X, double Y, double W, double H)` | `void` |
| `void DrawImageFile(string AFileName, double X, double Y, double W, double H)` | `void` |
| `void DrawImageFromIndex(int AImageIndex, double X, double Y, double W, double H)` | `void` |
| `void DrawLine(double X1, double Y1, double X2, double Y2, double ALineWidth)` | `void` |
| `void DrawLineColor(double X1, double Y1, double X2, double Y2, double ALineWidth, double R, double G, double B)` | `void` |
| `void DrawLinearGradient(double X, double Y, double W, double H, double R0, double G0, double B0, double R1, double G1, double B1)` | `void` |
| `void DrawRectangle(double X, double Y, double W, double H, double ALineWidth)` | `void` |
| `void DrawRectangleFill(double X, double Y, double W, double H, double R, double G, double B)` | `void` |
| `void DrawRectangleTransparent(double X, double Y, double W, double H, double R, double G, double B, double AOpacity)` | `void` |
| `void DrawRegistrationMark(double X, double Y, double ASize, double ALineWidth)` | `void` |
| `void DrawSlugText(double X, double Y, string AText, double AFontSize)` | `void` |
| `void DrawText(string AText, double X, double Y, TsgcPDFStandardFont AFont, double AFontSize)` | `void` |
| `void DrawText(string AText, double X, double Y)` | `void` |
| `void DrawText(string AText, double X, double Y, TsgcPDFTextDirection ADirection, double[] ADx)` | `void` |
| `void DrawTextColor(string AText, double X, double Y, TsgcPDFStandardFont AFont, double AFontSize, double R, double G, double B)` | `void` |
| `void DrawTextTT(string AText, double X, double Y, int AFontIndex, double AFontSize)` | `void` |
| `void DrawTextTT(string AText, double X, double Y, int AFontIndex, double AFontSize, TsgcPDFTextDirection ADirection)` | `void` |
| `void DrawTextTTColor(string AText, double X, double Y, int AFontIndex, double AFontSize, double R, double G, double B)` | `void` |
| `void DrawTextTTColor(string AText, double X, double Y, int AFontIndex, double AFontSize, double R, double G, double B, TsgcPDFTextDirection ADirection, double[] ADx)` | `void` |
| `TsgcPDFRect GetPageBox(TsgcPDFPageBox ABox)` | [TsgcPDFRect](TsgcPDFRect.md) |
| `TsgcPDFRect GetPageBox(TsgcPDFPageBox ABox, bool AClip)` | [TsgcPDFRect](TsgcPDFRect.md) |
| `bool HasPageBox(TsgcPDFPageBox ABox)` | `bool` |
| `void RestoreState()` | `void` |
| `void SaveState()` | `void` |
| `void SetFillColor(double AGray)` | `void` |
| `void SetFillColor(double R, double G, double B)` | `void` |
| `void SetFillColor(double C, double M, double Y, double K)` | `void` |
| `void SetFillColor(string AColorSpace, double[] AValues)` | `void` |
| `void SetFillSeparation(string ACSName, double ATint)` | `void` |
| `void SetFont(TsgcPDFStandardFont AFont, double ASize)` | `void` |
| `void SetFont(int AFontIndex, double ASize)` | `void` |
| `void SetLineWidth(double AWidth)` | `void` |
| `void SetOpacity(double AOpacity)` | `void` |
| `void SetOverprint(bool AStroke, bool AFill, int AMode)` | `void` |
| `void SetStrokeColor(double AGray)` | `void` |
| `void SetStrokeColor(double R, double G, double B)` | `void` |
| `void SetStrokeColor(double C, double M, double Y, double K)` | `void` |
| `void SetStrokeColor(string AColorSpace, double[] AValues)` | `void` |
| `void SetStrokeSeparation(string ACSName, double ATint)` | `void` |
| `double TextHeight()` | `double` |
| `double TextWidth(string AText)` | `double` |
| `string UseForm(int AFormIndex)` | `string` |

