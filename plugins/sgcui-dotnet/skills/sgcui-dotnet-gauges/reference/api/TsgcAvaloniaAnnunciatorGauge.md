# TsgcAvaloniaAnnunciatorGauge

namespace: esegece.sgcGauges
assembly: esegece.sgcGauges.Avalonia
host: Avalonia
delphi: TsgcVCLAnnunciatorGauge, TsgcFMXAnnunciatorGauge (unit sgcGauges_VCL)

Add `using esegece.sgcGauges;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaAnnunciatorGauge x:Name="AvaloniaAnnunciatorGauge1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `SkinProperty` | `string` | `TsgcAvaloniaCustomGauge` |
| `ValueProperty` | `double` | `TsgcAvaloniaCustomGauge` |

## Properties

| Property | Type |
| --- | --- |
| `uint AdvisoryColor { get; set; }` | `uint` |
| `uint AlarmColor { get; set; }` | `uint` |
| `uint BackgroundColor { get; set; }` | `uint` |
| `int Columns { get; set; }` | `int` |
| `uint FaceColor { get; set; }` | `uint` |
| `int FlashInterval { get; set; }` | `int` |
| `uint FrameCount { get; }` | `uint` |
| `TsgcCustomGauge Gauge { get; }` | [TsgcCustomGauge](../types/TsgcCustomGauge.md) |
| `int HoverTile { get; }` | `int` |
| `int MaxFPS { get; set; }` | `int` |
| `uint NormalColor { get; set; }` | `uint` |
| `TsgcGaugeThresholdEvent OnThreshold { get; set; }` | [TsgcGaugeThresholdEvent](../types/TsgcGaugeThresholdEvent.md) |
| `TsgcGaugeTileClickEvent OnTileClick { get; set; }` | [TsgcGaugeTileClickEvent](../types/TsgcGaugeTileClickEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcUIPageSettings PrintSettings { get; set; }` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) |
| `string Skin { get; set; }` | `string` |
| `TsgcGaugeSkin SkinData { get; set; }` | [TsgcGaugeSkin](../types/TsgcGaugeSkin.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `TsgcGaugeAnnunciatorTiles Tiles { get; set; }` | [TsgcGaugeAnnunciatorTiles](../types/TsgcGaugeAnnunciatorTiles.md) |
| `string Title { get; set; }` | `string` |
| `TsgcUITextStyle TitleFont { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) |
| `TsgcUITextStyle ValueFont { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) |
| `uint WarningColor { get; set; }` | `uint` |

## Methods

| Method | Returns |
| --- | --- |
| `void Acknowledge(int aIndex)` | `void` |
| `void AcknowledgeAll()` | `void` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIPageSource CreatePrintSource()` | [TsgcUIPageSource](../types/TsgcUIPageSource.md) |
| `void ExportToPDF(string aFileName)` | `void` |
| `void ExportToPDF(Stream aStream)` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `TsgcCustomGauge GetGauge()` | [TsgcCustomGauge](../types/TsgcCustomGauge.md) |
| `bool HitTest(Point point)` | `bool` |
| `double LogicalHeight()` | `double` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `double LogicalWidth()` | `double` |
| `void OverlayChanged()` | `void` |
| `void Print(bool aShowDialog)` | `void` |
| `void Render(DrawingContext context)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void SaveToPNG(Stream aStream, double aScale)` | `void` |
| `void SaveToPNG(string aFileName, double aScale)` | `void` |
| `void SaveToSVG(Stream aStream, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, double aScale)` | `void` |
| `bool ShowPrintPreview()` | `bool` |
| `int TileAt(double X, double Y)` | `int` |

