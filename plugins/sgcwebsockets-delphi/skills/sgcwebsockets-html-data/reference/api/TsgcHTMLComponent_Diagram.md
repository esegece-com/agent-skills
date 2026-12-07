# TsgcHTMLComponent_Diagram

unit: sgcHTML_Component_Diagram
Edition: All-Access

Add `sgcHTML_Component_Diagram` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `SharedLock: TCriticalSection` | `TCriticalSection` | `__property TCriticalSection * SharedLock;` |
| `Nodes: TsgcHTMLDiagramNodes` | [TsgcHTMLDiagramNodes](../types/TsgcHTMLDiagramNodes.md) | `__property TsgcHTMLDiagramNodes * Nodes;` |
| `Connections: TsgcHTMLDiagramConnections` | [TsgcHTMLDiagramConnections](../types/TsgcHTMLDiagramConnections.md) | `__property TsgcHTMLDiagramConnections * Connections;` |
| `DiagramID: string` | `string` | `__property UnicodeString DiagramID;` |
| `DiagramWidth: Integer` | `Integer` | `__property int DiagramWidth;` |
| `DiagramHeight: Integer` | `Integer` | `__property int DiagramHeight;` |
| `Layout: TsgcHTMLDiagramLayout` | [TsgcHTMLDiagramLayout](../types/TsgcHTMLDiagramLayout.md) | `__property TsgcHTMLDiagramLayout Layout;` |
| `LayoutDirection: TsgcHTMLDiagramDirection` | [TsgcHTMLDiagramDirection](../types/TsgcHTMLDiagramDirection.md) | `__property TsgcHTMLDiagramDirection LayoutDirection;` |
| `NodeSpacing: Integer` | `Integer` | `__property int NodeSpacing;` |
| `LevelSpacing: Integer` | `Integer` | `__property int LevelSpacing;` |
| `ConnectorStyle: TsgcHTMLDiagramConnector` | [TsgcHTMLDiagramConnector](../types/TsgcHTMLDiagramConnector.md) | `__property TsgcHTMLDiagramConnector ConnectorStyle;` |
| `OrgChart: Boolean` | `Boolean` | `__property bool OrgChart;` |
| `ShowExportButton: Boolean` | `Boolean` | `__property bool ShowExportButton;` |
| `Editable: Boolean` | `Boolean` | `__property bool Editable;` |
| `ShowToolbar: Boolean` | `Boolean` | `__property bool ShowToolbar;` |
| `SnapToGrid: Integer` | `Integer` | `__property int SnapToGrid;` |
| `ActionURL: string` | `string` | `__property UnicodeString ActionURL;` |
| `LiveSync: Boolean` | `Boolean` | `__property bool LiveSync;` |
| `HTML: string (read-only)` | `string` | `__property UnicodeString HTML /* read-only */;` |
| `ColumnWidthSet: Boolean (read-only)` | `Boolean` | `__property bool ColumnWidthSet /* read-only */;` |
| `PageBuilder: TsgcHTMLPageBuilder` | [TsgcHTMLPageBuilder](../types/TsgcHTMLPageBuilder.md) | `__property TsgcHTMLPageBuilder * PageBuilder;` |
| `Section: string` | `string` | `__property UnicodeString Section;` |
| `SectionTitle: string` | `string` | `__property UnicodeString SectionTitle;` |
| `SectionOrder: Integer` | `Integer` | `__property int SectionOrder;` |
| `ColumnWidth: TsgcHTMLColWidth` | [TsgcHTMLColWidth](../types/TsgcHTMLColWidth.md) | `__property TsgcHTMLColWidth ColumnWidth;` |
| `RowGroup: Integer` | `Integer` | `__property int RowGroup;` |
| `ComponentVisible: Boolean` | `Boolean` | `__property bool ComponentVisible;` |
| `DataSource: TDataSource` | `TDataSource` | `__property TDataSource * DataSource;` |
| `DataAutoRefresh: Boolean` | `Boolean` | `__property bool DataAutoRefresh;` |
| `HTMXEngine: TComponent` | `TComponent` | `__property TComponent * HTMXEngine;` |
| `ElementID: string` | `string` | `__property UnicodeString ElementID;` |
| `CSSClass: string` | `string` | `__property UnicodeString CSSClass;` |
| `Style: string` | `string` | `__property UnicodeString Style;` |
| `Attributes: string` | `string` | `__property UnicodeString Attributes;` |
| `Slot: string` | `string` | `__property UnicodeString Slot;` |
| `AriaLabel: string` | `string` | `__property UnicodeString AriaLabel;` |
| `AriaRole: string` | `string` | `__property UnicodeString AriaRole;` |
| `AriaDescribedBy: string` | `string` | `__property UnicodeString AriaDescribedBy;` |
| `Left` |  | `__property Left;` |
| `Top` |  | `__property Top;` |
| `Width` |  | `__property Width;` |
| `Height` |  | `__property Height;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnNodeMove: TsgcHTMLDiagramNodeMoveEvent` | [TsgcHTMLDiagramNodeMoveEvent](../types/TsgcHTMLDiagramNodeMoveEvent.md) | `__property TsgcHTMLDiagramNodeMoveEvent OnNodeMove;` |
| `OnNodeAdd: TsgcHTMLDiagramNodeAddEvent` | [TsgcHTMLDiagramNodeAddEvent](../types/TsgcHTMLDiagramNodeAddEvent.md) | `__property TsgcHTMLDiagramNodeAddEvent OnNodeAdd;` |
| `OnNodeDelete: TsgcHTMLDiagramNodeDeleteEvent` | [TsgcHTMLDiagramNodeDeleteEvent](../types/TsgcHTMLDiagramNodeDeleteEvent.md) | `__property TsgcHTMLDiagramNodeDeleteEvent OnNodeDelete;` |
| `OnConnect: TsgcHTMLDiagramConnectEvent` | [TsgcHTMLDiagramConnectEvent](../types/TsgcHTMLDiagramConnectEvent.md) | `__property TsgcHTMLDiagramConnectEvent OnConnect;` |
| `OnDisconnect: TsgcHTMLDiagramConnectEvent` | [TsgcHTMLDiagramConnectEvent](../types/TsgcHTMLDiagramConnectEvent.md) | `__property TsgcHTMLDiagramConnectEvent OnDisconnect;` |
| `OnLabelChange: TsgcHTMLDiagramLabelChangeEvent` | [TsgcHTMLDiagramLabelChangeEvent](../types/TsgcHTMLDiagramLabelChangeEvent.md) | `__property TsgcHTMLDiagramLabelChangeEvent OnLabelChange;` |
| `OnLayout: TsgcHTMLDiagramLayoutEvent` | [TsgcHTMLDiagramLayoutEvent](../types/TsgcHTMLDiagramLayoutEvent.md) | `__property TsgcHTMLDiagramLayoutEvent OnLayout;` |
| `OnDataChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDataChanged;` |
| `OnBeforeRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnBeforeRefresh;` |
| `OnAfterRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnAfterRefresh;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |

## Methods

Delphi

```pascal
function AddNode(const aID, aText: string; aX, aY: Integer; aColor: TsgcHTMLColor = hcPrimary; aShape: TsgcHTMLDiagramNodeShape = nsRoundedRect): TsgcHTMLDiagramNode;
procedure Connect(const aFromID, aToID: string; const aLabel_: string = '');
procedure ApplyLayout;
function GetSVG: string;
function ToJSON: string;
function LoadFromJSON(const aJSON: string): Boolean;
procedure Lock;
procedure Unlock;
function GetLiveSyncFragmentHTML: string;
function GetDiagramFragmentHTML: string;
function DispatchComponentEvent(const aEvent: string; const aParams: TStrings; var aResponse: string): Boolean;
function ServesComponentFiles: Boolean;
function MaxComponentEventBody: Int64;
function DispatchComponentFile(const aParams: TStrings; var aStatus: Integer; var aContentType: string; const aHeaders: TStrings; var aStream: TStream): Boolean;
```

C++Builder

```cpp
TsgcHTMLDiagramNode * __fastcall AddNode(const UnicodeString aID, const UnicodeString aText, int aX, int aY, TsgcHTMLColor aColor = hcPrimary, TsgcHTMLDiagramNodeShape aShape = nsRoundedRect);
void __fastcall Connect(const UnicodeString aFromID, const UnicodeString aToID, const UnicodeString aLabel_ = '');
void __fastcall ApplyLayout();
UnicodeString __fastcall GetSVG();
UnicodeString __fastcall ToJSON();
bool __fastcall LoadFromJSON(const UnicodeString aJSON);
void __fastcall Lock();
void __fastcall Unlock();
UnicodeString __fastcall GetLiveSyncFragmentHTML();
UnicodeString __fastcall GetDiagramFragmentHTML();
bool __fastcall DispatchComponentEvent(const UnicodeString aEvent, TStrings * const aParams, UnicodeString &aResponse);
bool __fastcall ServesComponentFiles();
long long __fastcall MaxComponentEventBody();
bool __fastcall DispatchComponentFile(TStrings * const aParams, int &aStatus, UnicodeString &aContentType, TStrings * const aHeaders, TStream * &aStream);
```

