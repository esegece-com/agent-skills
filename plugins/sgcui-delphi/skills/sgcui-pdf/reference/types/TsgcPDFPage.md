# TsgcPDFPage

kind: class
unit: sgcPDF_Document

## Properties

| Delphi | Type |
| --- | --- |
| `Width: Double (read-only)` | `Double` |
| `Height: Double (read-only)` | `Double` |
| `MediaBox: TsgcPDFRect` | [TsgcPDFRect](./TsgcPDFRect.md) |
| `CropBox: TsgcPDFRect` | [TsgcPDFRect](./TsgcPDFRect.md) |
| `BleedBox: TsgcPDFRect` | [TsgcPDFRect](./TsgcPDFRect.md) |
| `TrimBox: TsgcPDFRect` | [TsgcPDFRect](./TsgcPDFRect.md) |
| `ArtBox: TsgcPDFRect` | [TsgcPDFRect](./TsgcPDFRect.md) |
| `Rotate: Integer` | `Integer` |
| `UserUnit: Double` | `Double` |
| `Content: TsgcPDFContentBuilder (read-only)` | [TsgcPDFContentBuilder](./TsgcPDFContentBuilder.md) |
| `LastX: Double (read-only)` | `Double` |
| `LastY: Double (read-only)` | `Double` |
| `Tagging: TsgcPDFPageTagging (read-only)` | [TsgcPDFPageTagging](./TsgcPDFPageTagging.md) |
| `PageDict: TsgcPDFDictionary (read-only)` | [TsgcPDFDictionary](./TsgcPDFDictionary.md) |
| `PageIndex: Integer (read-only)` | `Integer` |
| `Document: TsgcPDFDocument (read-only)` | [TsgcPDFDocument](./TsgcPDFDocument.md) |

## Methods

```pascal
function GetPageBox(ABox: TsgcPDFPageBox): TsgcPDFRect;
function GetPageBox(ABox: TsgcPDFPageBox; AClip: Boolean): TsgcPDFRect;
function HasPageBox(ABox: TsgcPDFPageBox): Boolean;
function BeginMarks(ALineWidth: Double): TsgcPDFContentBuilder;
procedure DoDrawCornerMarks(const ARect: TsgcPDFRect; AOffset, ALength, ALineWidth: Double);
procedure DrawText(const AText: TsgcPDFAnsiString; X, Y: Double; AFont: TsgcPDFStandardFont; AFontSize: Double);
procedure DrawTextColor(const AText: TsgcPDFAnsiString; X, Y: Double; AFont: TsgcPDFStandardFont; AFontSize: Double; R, G, B: Double);
procedure SaveState;
procedure RestoreState;
procedure SetFillColor(AGray: Double);
procedure SetFillColor(R, G, B: Double);
procedure SetFillColor(C, M, Y, K: Double);
procedure SetFillColor(const AColorSpace: TsgcPDFAnsiString; const AValues: array of Double);
procedure SetStrokeColor(AGray: Double);
procedure SetStrokeColor(R, G, B: Double);
procedure SetStrokeColor(C, M, Y, K: Double);
procedure SetStrokeColor(const AColorSpace: TsgcPDFAnsiString; const AValues: array of Double);
procedure SetLineWidth(AWidth: Double);
procedure SetFont(AFont: TsgcPDFStandardFont; ASize: Double);
procedure SetFont(AFontIndex: Integer; ASize: Double);
procedure DrawText(const AText: TsgcPDFWideString; X, Y: Double);
procedure DrawText(const AText: TsgcPDFWideString; X, Y: Double; ADirection: TsgcPDFTextDirection; const ADx: array of Double);
function TextWidth(const AText: TsgcPDFWideString): Double;
function TextHeight: Double;
function AddSeparationColorSpace(const AName: TsgcPDFAnsiString; AC, AM, AY, AK: Double): TsgcPDFAnsiString;
function AddRegistrationColorSpace: TsgcPDFAnsiString;
function AddDeviceNColorSpace(const ANames: array of TsgcPDFAnsiString; const ACMYK: array of Double): TsgcPDFAnsiString;
procedure SetOverprint(AStroke, AFill: Boolean; AMode: Integer = 1);
procedure SetFillSeparation(const ACSName: TsgcPDFAnsiString; ATint: Double);
procedure SetStrokeSeparation(const ACSName: TsgcPDFAnsiString; ATint: Double);
procedure DrawCropMarks(const ATrimRect: TsgcPDFRect; AOffset: Double = 8.5; ALength: Double = 14.17; ALineWidth: Double = 0.25);
procedure DrawBleedMarks(const ABleedRect: TsgcPDFRect; AOffset: Double = 8.5; ALength: Double = 14.17; ALineWidth: Double = 0.25);
procedure DrawRegistrationMark(X, Y: Double; ASize: Double = 14.17; ALineWidth: Double = 0.25);
procedure DrawColorBar(const ARect: TsgcPDFRect);
procedure DrawSlugText(X, Y: Double; const AText: string; AFontSize: Double = 6);
procedure DrawLine(X1, Y1, X2, Y2: Double; ALineWidth: Double = 1.0);
procedure DrawLineColor(X1, Y1, X2, Y2: Double; ALineWidth: Double; R, G, B: Double);
procedure DrawRectangle(X, Y, W, H: Double; ALineWidth: Double = 1.0);
procedure DrawRectangleFill(X, Y, W, H: Double; R, G, B: Double);
procedure DrawCircle(CX, CY, Radius: Double; ALineWidth: Double = 1.0);
procedure DrawCircleFill(CX, CY, Radius: Double; R, G, B: Double);
procedure DrawImage(const AImageName: TsgcPDFAnsiString; X, Y, W, H: Double);
procedure DrawImageFile(const AFileName: string; X, Y, W, H: Double);
procedure DrawImageFromIndex(AImageIndex: Integer; X, Y, W, H: Double);
procedure DrawForm(AFormIndex: Integer; X, Y: Double; AScaleX: Double = 1; AScaleY: Double = 1; ARotation: Double = 0);
procedure DrawForm(AFormIndex: Integer; X, Y, AScaleX, AScaleY, ARotation: Double; const AClip: TsgcPDFRect);
procedure DrawFormInRect(AFormIndex: Integer; const ATarget: TsgcPDFRect; AKeepAspect: Boolean = False; ARotation: Double = 0);
procedure DrawFormMatrix(AFormIndex: Integer; A, B, C, D, E, F: Double);
procedure DrawFormMatrix(AFormIndex: Integer; A, B, C, D, E, F: Double; const AClip: TsgcPDFRect);
function UseForm(AFormIndex: Integer): string;
procedure DrawTextTT(const AText: TsgcPDFWideString; X, Y: Double; AFontIndex: Integer; AFontSize: Double);
procedure DrawTextTTColor(const AText: TsgcPDFWideString; X, Y: Double; AFontIndex: Integer; AFontSize: Double; R, G, B: Double);
procedure DrawTextTT(const AText: TsgcPDFWideString; X, Y: Double; AFontIndex: Integer; AFontSize: Double; ADirection: TsgcPDFTextDirection);
procedure DrawTextTTColor(const AText: TsgcPDFWideString; X, Y: Double; AFontIndex: Integer; AFontSize: Double; R, G, B: Double; ADirection: TsgcPDFTextDirection; const ADx: array of Double);
procedure SetOpacity(AOpacity: Double);
procedure DrawRectangleTransparent(X, Y, W, H: Double; R, G, B, AOpacity: Double);
procedure DrawLinearGradient(X, Y, W, H: Double; R0, G0, B0, R1, G1, B1: Double);
```

