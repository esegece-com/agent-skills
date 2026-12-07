# TsgcWinFormsTankGauge

namespace: esegece.sgcGauges
assembly: esegece.sgcGauges.WinForms
host: WinForms
delphi: TsgcVCLTankGauge, TsgcFMXTankGauge (unit sgcGauges_VCL)

Add `using esegece.sgcGauges;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcGaugeAnimation Animation { get; set; }` | [TsgcGaugeAnimation](../types/TsgcGaugeAnimation.md) |
| `uint BackgroundColor { get; set; }` | `uint` |
| `bool ColorLiquidByLimit { get; set; }` | `bool` |
| `uint FaceColor { get; set; }` | `uint` |
| `uint FrameCount { get; }` | `uint` |
| `TsgcCustomGauge Gauge { get; }` | [TsgcCustomGauge](../types/TsgcCustomGauge.md) |
| `TsgcGaugeTankLimit LimitH { get; set; }` | [TsgcGaugeTankLimit](../types/TsgcGaugeTankLimit.md) |
| `TsgcGaugeTankLimit LimitHH { get; set; }` | [TsgcGaugeTankLimit](../types/TsgcGaugeTankLimit.md) |
| `double LimitHysteresis { get; set; }` | `double` |
| `TsgcGaugeTankLimit LimitL { get; set; }` | [TsgcGaugeTankLimit](../types/TsgcGaugeTankLimit.md) |
| `TsgcGaugeTankLimit LimitLL { get; set; }` | [TsgcGaugeTankLimit](../types/TsgcGaugeTankLimit.md) |
| `uint LiquidColor { get; set; }` | `uint` |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcTankGauge Model { get; }` | [TsgcTankGauge](../types/TsgcTankGauge.md) |
| `TsgcGaugeFormatValueEvent OnFormatValue { get; set; }` | [TsgcGaugeFormatValueEvent](../types/TsgcGaugeFormatValueEvent.md) |
| `TsgcGaugeThresholdEvent OnThreshold { get; set; }` | [TsgcGaugeThresholdEvent](../types/TsgcGaugeThresholdEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcGaugePointers Pointers { get; set; }` | [TsgcGaugePointers](../types/TsgcGaugePointers.md) |
| `TsgcUIPageSettings PrintSettings { get; set; }` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) |
| `TsgcGaugeScales Scales { get; set; }` | [TsgcGaugeScales](../types/TsgcGaugeScales.md) |
| `TsgcGaugeTankShape Shape { get; set; }` | [TsgcGaugeTankShape](../types/TsgcGaugeTankShape.md) |
| `bool ShowLimitMarks { get; set; }` | `bool` |
| `bool ShowScale { get; set; }` | `bool` |
| `bool ShowValue { get; set; }` | `bool` |
| `string Skin { get; set; }` | `string` |
| `TsgcGaugeSkin SkinData { get; set; }` | [TsgcGaugeSkin](../types/TsgcGaugeSkin.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `TsgcGaugeThresholds Thresholds { get; set; }` | [TsgcGaugeThresholds](../types/TsgcGaugeThresholds.md) |
| `string Title { get; set; }` | `string` |
| `TsgcUITextStyle TitleFont { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) |
| `string Units { get; set; }` | `string` |
| `double Value { get; set; }` | `double` |
| `TsgcUITextStyle ValueFont { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) |
| `string ValueFormat { get; set; }` | `string` |
| `TsgcGaugeTankValueText ValueText { get; set; }` | [TsgcGaugeTankValueText](../types/TsgcGaugeTankValueText.md) |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIPageSource CreatePrintSource()` | [TsgcUIPageSource](../types/TsgcUIPageSource.md) |
| `void ExportToPDF(string aFileName)` | `void` |
| `void ExportToPDF(Stream aStream)` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `TsgcCustomGauge GetGauge()` | [TsgcCustomGauge](../types/TsgcCustomGauge.md) |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `void OverlayChanged()` | `void` |
| `void Print(bool aShowDialog)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void SaveToPNG(Stream aStream, double aScale)` | `void` |
| `void SaveToPNG(string aFileName, double aScale)` | `void` |
| `void SaveToSVG(Stream aStream, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, double aScale)` | `void` |
| `bool ShowPrintPreview()` | `bool` |

