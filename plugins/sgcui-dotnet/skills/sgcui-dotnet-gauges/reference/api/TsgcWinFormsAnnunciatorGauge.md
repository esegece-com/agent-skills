# TsgcWinFormsAnnunciatorGauge

namespace: esegece.sgcGauges
assembly: esegece.sgcGauges.WinForms
host: WinForms
delphi: TsgcVCLAnnunciatorGauge, TsgcFMXAnnunciatorGauge (unit sgcGauges_VCL)

Add `using esegece.sgcGauges;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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
| `TsgcAnnunciatorGauge Model { get; }` | [TsgcAnnunciatorGauge](../types/TsgcAnnunciatorGauge.md) |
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
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `void OverlayChanged()` | `void` |
| `void Print(bool aShowDialog)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void SaveToPNG(Stream aStream, double aScale)` | `void` |
| `void SaveToPNG(string aFileName, double aScale)` | `void` |
| `void SaveToSVG(Stream aStream, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, double aScale)` | `void` |
| `bool ShowPrintPreview()` | `bool` |
| `int TileAt(int X, int Y)` | `int` |

