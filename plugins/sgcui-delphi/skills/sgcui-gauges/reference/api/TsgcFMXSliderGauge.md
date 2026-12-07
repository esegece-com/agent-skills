# TsgcFMXSliderGauge

unit: sgcGauges_FMX

Add `sgcGauges_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Slider: TsgcSliderGauge (read-only)` | [TsgcSliderGauge](../types/TsgcSliderGauge.md) | `__property TsgcSliderGauge * Slider /* read-only */;` |
| `Scales: TsgcGaugeScales` | [TsgcGaugeScales](../types/TsgcGaugeScales.md) | `__property TsgcGaugeScales * Scales;` |
| `Pointers: TsgcGaugePointers` | [TsgcGaugePointers](../types/TsgcGaugePointers.md) | `__property TsgcGaugePointers * Pointers;` |
| `Animation: TsgcGaugeAnimation` | [TsgcGaugeAnimation](../types/TsgcGaugeAnimation.md) | `__property TsgcGaugeAnimation * Animation;` |
| `Title: string` | `string` | `__property UnicodeString Title;` |
| `TitleFont: TsgcUITextStyle` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) | `__property TsgcUITextStyle * TitleFont;` |
| `Units: string` | `string` | `__property UnicodeString Units;` |
| `ShowValue: Boolean` | `Boolean` | `__property bool ShowValue;` |
| `ValueFormat: string` | `string` | `__property UnicodeString ValueFormat;` |
| `ValueFont: TsgcUITextStyle` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) | `__property TsgcUITextStyle * ValueFont;` |
| `BackgroundColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor BackgroundColor;` |
| `FaceColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor FaceColor;` |
| `Step: Double` | `Double` | `__property double Step;` |
| `LargeStep: Double` | `Double` | `__property double LargeStep;` |
| `Orientation: TsgcGaugeOrientation` | [TsgcGaugeOrientation](../types/TsgcGaugeOrientation.md) | `__property TsgcGaugeOrientation Orientation;` |
| `Ticks: Integer` | `Integer` | `__property int Ticks;` |
| `ReadOnly: Boolean` | `Boolean` | `__property bool ReadOnly;` |
| `Value: Double` | `Double` | `__property double Value;` |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `ClipChildren: Boolean` | `Boolean` | `__property bool ClipChildren;` |
| `ClipParent: Boolean` | `Boolean` | `__property bool ClipParent;` |
| `Cursor: TCursor` | `TCursor` | `__property TCursor Cursor;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `Locked: Boolean` | `Boolean` | `__property bool Locked;` |
| `Height` |  | `__property Height;` |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |
| `HitTest` |  | `__property HitTest;` |
| `Padding` |  | `__property Padding;` |
| `Opacity` |  | `__property Opacity;` |
| `Margins` |  | `__property Margins;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `Position` |  | `__property Position;` |
| `RotationAngle` |  | `__property RotationAngle;` |
| `RotationCenter` |  | `__property RotationCenter;` |
| `Scale` |  | `__property Scale;` |
| `Size` |  | `__property Size;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
| `Width` |  | `__property Width;` |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `Input: TsgcCustomInputGauge (read-only)` | [TsgcCustomInputGauge](../types/TsgcCustomInputGauge.md) | `__property TsgcCustomInputGauge * Input /* read-only */;` |
| `CanFocus` |  | `__property CanFocus;` |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |
| `Gauge: TsgcCustomGauge (read-only)` | [TsgcCustomGauge](../types/TsgcCustomGauge.md) | `__property TsgcCustomGauge * Gauge /* read-only */;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `Skin: string` | `string` | `__property UnicodeString Skin;` |
| `SkinData: TsgcGaugeSkin` | [TsgcGaugeSkin](../types/TsgcGaugeSkin.md) | `__property TsgcGaugeSkin * SkinData;` |
| `PrintSettings: TsgcUIPageSettings` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) | `__property TsgcUIPageSettings * PrintSettings;` |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnChange;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |
| `OnPainting` |  | `__property OnPainting;` |
| `OnPaint` |  | `__property OnPaint;` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |
| `OnResized` |  | `__property OnResized;` |
| `OnFormatValue: TsgcGaugeFormatValueEvent` | [TsgcGaugeFormatValueEvent](../types/TsgcGaugeFormatValueEvent.md) | `__property TsgcGaugeFormatValueEvent OnFormatValue;` |
| `OnThreshold: TsgcGaugeThresholdEvent` | [TsgcGaugeThresholdEvent](../types/TsgcGaugeThresholdEvent.md) | `__property TsgcGaugeThresholdEvent OnThreshold;` |

## Methods

Delphi

```pascal
function NumericGetRange(out aMinValue, aMaxValue: string; out aDecimals: Integer): Boolean;
function NumericGetValue(out aValue: Double): Boolean;
function NumericSetValue(aValue: Double): Boolean;
function GetGauge: TsgcCustomGauge;
procedure SaveToPNG(aStream: TStream; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aScale: Double = 1);
procedure SaveToSVG(aStream: TStream; aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; aScale: Double = 1);
function CreatePrintSource: TsgcUIPageSource;
procedure Print(aShowDialog: Boolean = True);
function ShowPrintPreview: Boolean;
procedure ExportToPDF(const aFileName: string);
procedure ExportToPDF(aStream: TStream);
class function DetectPixelOrder(var aData: TBitmapData): TsgcUIFMXPixelOrder;
class procedure CopyToBitmapData(aRasterizer: TsgcUIRasterizer; var aData: TBitmapData);
procedure ContentChanged;
procedure OverlayChanged;
function ResolvedBiDiMode: TBiDiMode;
function LogicalPoint(X, Y: Single): TPointF;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
bool __fastcall NumericGetRange(UnicodeString &aMinValue, UnicodeString &aMaxValue, int &aDecimals);
bool __fastcall NumericGetValue(double &aValue);
bool __fastcall NumericSetValue(double aValue);
TsgcCustomGauge * __fastcall GetGauge();
void __fastcall SaveToPNG(TStream * aStream, double aScale = 1);
void __fastcall SaveToPNG(const UnicodeString aFileName, double aScale = 1);
void __fastcall SaveToSVG(TStream * aStream, double aScale = 1);
void __fastcall SaveToSVG(const UnicodeString aFileName, double aScale = 1);
TsgcUIPageSource * __fastcall CreatePrintSource();
void __fastcall Print(bool aShowDialog = True);
bool __fastcall ShowPrintPreview();
void __fastcall ExportToPDF(const UnicodeString aFileName);
void __fastcall ExportToPDF(TStream * aStream);
static TsgcUIFMXPixelOrder __fastcall DetectPixelOrder(TBitmapData &aData);
static void __fastcall CopyToBitmapData(TsgcUIRasterizer * aRasterizer, TBitmapData &aData);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TBiDiMode __fastcall ResolvedBiDiMode();
TPointF __fastcall LogicalPoint(float X, float Y);
TsgcUIAccElement * __fastcall GetAccRoot();
```

