# TsgcFMXDockManager

unit: sgcNavigation_Dock_FMX

Add `sgcNavigation_Dock_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Model: TsgcDockManagerModel (read-only)` | [TsgcDockManagerModel](../types/TsgcDockManagerModel.md) | `__property TsgcDockManagerModel * Model /* read-only */;` |
| `Controller: TsgcDockManagerController (read-only)` | [TsgcDockManagerController](../types/TsgcDockManagerController.md) | `__property TsgcDockManagerController * Controller /* read-only */;` |
| `Panels: TsgcDockPanels` | [TsgcDockPanels](../types/TsgcDockPanels.md) | `__property TsgcDockPanels * Panels;` |
| `Images: TCustomImageList` | `TCustomImageList` | `__property TCustomImageList * Images;` |
| `SplitterSize: Integer` | `Integer` | `__property int SplitterSize;` |
| `MinPanelSize: Integer` | `Integer` | `__property int MinPanelSize;` |
| `AutoHideDelay: Integer` | `Integer` | `__property int AutoHideDelay;` |
| `AllowFloating: Boolean` | `Boolean` | `__property bool AllowFloating;` |
| `ShowDocumentArea: Boolean` | `Boolean` | `__property bool ShowDocumentArea;` |
| `DocumentTabSizing: TsgcNavigationTabSizing` | [TsgcNavigationTabSizing](../types/TsgcNavigationTabSizing.md) | `__property TsgcNavigationTabSizing DocumentTabSizing;` |
| `DocumentCloseButtons: TsgcNavigationTabCloseButtons` | [TsgcNavigationTabCloseButtons](../types/TsgcNavigationTabCloseButtons.md) | `__property TsgcNavigationTabCloseButtons DocumentCloseButtons;` |
| `DocumentShowNewButton: Boolean` | `Boolean` | `__property bool DocumentShowNewButton;` |
| `DocumentShowListButton: Boolean` | `Boolean` | `__property bool DocumentShowListButton;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` |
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
| `OnPanelClose: TsgcDockPanelCloseEvent` | [TsgcDockPanelCloseEvent](../types/TsgcDockPanelCloseEvent.md) | `__property TsgcDockPanelCloseEvent OnPanelClose;` |
| `OnPanelDock: TsgcDockPanelDockEvent` | [TsgcDockPanelDockEvent](../types/TsgcDockPanelDockEvent.md) | `__property TsgcDockPanelDockEvent OnPanelDock;` |
| `OnPanelStateChange: TsgcDockPanelEvent` | [TsgcDockPanelEvent](../types/TsgcDockPanelEvent.md) | `__property TsgcDockPanelEvent OnPanelStateChange;` |
| `OnActivePanelChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnActivePanelChange;` |
| `OnActiveDocumentChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnActiveDocumentChange;` |
| `OnRestorePanel: TsgcDockPanelRestoreEvent` | [TsgcDockPanelRestoreEvent](../types/TsgcDockPanelRestoreEvent.md) | `__property TsgcDockPanelRestoreEvent OnRestorePanel;` |
| `OnNewDocument: TsgcDockPanelEvent` | [TsgcDockPanelEvent](../types/TsgcDockPanelEvent.md) | `__property TsgcDockPanelEvent OnNewDocument;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |
| `OnMouseEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseEnter;` |
| `OnMouseLeave: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseLeave;` |
| `OnPainting` |  | `__property OnPainting;` |
| `OnPaint` |  | `__property OnPaint;` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |
| `OnResized` |  | `__property OnResized;` |

## Methods

Delphi

```pascal
function HandleFormKey(var Key: Word; var KeyChar: System.WideChar; Shift: TShiftState): Boolean;
function DockPanel(aPanel: TsgcDockPanel; aZone: TsgcDockZone; aTarget: TsgcDockPanel = nil): Boolean;
function FloatPanel(aPanel: TsgcDockPanel; aLeft, aTop: Integer): Boolean;
function ClosePanel(aPanel: TsgcDockPanel): Boolean;
procedure ShowPanel(aPanel: TsgcDockPanel);
procedure ActivatePanel(aPanel: TsgcDockPanel);
function SaveLayout: string;
procedure SaveLayoutToStream(aStream: TStream);
procedure SaveLayoutToFile(const aFileName: string);
function LoadLayout(const aJSON: string): Boolean;
function LoadLayoutFromStream(aStream: TStream): Boolean;
function LoadLayoutFromFile(const aFileName: string): Boolean;
function CommandCount: Integer;
function GetCommand(aIndex: Integer; var aInfo: TsgcUICommandInfo): Boolean;
function GetCommandImage(aIndex: Integer; out aImage: TsgcUIImage): Boolean;
function ExecuteCommand(aIndex: Integer): Boolean;
procedure UpdateCommands;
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
bool __fastcall HandleFormKey(unsigned short &Key, System.WideChar &KeyChar, TShiftState Shift);
bool __fastcall DockPanel(TsgcDockPanel * aPanel, TsgcDockZone aZone, TsgcDockPanel * aTarget = nil);
bool __fastcall FloatPanel(TsgcDockPanel * aPanel, int aLeft, int aTop);
bool __fastcall ClosePanel(TsgcDockPanel * aPanel);
void __fastcall ShowPanel(TsgcDockPanel * aPanel);
void __fastcall ActivatePanel(TsgcDockPanel * aPanel);
UnicodeString __fastcall SaveLayout();
void __fastcall SaveLayoutToStream(TStream * aStream);
void __fastcall SaveLayoutToFile(const UnicodeString aFileName);
bool __fastcall LoadLayout(const UnicodeString aJSON);
bool __fastcall LoadLayoutFromStream(TStream * aStream);
bool __fastcall LoadLayoutFromFile(const UnicodeString aFileName);
int __fastcall CommandCount();
bool __fastcall GetCommand(int aIndex, TsgcUICommandInfo &aInfo);
bool __fastcall GetCommandImage(int aIndex, TsgcUIImage &aImage);
bool __fastcall ExecuteCommand(int aIndex);
void __fastcall UpdateCommands();
static TsgcUIFMXPixelOrder __fastcall DetectPixelOrder(TBitmapData &aData);
static void __fastcall CopyToBitmapData(TsgcUIRasterizer * aRasterizer, TBitmapData &aData);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TBiDiMode __fastcall ResolvedBiDiMode();
TPointF __fastcall LogicalPoint(float X, float Y);
TsgcUIAccElement * __fastcall GetAccRoot();
```

