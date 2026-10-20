# TsgcVCLDiagramPalette

unit: sgcDiagram_VCL

Add `sgcDiagram_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Model: TsgcDiagramPaletteModel (read-only)` | [TsgcDiagramPaletteModel](../types/TsgcDiagramPaletteModel.md) | `__property TsgcDiagramPaletteModel * Model /* read-only */;` |
| `SearchText: string` | `string` | `__property UnicodeString SearchText;` |
| `SearchBox: TEdit (read-only)` | `TEdit` | `__property TEdit * SearchBox /* read-only */;` |
| `DragPayload: string (read-only)` | `string` | `__property UnicodeString DragPayload /* read-only */;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |
| `DragCursor: TCursor` | `TCursor` | `__property TCursor DragCursor;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
| `View: TsgcVCLDiagramView` | [TsgcVCLDiagramView](../types/TsgcVCLDiagramView.md) | `__property TsgcVCLDiagramView * View;` |
| `Items: TsgcDiagramPaletteItems` | [TsgcDiagramPaletteItems](../types/TsgcDiagramPaletteItems.md) | `__property TsgcDiagramPaletteItems * Items;` |
| `Libraries: TStrings` | `TStrings` | `__property TStrings * Libraries;` |
| `ShowSearch: Boolean` | `Boolean` | `__property bool ShowSearch;` |
| `IconSize: Integer` | `Integer` | `__property int IconSize;` |
| `ShowCaptions: Boolean` | `Boolean` | `__property bool ShowCaptions;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnItemClick: TsgcDiagramPaletteItemEvent` | [TsgcDiagramPaletteItemEvent](../types/TsgcDiagramPaletteItemEvent.md) | `__property TsgcDiagramPaletteItemEvent OnItemClick;` |

## Methods

Delphi

```pascal
procedure LoadDefaultItems;
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
void __fastcall LoadDefaultItems();
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TPoint __fastcall ClientToLogical(const TPoint &aPoint);
TRect __fastcall LogicalToClient(const TRect &aRect);
TsgcUIAccElement * __fastcall GetAccRoot();
```

