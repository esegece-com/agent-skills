# TsgcPDFSignaturePadModel

kind: class
unit: sgcPDF_SignaturePad

## Properties

| Delphi | Type |
| --- | --- |
| `Drawing: Boolean (read-only)` | `Boolean` |
| `StrokeCount: Integer (read-only)` | `Integer` |
| `Strokes[Index: Integer]: TsgcPDFSignatureStroke (read-only)` | [TsgcPDFSignatureStroke](./TsgcPDFSignatureStroke.md) |
| `Width: Integer` | `Integer` |
| `Height: Integer` | `Integer` |
| `PenColor: Cardinal` | `Cardinal` |
| `PenWidth: Double` | `Double` |
| `MinWidthRatio: Double` | `Double` |
| `PressureSensitive: Boolean` | `Boolean` |
| `VelocitySensitive: Boolean` | `Boolean` |
| `Smoothing: Boolean` | `Boolean` |
| `BackgroundColor: Cardinal` | `Cardinal` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure Assign(aSource: TPersistent);
procedure BeginStroke(aX, aY: Double; aPressure: Double = 1);
procedure BeginStroke(aX, aY, aPressure: Double; aTime: Cardinal);
procedure AddPoint(aX, aY: Double; aPressure: Double = 1);
procedure AddPoint(aX, aY, aPressure: Double; aTime: Cardinal);
procedure EndStroke;
procedure CancelStroke;
procedure Clear;
procedure Undo;
procedure Redo;
function CanUndo: Boolean;
function CanRedo: Boolean;
function IsEmpty: Boolean;
function Bounds: TsgcPDFSignatureRect;
function GetPointWidths(aStroke: TsgcPDFSignatureStroke): TsgcPDFSignatureWidths;
function GetSegments(aStroke: TsgcPDFSignatureStroke): TsgcPDFSignatureSegments;
procedure SaveToSVG(aStream: TStream; aCropToInk: Boolean = False);
function AsSVG(aCropToInk: Boolean = False): string;
procedure SaveToJSON(aStream: TStream);
procedure LoadFromJSON(aStream: TStream);
function AsJSON: string;
procedure LoadFromJSONText(const aText: string);
function RenderToRGBA(aWidth, aHeight: Integer; aCropToInk: Boolean; aPadding: Integer): TBytes;
procedure SaveToPNG(aStream: TStream; aScale: Double = 1; aCropToInk: Boolean = True);
procedure DrawToPDF(aCanvas: TsgcPDFCanvas; aX, aY, aWidth, aHeight: Double; aKeepAspect: Boolean = True);
function AsPDFContent(aWidth, aHeight: Double): TsgcPDFAnsiString;
procedure ApplyToAppearance(var aAppearance: TsgcPDFSignatureAppearance);
```

