# TsgcVCLDockManager

unit: sgcNavigation_Dock_VCL

Add `sgcNavigation_Dock_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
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
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |

## Methods

Delphi

```pascal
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
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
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
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TPoint __fastcall ClientToLogical(const TPoint &aPoint);
TRect __fastcall LogicalToClient(const TRect &aRect);
TsgcUIAccElement * __fastcall GetAccRoot();
```

