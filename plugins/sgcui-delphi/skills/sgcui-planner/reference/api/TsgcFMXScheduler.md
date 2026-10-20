# TsgcFMXScheduler

unit: sgcPlanner_Scheduler_FMX

Add `sgcPlanner_Scheduler_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `SchedulerView: TsgcPlannerSchedulerView (read-only)` | [TsgcPlannerSchedulerView](../types/TsgcPlannerSchedulerView.md) | `__property TsgcPlannerSchedulerView * SchedulerView /* read-only */;` |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `CanFocus` |  | `__property CanFocus;` |
| `ClipChildren: Boolean` | `Boolean` | `__property bool ClipChildren;` |
| `ClipParent: Boolean` | `Boolean` | `__property bool ClipParent;` |
| `Cursor: TCursor` | `TCursor` | `__property TCursor Cursor;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `Locked: Boolean` | `Boolean` | `__property bool Locked;` |
| `Height` |  | `__property Height;` |
| `HitTest` |  | `__property HitTest;` |
| `Padding` |  | `__property Padding;` |
| `Opacity` |  | `__property Opacity;` |
| `Margins` |  | `__property Margins;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `Position` |  | `__property Position;` |
| `Size` |  | `__property Size;` |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
| `Width` |  | `__property Width;` |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `Data: TsgcPlannerData` | [TsgcPlannerData](../types/TsgcPlannerData.md) | `__property TsgcPlannerData * Data;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `Colors: TsgcPlannerViewColors` | [TsgcPlannerViewColors](../types/TsgcPlannerViewColors.md) | `__property TsgcPlannerViewColors * Colors;` |
| `ReadOnly: Boolean` | `Boolean` | `__property bool ReadOnly;` |
| `InplaceEdit: Boolean` | `Boolean` | `__property bool InplaceEdit;` |
| `DragOptions: TsgcPlannerDragOptions` | `TsgcPlannerDragOptions` | `__property TsgcPlannerDragOptions DragOptions;` |
| `SyncSelection: Boolean` | `Boolean` | `__property bool SyncSelection;` |
| `Images: TCustomImageList` | `TCustomImageList` | `__property TCustomImageList * Images;` |
| `View: TsgcPlannerSchedulerViewKind` | [TsgcPlannerSchedulerViewKind](../types/TsgcPlannerSchedulerViewKind.md) | `__property TsgcPlannerSchedulerViewKind View;` |
| `Date: TDateTime` | `TDateTime` | `__property System::TDateTime Date;` |
| `Options: TsgcPlannerSchedulerOptions` | [TsgcPlannerSchedulerOptions](../types/TsgcPlannerSchedulerOptions.md) | `__property TsgcPlannerSchedulerOptions * Options;` |
| `TimeScale: TsgcPlannerTimeScale` | [TsgcPlannerTimeScale](../types/TsgcPlannerTimeScale.md) | `__property TsgcPlannerTimeScale * TimeScale;` |
| `SmartPasteBusy: Boolean (read-only)` | `Boolean` | `__property bool SmartPasteBusy /* read-only */;` |
| `SmartPasteLastError: string (read-only)` | `string` | `__property UnicodeString SmartPasteLastError /* read-only */;` |
| `BarVisibleV: Boolean (read-only)` | `Boolean` | `__property bool BarVisibleV /* read-only */;` |
| `BarVisibleH: Boolean (read-only)` | `Boolean` | `__property bool BarVisibleH /* read-only */;` |
| `Editor: TEdit (read-only)` | `TEdit` | `__property TEdit * Editor /* read-only */;` |
| `PrintSettings: TsgcUIPageSettings` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) | `__property TsgcUIPageSettings * PrintSettings;` |
| `AIProvider: TsgcUIAIProvider` | [TsgcUIAIProvider](../types/TsgcUIAIProvider.md) | `__property TsgcUIAIProvider * AIProvider;` |
| `SmartPasteShortcut: Boolean` | `Boolean` | `__property bool SmartPasteShortcut;` |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnItemClick: TsgcPlannerItemEvent` | [TsgcPlannerItemEvent](../types/TsgcPlannerItemEvent.md) | `__property TsgcPlannerItemEvent OnItemClick;` |
| `OnItemDblClick: TsgcPlannerItemEvent` | [TsgcPlannerItemEvent](../types/TsgcPlannerItemEvent.md) | `__property TsgcPlannerItemEvent OnItemDblClick;` |
| `OnBeginEdit: TsgcPlannerItemBeginEditEvent` | [TsgcPlannerItemBeginEditEvent](../types/TsgcPlannerItemBeginEditEvent.md) | `__property TsgcPlannerItemBeginEditEvent OnBeginEdit;` |
| `OnEndEdit: TsgcPlannerItemEndEditEvent` | [TsgcPlannerItemEndEditEvent](../types/TsgcPlannerItemEndEditEvent.md) | `__property TsgcPlannerItemEndEditEvent OnEndEdit;` |
| `OnItemDelete: TsgcPlannerItemAcceptEvent` | [TsgcPlannerItemAcceptEvent](../types/TsgcPlannerItemAcceptEvent.md) | `__property TsgcPlannerItemAcceptEvent OnItemDelete;` |
| `OnSelectionChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnSelectionChange;` |
| `OnItemCreate: TsgcPlannerSchedulerItemCreateEvent` | [TsgcPlannerSchedulerItemCreateEvent](../types/TsgcPlannerSchedulerItemCreateEvent.md) | `__property TsgcPlannerSchedulerItemCreateEvent OnItemCreate;` |
| `OnRecurrenceEdit: TsgcPlannerRecurrenceEditEvent` | [TsgcPlannerRecurrenceEditEvent](../types/TsgcPlannerRecurrenceEditEvent.md) | `__property TsgcPlannerRecurrenceEditEvent OnRecurrenceEdit;` |
| `OnRecurrenceDelete: TsgcPlannerRecurrenceEditEvent` | [TsgcPlannerRecurrenceEditEvent](../types/TsgcPlannerRecurrenceEditEvent.md) | `__property TsgcPlannerRecurrenceEditEvent OnRecurrenceDelete;` |
| `OnDateChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDateChange;` |
| `OnViewChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnViewChange;` |
| `OnDrawItem: TsgcPlannerDrawItemEvent` | [TsgcPlannerDrawItemEvent](../types/TsgcPlannerDrawItemEvent.md) | `__property TsgcPlannerDrawItemEvent OnDrawItem;` |
| `OnAfterDrawItem: TsgcPlannerAfterDrawItemEvent` | [TsgcPlannerAfterDrawItemEvent](../types/TsgcPlannerAfterDrawItemEvent.md) | `__property TsgcPlannerAfterDrawItemEvent OnAfterDrawItem;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |
| `OnMouseWheel: TMouseWheelEvent` | `TMouseWheelEvent` | `__property TMouseWheelEvent OnMouseWheel;` |
| `OnMouseEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseEnter;` |
| `OnMouseLeave: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseLeave;` |
| `OnPainting` |  | `__property OnPainting;` |
| `OnPaint` |  | `__property OnPaint;` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |
| `OnResized` |  | `__property OnResized;` |
| `OnSmartPaste: TsgcPlannerSmartPasteEvent` | [TsgcPlannerSmartPasteEvent](../types/TsgcPlannerSmartPasteEvent.md) | `__property TsgcPlannerSmartPasteEvent OnSmartPaste;` |

