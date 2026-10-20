# TsgcUIPageSettings

kind: class
unit: sgcUICore_Print

## Properties

| Delphi | Type |
| --- | --- |
| `Paper: TsgcUIPaperKind` | [TsgcUIPaperKind](./TsgcUIPaperKind.md) |
| `Orientation: TsgcUIPageOrientation` | [TsgcUIPageOrientation](./TsgcUIPageOrientation.md) |
| `CustomWidth: Double` | `Double` |
| `CustomHeight: Double` | `Double` |
| `MarginLeft: Double` | `Double` |
| `MarginTop: Double` | `Double` |
| `MarginRight: Double` | `Double` |
| `MarginBottom: Double` | `Double` |
| `Scaling: TsgcUIPageScaling` | [TsgcUIPageScaling](./TsgcUIPageScaling.md) |
| `ScalePercent: Integer` | `Integer` |
| `HeaderText: string` | `string` |
| `FooterText: string` | `string` |
| `HeaderFontSize: Double` | `Double` |
| `HeaderColor: TsgcUIColor` | `TsgcUIColor` |
| `Title: string` | `string` |
| `Language: string` | `string` |
| `RasterDPI: Integer` | `Integer` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function PageWidthMM: Double;
function PageHeightMM: Double;
function PageWidthPx(aDPI: Double): Integer;
function PageHeightPx(aDPI: Double): Integer;
function ContentRect: TsgcUIRect;
function ExpandTokens(const aText: string; aPage, aPages: Integer; const aTitle: string): string;
```

