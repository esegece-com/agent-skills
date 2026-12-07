# TsgcReportPreparedObject

kind: class
unit: sgcReports_Layout

## Properties

| Delphi | Type |
| --- | --- |
| `Kind: TsgcReportPreparedKind` | [TsgcReportPreparedKind](./TsgcReportPreparedKind.md) |
| `Left: Double` | `Double` |
| `Top: Double` | `Double` |
| `Width: Double` | `Double` |
| `Height: Double` | `Double` |
| `FontFamilyName: string` | `string` |
| `FontSize: Double` | `Double` |
| `FontBold: Boolean` | `Boolean` |
| `FontItalic: Boolean` | `Boolean` |
| `FontUnderline: Boolean` | `Boolean` |
| `FontStrikeout: Boolean` | `Boolean` |
| `FontColor: TsgcReportColor` | `TsgcReportColor` |
| `FontFace: TsgcReportFontFace` | [TsgcReportFontFace](./TsgcReportFontFace.md) |
| `Lines: TStrings (read-only)` | `TStrings` |
| `HAlign: TsgcReportHAlign` | [TsgcReportHAlign](./TsgcReportHAlign.md) |
| `VAlign: TsgcReportVAlign` | [TsgcReportVAlign](./TsgcReportVAlign.md) |
| `LineHeight: Double` | `Double` |
| `Rotation: Integer` | `Integer` |
| `BackColor: TsgcReportColor` | `TsgcReportColor` |
| `Frame: TsgcReportFrame (read-only)` | [TsgcReportFrame](./TsgcReportFrame.md) |
| `Padding: TsgcReportPadding (read-only)` | [TsgcReportPadding](./TsgcReportPadding.md) |
| `PenWidth: Double` | `Double` |
| `PenColor: TsgcReportColor` | `TsgcReportColor` |
| `FillColor: TsgcReportColor` | `TsgcReportColor` |
| `Radius: Double` | `Double` |
| `Image: TMemoryStream (read-only)` | `TMemoryStream` |
| `Stretch: Boolean` | `Boolean` |
| `KeepAspectRatio: Boolean` | `Boolean` |
| `BarcodeSymbology: TsgcReportBarcodeSymbology` | [TsgcReportBarcodeSymbology](./TsgcReportBarcodeSymbology.md) |
| `BarcodeValue: string` | `string` |
| `BarcodeShowText: Boolean` | `Boolean` |
| `BandType: TsgcReportBandType` | [TsgcReportBandType](./TsgcReportBandType.md) |
| `BandName: string` | `string` |
| `ItemName: string` | `string` |
| `BandInstance: Integer` | `Integer` |
| `AltText: string` | `string` |
| `TagRole: TsgcReportTagRole` | [TsgcReportTagRole](./TsgcReportTagRole.md) |
| `Deferred: Boolean` | `Boolean` |
| `Template: string` | `string` |
| `RightToLeft: Boolean` | `Boolean` |
| `Opacity: Integer` | `Integer` |
| `Watermark: Boolean` | `Boolean` |
| `Link: string` | `string` |
| `Action: string` | `string` |
| `Runs: TsgcReportTextRuns (read-only)` | [TsgcReportTextRuns](./TsgcReportTextRuns.md) |
| `Painter: IInterface` | `IInterface` |
| `Cell: TsgcReportPreparedCell` | [TsgcReportPreparedCell](./TsgcReportPreparedCell.md) |
| `Checked: Boolean` | `Boolean` |
| `CheckStyle: TsgcReportCheckStyle` | [TsgcReportCheckStyle](./TsgcReportCheckStyle.md) |
| `CheckColor: TsgcReportColor` | `TsgcReportColor` |

## Methods

```pascal
procedure SetImageData(aStream: TStream);
function HasRuns: Boolean;
function IsSVGImage: Boolean;
```

