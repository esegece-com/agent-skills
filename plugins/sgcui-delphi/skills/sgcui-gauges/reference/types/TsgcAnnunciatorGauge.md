# TsgcAnnunciatorGauge

kind: class
unit: sgcGauges_Annunciator

## Properties

| Delphi | Type |
| --- | --- |
| `Tiles: TsgcGaugeAnnunciatorTiles` | `TsgcGaugeAnnunciatorTiles` |
| `Columns: Integer` | `Integer` |
| `FlashInterval: Integer` | `Integer` |
| `NormalColor: TsgcUIColor` | `TsgcUIColor` |
| `AdvisoryColor: TsgcUIColor` | `TsgcUIColor` |
| `WarningColor: TsgcUIColor` | `TsgcUIColor` |
| `AlarmColor: TsgcUIColor` | `TsgcUIColor` |
| `Clock: TsgcGaugeClockFunc` | `TsgcGaugeClockFunc` |
| `Owner: TPersistent` | `TPersistent` |
| `Designing: Boolean` | `Boolean` |
| `FormatSettings: TFormatSettings` | `TFormatSettings` |
| `StaticStamp: Integer (read-only)` | `Integer` |
| `Scales: TsgcGaugeScales` | `TsgcGaugeScales` |
| `Pointers: TsgcGaugePointers` | `TsgcGaugePointers` |
| `Thresholds: TsgcGaugeThresholds` | `TsgcGaugeThresholds` |
| `Animation: TsgcGaugeAnimation` | `TsgcGaugeAnimation` |
| `Theme: TsgcUITheme` | `TsgcUITheme` |
| `Title: string` | `string` |
| `TitleFont: TsgcUITextStyle` | `TsgcUITextStyle` |
| `Units: string` | `string` |
| `ShowValue: Boolean` | `Boolean` |
| `ValueFormat: string` | `string` |
| `ValueFont: TsgcUITextStyle` | `TsgcUITextStyle` |
| `BackgroundColor: TsgcUIColor` | `TsgcUIColor` |
| `FaceColor: TsgcUIColor` | `TsgcUIColor` |
| `Skin: string` | `string` |
| `SkinData: TsgcGaugeSkin` | `TsgcGaugeSkin` |
| `Value: Double` | `Double` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TsgcGaugeChangeEvent` | `TsgcGaugeChangeEvent` |
| `OnThreshold: TsgcGaugeThresholdEvent` | `TsgcGaugeThresholdEvent` |
| `OnFormatValue: TsgcGaugeFormatValueEvent` | `TsgcGaugeFormatValueEvent` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function IsAnimating(aNowMs: Double): Boolean;
function NextFrameMs(aNowMs: Double): Double;
procedure Acknowledge(aIndex: Integer);
procedure AcknowledgeAll;
function FlashLit(aNowMs: Double): Boolean;
function StateColor(aState: TsgcGaugeAnnunciatorState): TsgcUIColor;
function GetLayout(aCanvas: TsgcUICanvas; const aRect: TsgcUIRect; aScale: Double = 1): TsgcGaugeAnnunciatorLayout;
function TileRect(const aLayout: TsgcGaugeAnnunciatorLayout; aIndex: Integer): TsgcUIRect;
function TileAt(aX, aY: Double): Integer;
function TileAt(const aLayout: TsgcGaugeAnnunciatorLayout; aX, aY: Double): Integer;
procedure BeginUpdate;
procedure EndUpdate;
procedure SetValue(aPointer: Integer; aValue: Double; aAnimate: Boolean = True);
function DisplayValue(aPointer: Integer; aNowMs: Double): Double;
function DisplayEndValue(aPointer: Integer; aNowMs: Double): Double;
function NowMs: Double;
function ValueToText(aPointer: Integer; aValue: Double): string;
function ActiveScaleCount: Integer;
function ActivePointerCount: Integer;
function PointerScale(aPointer: Integer): TsgcGaugeScale;
procedure Render(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1; aNowMs: Double = -1);
procedure RenderStatic(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
procedure RenderDynamic(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1; aNowMs: Double = -1);
procedure SaveToPNG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
function GetNamePath: string;
```

