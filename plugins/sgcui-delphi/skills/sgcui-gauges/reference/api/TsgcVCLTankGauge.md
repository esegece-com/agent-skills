# TsgcVCLTankGauge

unit: sgcGauges_VCL

Add `sgcGauges_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Tank: TsgcTankGauge (read-only)` | [TsgcTankGauge](../types/TsgcTankGauge.md) | `__property TsgcTankGauge * Tank /* read-only */;` |
| `Scales: TsgcGaugeScales` | [TsgcGaugeScales](../types/TsgcGaugeScales.md) | `__property TsgcGaugeScales * Scales;` |
| `Pointers: TsgcGaugePointers` | [TsgcGaugePointers](../types/TsgcGaugePointers.md) | `__property TsgcGaugePointers * Pointers;` |
| `Thresholds: TsgcGaugeThresholds` | [TsgcGaugeThresholds](../types/TsgcGaugeThresholds.md) | `__property TsgcGaugeThresholds * Thresholds;` |
| `Animation: TsgcGaugeAnimation` | [TsgcGaugeAnimation](../types/TsgcGaugeAnimation.md) | `__property TsgcGaugeAnimation * Animation;` |
| `Title: string` | `string` | `__property UnicodeString Title;` |
| `TitleFont: TsgcUITextStyle` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) | `__property TsgcUITextStyle * TitleFont;` |
| `Units: string` | `string` | `__property UnicodeString Units;` |
| `ShowValue: Boolean` | `Boolean` | `__property bool ShowValue;` |
| `ValueFormat: string` | `string` | `__property UnicodeString ValueFormat;` |
| `ValueFont: TsgcUITextStyle` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) | `__property TsgcUITextStyle * ValueFont;` |
| `BackgroundColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor BackgroundColor;` |
| `FaceColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor FaceColor;` |
| `Shape: TsgcGaugeTankShape` | [TsgcGaugeTankShape](../types/TsgcGaugeTankShape.md) | `__property TsgcGaugeTankShape Shape;` |
| `LimitHH: TsgcGaugeTankLimit` | [TsgcGaugeTankLimit](../types/TsgcGaugeTankLimit.md) | `__property TsgcGaugeTankLimit * LimitHH;` |
| `LimitH: TsgcGaugeTankLimit` | [TsgcGaugeTankLimit](../types/TsgcGaugeTankLimit.md) | `__property TsgcGaugeTankLimit * LimitH;` |
| `LimitL: TsgcGaugeTankLimit` | [TsgcGaugeTankLimit](../types/TsgcGaugeTankLimit.md) | `__property TsgcGaugeTankLimit * LimitL;` |
| `LimitLL: TsgcGaugeTankLimit` | [TsgcGaugeTankLimit](../types/TsgcGaugeTankLimit.md) | `__property TsgcGaugeTankLimit * LimitLL;` |
| `LimitHysteresis: Double` | `Double` | `__property double LimitHysteresis;` |
| `ValueText: TsgcGaugeTankValueText` | [TsgcGaugeTankValueText](../types/TsgcGaugeTankValueText.md) | `__property TsgcGaugeTankValueText ValueText;` |
| `ShowScale: Boolean` | `Boolean` | `__property bool ShowScale;` |
| `ShowLimitMarks: Boolean` | `Boolean` | `__property bool ShowLimitMarks;` |
| `LiquidColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor LiquidColor;` |
| `ColorLiquidByLimit: Boolean` | `Boolean` | `__property bool ColorLiquidByLimit;` |
| `Value: Double` | `Double` | `__property double Value;` |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `Color` |  | `__property Color;` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |
| `DragCursor: TCursor` | `TCursor` | `__property TCursor DragCursor;` |
| `DragKind: TDragKind` | `TDragKind` | `__property TDragKind DragKind;` |
| `DragMode: TDragMode` | `TDragMode` | `__property TDragMode DragMode;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `ParentColor: Boolean` | `Boolean` | `__property bool ParentColor;` |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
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
| `OnFormatValue: TsgcGaugeFormatValueEvent` | [TsgcGaugeFormatValueEvent](../types/TsgcGaugeFormatValueEvent.md) | `__property TsgcGaugeFormatValueEvent OnFormatValue;` |
| `OnCanResize: TCanResizeEvent` | `TCanResizeEvent` | `__property TCanResizeEvent OnCanResize;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnConstrainedResize` |  | `__property OnConstrainedResize;` |
| `OnContextPopup: TContextPopupEvent` | `TContextPopupEvent` | `__property TContextPopupEvent OnContextPopup;` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |
| `OnDragDrop: TDragDropEvent` | `TDragDropEvent` | `__property TDragDropEvent OnDragDrop;` |
| `OnDragOver: TDragOverEvent` | `TDragOverEvent` | `__property TDragOverEvent OnDragOver;` |
| `OnEndDrag: TEndDragEvent` | `TEndDragEvent` | `__property TEndDragEvent OnEndDrag;` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |
| `OnStartDrag: TStartDragEvent` | `TStartDragEvent` | `__property TStartDragEvent OnStartDrag;` |
| `OnThreshold: TsgcGaugeThresholdEvent` | [TsgcGaugeThresholdEvent](../types/TsgcGaugeThresholdEvent.md) | `__property TsgcGaugeThresholdEvent OnThreshold;` |

## Methods

Delphi

```pascal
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
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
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
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TPoint __fastcall ClientToLogical(const TPoint &aPoint);
TRect __fastcall LogicalToClient(const TRect &aRect);
TsgcUIAccElement * __fastcall GetAccRoot();
```

