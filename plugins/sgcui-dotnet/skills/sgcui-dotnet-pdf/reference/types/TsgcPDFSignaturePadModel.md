# TsgcPDFSignaturePadModel

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF

## Properties

| Property | Type |
| --- | --- |
| `uint BackgroundColor { get; set; }` | `uint` |
| `TsgcPDFSignatureRect Bounds { get; }` | [TsgcPDFSignatureRect](TsgcPDFSignatureRect.md) |
| `bool CanRedo { get; }` | `bool` |
| `bool CanUndo { get; }` | `bool` |
| `bool Drawing { get; }` | `bool` |
| `int Height { get; set; }` | `int` |
| `bool IsEmpty { get; }` | `bool` |
| `TsgcPDFSignatureStroke this[int AIndex] { get; }` | [TsgcPDFSignatureStroke](TsgcPDFSignatureStroke.md) |
| `double MinWidthRatio { get; set; }` | `double` |
| `TNotifyEvent OnChange { get; set; }` | [TNotifyEvent](TNotifyEvent.md) |
| `uint PenColor { get; set; }` | `uint` |
| `double PenWidth { get; set; }` | `double` |
| `bool PressureSensitive { get; set; }` | `bool` |
| `bool Smoothing { get; set; }` | `bool` |
| `int StrokeCount { get; }` | `int` |
| `bool VelocitySensitive { get; set; }` | `bool` |
| `int Width { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `bool AddPoint(double X, double Y, double APressure)` | `bool` |
| `bool AddPoint(double X, double Y, double APressure, uint ATime)` | `bool` |
| `void ApplyToAppearance(ref TsgcPDFSignatureAppearance AAppearance)` | `void` |
| `void ApplyToSignature(TsgcPDFSignatureHandler AHandler)` | `void` |
| `string AsJSON()` | `string` |
| `string AsPDFContent(double AWidth, double AHeight)` | `string` |
| `string AsSVG(bool ACropToInk)` | `string` |
| `void Assign(object Source)` | `void` |
| `void BeginStroke(double X, double Y, double APressure)` | `void` |
| `void BeginStroke(double X, double Y, double APressure, uint ATime)` | `void` |
| `void CancelStroke()` | `void` |
| `void Clear()` | `void` |
| `void DrawToPDF(TsgcPDFCanvas ACanvas, double AX, double AY, double AWidth, double AHeight, bool AKeepAspect)` | `void` |
| `void EndStroke()` | `void` |
| `double[] GetPointWidths(TsgcPDFSignatureStroke AStroke)` | `double[]` |
| `TsgcPDFSignatureSegment[] GetSegments(TsgcPDFSignatureStroke AStroke)` | [TsgcPDFSignatureSegment[]](TsgcPDFSignatureSegment.md) |
| `TsgcPDFSignatureSegment[] GetSegments(int AStrokeIndex)` | [TsgcPDFSignatureSegment[]](TsgcPDFSignatureSegment.md) |
| `TsgcPDFSignatureStroke GetStroke(int AIndex)` | [TsgcPDFSignatureStroke](TsgcPDFSignatureStroke.md) |
| `void LoadFromJSON(Stream AStream)` | `void` |
| `void LoadFromJSON(string AFileName)` | `void` |
| `void LoadFromJSONText(string AJSON)` | `void` |
| `void Redo()` | `void` |
| `byte[] RenderToRGBA(int AWidth, int AHeight, bool ACropToInk, int APadding)` | `byte[]` |
| `void SaveToJSON(Stream AStream)` | `void` |
| `void SaveToJSON(string AFileName)` | `void` |
| `void SaveToPNG(Stream AStream, double AScale, bool ACropToInk)` | `void` |
| `void SaveToPNG(string AFileName, double AScale, bool ACropToInk)` | `void` |
| `void SaveToSVG(Stream AStream, bool ACropToInk)` | `void` |
| `void SaveToSVG(string AFileName, bool ACropToInk)` | `void` |
| `void Undo()` | `void` |

