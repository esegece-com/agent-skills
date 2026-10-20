# TsgcPDFContentBuilder

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF

## Properties

| Property | Type |
| --- | --- |
| `List<string> TfNames { get; }` | `List<string>` |
| `bool TfNamesExact { get; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddOperator(string AOperator)` | `void` |
| `void BeginMarkedContent(string ATag)` | `void` |
| `void BeginText()` | `void` |
| `void Clear()` | `void` |
| `void ClipEvenOdd()` | `void` |
| `void ClipNonZero()` | `void` |
| `void CloseAndFillAndStroke()` | `void` |
| `void CloseAndStroke()` | `void` |
| `void ClosePath()` | `void` |
| `void CurveTo(double X1, double Y1, double X2, double Y2, double X3, double Y3)` | `void` |
| `void CurveToV(double X2, double Y2, double X3, double Y3)` | `void` |
| `void CurveToY(double X1, double Y1, double X3, double Y3)` | `void` |
| `void DrawXObject(string AName)` | `void` |
| `void EndMarkedContent()` | `void` |
| `void EndPath()` | `void` |
| `void EndText()` | `void` |
| `void Fill()` | `void` |
| `void FillAndStroke()` | `void` |
| `void FillAndStrokeEvenOdd()` | `void` |
| `void FillEvenOdd()` | `void` |
| `string GetContent()` | `string` |
| `byte[] GetContentBytes()` | `byte[]` |
| `void LineTo(double X, double Y)` | `void` |
| `void MoveTextPos(double TX, double TY)` | `void` |
| `void MoveTextPosLeading(double TX, double TY)` | `void` |
| `void MoveTo(double X, double Y)` | `void` |
| `void NextLine()` | `void` |
| `int OperatorCount()` | `int` |
| `void Rectangle(double X, double Y, double W, double H)` | `void` |
| `void RemoveLastOperator()` | `void` |
| `void RestoreState()` | `void` |
| `void SaveState()` | `void` |
| `void SetCharSpacing(double ASpacing)` | `void` |
| `void SetDashPattern(double[] ADash, double APhase)` | `void` |
| `void SetFillColorCMYK(double C, double M, double Y, double K)` | `void` |
| `void SetFillColorN(double[] AValues)` | `void` |
| `void SetFillColorRGB(double R, double G, double B)` | `void` |
| `void SetFillColorSpace(string AName)` | `void` |
| `void SetFillGray(double AGray)` | `void` |
| `void SetFillSeparation(string ACSName, double ATint)` | `void` |
| `void SetFlatness(double AFlatness)` | `void` |
| `void SetFont(string AFontName, double ASize)` | `void` |
| `void SetGraphicsState(string AName)` | `void` |
| `void SetLineCap(int ACap)` | `void` |
| `void SetLineJoin(int AJoin)` | `void` |
| `void SetLineWidth(double AWidth)` | `void` |
| `void SetMatrix(double A, double B, double C, double D, double E, double F)` | `void` |
| `void SetMiterLimit(double ALimit)` | `void` |
| `void SetStrokeColorCMYK(double C, double M, double Y, double K)` | `void` |
| `void SetStrokeColorN(double[] AValues)` | `void` |
| `void SetStrokeColorRGB(double R, double G, double B)` | `void` |
| `void SetStrokeColorSpace(string AName)` | `void` |
| `void SetStrokeGray(double AGray)` | `void` |
| `void SetStrokeSeparation(string ACSName, double ATint)` | `void` |
| `void SetTextLeading(double ALeading)` | `void` |
| `void SetTextMatrix(double A, double B, double C, double D, double E, double F)` | `void` |
| `void SetTextRenderMode(int AMode)` | `void` |
| `void SetTextRise(double ARise)` | `void` |
| `void SetTextScale(double AScale)` | `void` |
| `void SetWordSpacing(double ASpacing)` | `void` |
| `void ShowText(string AText)` | `void` |
| `void ShowTextArray(string[] AParts, double[] AKerning)` | `void` |
| `void ShowTextHex(string AHexText)` | `void` |
| `void ShowTextNextLine(string AText)` | `void` |
| `void Stroke()` | `void` |

