# TsgcDiagramPaletteModel

kind: class
unit: sgcDiagram_Palette

## Properties

| Delphi | Type |
| --- | --- |
| `Items: TsgcDiagramPaletteItems` | [TsgcDiagramPaletteItems](./TsgcDiagramPaletteItems.md) |
| `IconSize: Integer` | `Integer` |
| `ShowCaptions: Boolean` | `Boolean` |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `Scale: Double` | `Double` |
| `Width: Integer (read-only)` | `Integer` |
| `Height: Integer (read-only)` | `Integer` |
| `ScrollOffset: Integer` | `Integer` |
| `ItemIndex: Integer` | `Integer` |
| `Libraries: TStrings` | `TStrings` |
| `SearchText: string` | `string` |
| `VisibleItemCount: Integer (read-only)` | `Integer` |
| `Collapsed[const aCategory: string]: Boolean` | `Boolean` |
| `CategoryCount: Integer (read-only)` | `Integer` |
| `Categories[aIndex: Integer]: string (read-only)` | `string` |
| `Columns: Integer (read-only)` | `Integer` |
| `ContentHeight: Integer (read-only)` | `Integer` |
| `CellWidth: Integer (read-only)` | `Integer` |
| `CellHeight: Integer (read-only)` | `Integer` |
| `Hover: TsgcDiagramPaletteHit (read-only)` | [TsgcDiagramPaletteHit](./TsgcDiagramPaletteHit.md) |
| `HoverIndex: Integer (read-only)` | `Integer` |
| `Dragging: Boolean (read-only)` | `Boolean` |
| `Painter: TsgcDiagramPainter (read-only)` | [TsgcDiagramPainter](./TsgcDiagramPainter.md) |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |
| `OnItemClick: TsgcDiagramPaletteItemEvent` | [TsgcDiagramPaletteItemEvent](./TsgcDiagramPaletteItemEvent.md) |
| `OnStartDrag: TsgcDiagramPaletteDragEvent` | [TsgcDiagramPaletteDragEvent](./TsgcDiagramPaletteDragEvent.md) |

## Methods

```pascal
procedure LoadDefaultItems;
procedure LoadLibrary(const aLibrary: string);
function IconReady(aIndex: Integer): Boolean;
procedure SetSize(aWidth, aHeight: Integer);
function HitTest(const aX, aY: Double): TsgcDiagramPaletteHit;
function ItemBounds(aIndex: Integer): TsgcDiagramRect;
function HeaderBounds(const aCategory: string): TsgcDiagramRect;
procedure ToggleCategory(const aCategory: string);
procedure ScrollBy(aDelta: Integer);
function MaxScroll: Integer;
procedure MouseDown(const aX, aY: Double);
procedure MouseMove(const aX, aY: Double);
procedure MouseUp(const aX, aY: Double);
procedure MouseLeave;
function Payload(aIndex: Integer): string;
procedure Paint(aCanvas: TsgcUICanvas);
procedure PaintIcon(aCanvas: TsgcUICanvas; aIndex, aLeft, aTop, aSize: Integer);
```

