# TsgcPDFContentBuilder

kind: class
unit: sgcPDF_ContentStream

## Properties

| Delphi | Type |
| --- | --- |
| `TfNames: TStringList (read-only)` | `TStringList` |
| `TfNamesExact: Boolean (read-only)` | `Boolean` |
| `CurrentX: Double` | `Double` |
| `CurrentY: Double` | `Double` |

## Methods

```pascal
procedure SaveState;
procedure RestoreState;
procedure SetMatrix(A, B, C, D, E, F: Double);
procedure SetLineWidth(AWidth: Double);
procedure SetLineCap(ACap: Integer);
procedure SetLineJoin(AJoin: Integer);
procedure SetMiterLimit(ALimit: Double);
procedure SetDashPattern(const ADash: array of Double; APhase: Double);
procedure SetFlatness(AFlatness: Double);
procedure SetStrokeColorRGB(R, G, B: Double);
procedure SetFillColorRGB(R, G, B: Double);
procedure SetStrokeColorCMYK(C, M, Y, K: Double);
procedure SetFillColorCMYK(C, M, Y, K: Double);
procedure SetStrokeGray(AGray: Double);
procedure SetFillGray(AGray: Double);
procedure SetFillColorSpace(const AName: TsgcPDFAnsiString);
procedure SetStrokeColorSpace(const AName: TsgcPDFAnsiString);
procedure SetFillColorN(const AValues: array of Double);
procedure SetStrokeColorN(const AValues: array of Double);
procedure SetFillSeparation(const ACSName: TsgcPDFAnsiString; ATint: Double);
procedure SetStrokeSeparation(const ACSName: TsgcPDFAnsiString; ATint: Double);
procedure MoveTo(X, Y: Double);
procedure LineTo(X, Y: Double);
procedure CurveTo(X1, Y1, X2, Y2, X3, Y3: Double);
procedure CurveToV(X2, Y2, X3, Y3: Double);
procedure CurveToY(X1, Y1, X3, Y3: Double);
procedure Rectangle(X, Y, W, H: Double);
procedure ClosePath;
procedure Stroke;
procedure CloseAndStroke;
procedure Fill;
procedure FillEvenOdd;
procedure FillAndStroke;
procedure FillAndStrokeEvenOdd;
procedure CloseAndFillAndStroke;
procedure EndPath;
procedure ClipNonZero;
procedure ClipEvenOdd;
procedure BeginText;
procedure EndText;
procedure SetFont(const AFontName: TsgcPDFAnsiString; ASize: Double);
procedure SetTextLeading(ALeading: Double);
procedure SetCharSpacing(ASpacing: Double);
procedure SetWordSpacing(ASpacing: Double);
procedure SetTextRise(ARise: Double);
procedure SetTextRenderMode(AMode: Integer);
procedure SetTextScale(AScale: Double);
procedure MoveTextPos(TX, TY: Double);
procedure MoveTextPosLeading(TX, TY: Double);
procedure SetTextMatrix(A, B, C, D, E, F: Double);
procedure NextLine;
procedure ShowText(const AText: TsgcPDFAnsiString);
procedure ShowTextHex(const AHexText: TsgcPDFAnsiString);
procedure ShowTextNextLine(const AText: TsgcPDFAnsiString);
procedure ShowTextArray(const AParts: array of TsgcPDFAnsiString; const AKerning: array of Double);
procedure SetGraphicsState(const AName: TsgcPDFAnsiString);
procedure DrawXObject(const AName: TsgcPDFAnsiString);
procedure BeginMarkedContent(const ATag: TsgcPDFAnsiString);
procedure EndMarkedContent;
procedure AddOperator(const AOperator: TsgcPDFAnsiString);
function OperatorCount: Integer;
procedure RemoveLastOperator;
function GetContent: TsgcPDFAnsiString;
function GetContentBytes: TBytes;
procedure Clear;
```

