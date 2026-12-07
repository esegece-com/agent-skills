# TsgcLayoutItem

kind: class
unit: sgcEditors_Layout

## Properties

| Delphi | Type |
| --- | --- |
| `Parent: TsgcLayoutItem (read-only)` | [TsgcLayoutItem](./TsgcLayoutItem.md) |
| `Bounds: TsgcUIRect` | [TsgcUIRect](./TsgcUIRect.md) |
| `CaptionRect: TsgcUIRect` | [TsgcUIRect](./TsgcUIRect.md) |
| `ControlRect: TsgcUIRect` | [TsgcUIRect](./TsgcUIRect.md) |
| `HeaderRect: TsgcUIRect` | [TsgcUIRect](./TsgcUIRect.md) |
| `IsShown: Boolean` | `Boolean` |
| `Required: Boolean` | `Boolean` |
| `Badge: string` | `string` |
| `UserHidden: Boolean` | `Boolean` |
| `Name: string` | `string` |
| `Kind: TsgcLayoutItemKind` | [TsgcLayoutItemKind](./TsgcLayoutItemKind.md) |
| `Caption: string` | `string` |
| `CaptionPosition: TsgcLayoutCaptionPosition` | [TsgcLayoutCaptionPosition](./TsgcLayoutCaptionPosition.md) |
| `Visible: Boolean` | `Boolean` |
| `Direction: TsgcLayoutDirection` | [TsgcLayoutDirection](./TsgcLayoutDirection.md) |
| `Columns: Integer` | `Integer` |
| `ColumnSpan: Integer` | `Integer` |
| `HAlign: TsgcLayoutHAlign` | [TsgcLayoutHAlign](./TsgcLayoutHAlign.md) |
| `VAlign: TsgcLayoutVAlign` | [TsgcLayoutVAlign](./TsgcLayoutVAlign.md) |
| `Width: Integer` | `Integer` |
| `Height: Integer` | `Integer` |
| `MinWidth: Integer` | `Integer` |
| `MaxWidth: Integer` | `Integer` |
| `MinHeight: Integer` | `Integer` |
| `MaxHeight: Integer` | `Integer` |
| `ShowBorder: Boolean` | `Boolean` |
| `ActiveTab: Integer` | `Integer` |
| `Items: TsgcLayoutItems` | [TsgcLayoutItems](./TsgcLayoutItems.md) |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function HasControl: Boolean;
procedure DoMeasureControl(out aWidth, aHeight: Double);
function IsContainer: Boolean;
```