## Methods

Delphi

```pascal
procedure GoToday;
procedure Next;
procedure Prior;
procedure ScrollToTime(const aTime: TDateTime);
procedure VisibleRange(out aStart, aFinish: TDateTime);
procedure UpdateScrollBars;
function BarRect(aVertical: Boolean): TRectF;
function ThumbRect(aVertical: Boolean): TRectF;
function BarPartAt(X, Y: Single): TsgcPlannerBarPart;
function ItemAt(X, Y: Single): TsgcPlannerItem;
function ScrollToItem(const aId: string): Boolean;
procedure SaveToPNG(aStream: TStream; aWidth: Integer = 0; aHeight: Integer = 0; aScale: Double = 0);
procedure SaveToSVG(aStream: TStream; aWidth: Integer = 0; aHeight: Integer = 0; aScale: Double = 0);
function CreatePrintSource: TsgcUIPageSource;
procedure Print(aShowDialog: Boolean = True);
function ShowPrintPreview: Boolean;
procedure ExportToPDF(const aFileName: string);
function SmartPaste(const aText: string; aTarget: TsgcPlannerSmartPasteTarget = pspAuto): Boolean;
function SmartPasteAsync(const aText: string; aTarget: TsgcPlannerSmartPasteTarget = pspAuto): Boolean;
procedure SmartPasteUndo;
function SmartPasteCanUndo: Boolean;
class function DetectPixelOrder(var aData: TBitmapData) : TsgcUIFMXPixelOrder;
class procedure CopyToBitmapData(aRasterizer: TsgcUIRasterizer; var aData: TBitmapData);
procedure ContentChanged;
procedure OverlayChanged;
function ResolvedBiDiMode: TBiDiMode;
function LogicalPoint(X, Y: Single): TPointF;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
void __fastcall GoToday();
void __fastcall Next();
void __fastcall Prior();
void __fastcall ScrollToTime(const System::TDateTime aTime);
void __fastcall VisibleRange(System::TDateTime &aStart, System::TDateTime &aFinish);
void __fastcall UpdateScrollBars();
TRectF __fastcall BarRect(bool aVertical);
TRectF __fastcall ThumbRect(bool aVertical);
TsgcPlannerBarPart __fastcall BarPartAt(float X, float Y);
TsgcPlannerItem * __fastcall ItemAt(float X, float Y);
bool __fastcall ScrollToItem(const UnicodeString aId);
void __fastcall SaveToPNG(TStream * aStream, int aWidth = 0, int aHeight = 0, double aScale = 0);
void __fastcall SaveToSVG(TStream * aStream, int aWidth = 0, int aHeight = 0, double aScale = 0);
TsgcUIPageSource * __fastcall CreatePrintSource();
void __fastcall Print(bool aShowDialog = True);
bool __fastcall ShowPrintPreview();
void __fastcall ExportToPDF(const UnicodeString aFileName);
bool __fastcall SmartPaste(const UnicodeString aText, TsgcPlannerSmartPasteTarget aTarget = pspAuto);
bool __fastcall SmartPasteAsync(const UnicodeString aText, TsgcPlannerSmartPasteTarget aTarget = pspAuto);
void __fastcall SmartPasteUndo();
bool __fastcall SmartPasteCanUndo();
static TsgcUIFMXPixelOrder __fastcall DetectPixelOrder(TBitmapData &aData);
static void __fastcall CopyToBitmapData(TsgcUIRasterizer * aRasterizer, TBitmapData &aData);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TBiDiMode __fastcall ResolvedBiDiMode();
TPointF __fastcall LogicalPoint(float X, float Y);
TsgcUIAccElement * __fastcall GetAccRoot();
```

