# TsgcFMXLayoutControl

unit: sgcEditors_FMX_Layout

Add `sgcEditors_FMX_Layout` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `ScrollY: Single` | `Single` | `__property float ScrollY;` |
| `MaxScrollY: Single (read-only)` | `Single` | `__property float MaxScrollY /* read-only */;` |
| `Model: TsgcLayoutModel (read-only)` | [TsgcLayoutModel](../types/TsgcLayoutModel.md) | `__property TsgcLayoutModel * Model /* read-only */;` |
| `Engine: TsgcLayoutEngine (read-only)` | [TsgcLayoutEngine](../types/TsgcLayoutEngine.md) | `__property TsgcLayoutEngine * Engine /* read-only */;` |
| `Items: TsgcLayoutItems` | [TsgcLayoutItems](../types/TsgcLayoutItems.md) | `__property TsgcLayoutItems * Items;` |
| `Direction: TsgcLayoutDirection` | [TsgcLayoutDirection](../types/TsgcLayoutDirection.md) | `__property TsgcLayoutDirection Direction;` |
| `Columns: Integer` | `Integer` | `__property int Columns;` |
| `CaptionPosition: TsgcLayoutCaptionPosition` | [TsgcLayoutCaptionPosition](../types/TsgcLayoutCaptionPosition.md) | `__property TsgcLayoutCaptionPosition CaptionPosition;` |
| `AlignCaptions: Boolean` | `Boolean` | `__property bool AlignCaptions;` |
| `CaptionWidth: Integer` | `Integer` | `__property int CaptionWidth;` |
| `Padding: Integer` | `Integer` | `__property int Padding;` |
| `ItemSpacing: Integer` | `Integer` | `__property int ItemSpacing;` |
| `AutoAddControls: Boolean` | `Boolean` | `__property bool AutoAddControls;` |
| `AutoTabOrder: Boolean` | `Boolean` | `__property bool AutoTabOrder;` |
| `AutoSize: Boolean` | `Boolean` | `__property bool AutoSize;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` |
| `TextStyle: TsgcUITextStyle` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) | `__property TsgcUITextStyle * TextStyle;` |
| `AutoScroll: Boolean` | `Boolean` | `__property bool AutoScroll;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `Height` |  | `__property Height;` |
| `HitTest` |  | `__property HitTest;` |
| `Margins` |  | `__property Margins;` |
| `Opacity` |  | `__property Opacity;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `Position` |  | `__property Position;` |
| `Size` |  | `__property Size;` |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
| `Width` |  | `__property Width;` |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnLayoutChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnLayoutChange;` |
| `OnTabChange: TsgcFMXLayoutTabChangeEvent` | [TsgcFMXLayoutTabChangeEvent](../types/TsgcFMXLayoutTabChangeEvent.md) | `__property TsgcFMXLayoutTabChangeEvent OnTabChange;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |

## Methods

Delphi

```pascal
function ItemOfControl(aControl: TControl): TsgcLayoutItem;
function FindItem(const aName: string): TsgcLayoutItem;
function AddControl(aControl: TControl; const aCaption: string; aParent: TsgcLayoutItem = nil): TsgcLayoutItem;
procedure HideItem(const aName: string);
procedure ShowItem(const aName: string);
function SaveLayout: string;
function LoadLayout(const aJSON: string): Boolean;
procedure SaveLayoutToFile(const aFileName: string);
function LoadLayoutFromFile(const aFileName: string): Boolean;
procedure SaveLayoutToStream(aStream: TStream);
function LoadLayoutFromStream(aStream: TStream): Boolean;
procedure RefreshLayout;
procedure SaveToPNG(aStream: TStream; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aScale: Double = 1);
procedure SaveToSVG(aStream: TStream; aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; aScale: Double = 1);
procedure ScrollInView(aControl: TControl);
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
TsgcLayoutItem * __fastcall ItemOfControl(TControl * aControl);
TsgcLayoutItem * __fastcall FindItem(const UnicodeString aName);
TsgcLayoutItem * __fastcall AddControl(TControl * aControl, const UnicodeString aCaption, TsgcLayoutItem * aParent = nil);
void __fastcall HideItem(const UnicodeString aName);
void __fastcall ShowItem(const UnicodeString aName);
UnicodeString __fastcall SaveLayout();
bool __fastcall LoadLayout(const UnicodeString aJSON);
void __fastcall SaveLayoutToFile(const UnicodeString aFileName);
bool __fastcall LoadLayoutFromFile(const UnicodeString aFileName);
void __fastcall SaveLayoutToStream(TStream * aStream);
bool __fastcall LoadLayoutFromStream(TStream * aStream);
void __fastcall RefreshLayout();
void __fastcall SaveToPNG(TStream * aStream, double aScale = 1);
void __fastcall SaveToPNG(const UnicodeString aFileName, double aScale = 1);
void __fastcall SaveToSVG(TStream * aStream, double aScale = 1);
void __fastcall SaveToSVG(const UnicodeString aFileName, double aScale = 1);
void __fastcall ScrollInView(TControl * aControl);
static TsgcUIFMXPixelOrder __fastcall DetectPixelOrder(TBitmapData &aData);
static void __fastcall CopyToBitmapData(TsgcUIRasterizer * aRasterizer, TBitmapData &aData);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TBiDiMode __fastcall ResolvedBiDiMode();
TPointF __fastcall LogicalPoint(float X, float Y);
TsgcUIAccElement * __fastcall GetAccRoot();
```

