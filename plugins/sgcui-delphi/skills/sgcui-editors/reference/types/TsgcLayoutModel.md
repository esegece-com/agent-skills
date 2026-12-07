# TsgcLayoutModel

kind: class
unit: sgcEditors_Layout

## Properties

| Delphi | Type |
| --- | --- |
| `HiddenItems: TStrings (read-only)` | `TStrings` |
| `Items: TsgcLayoutItems` | [TsgcLayoutItems](./TsgcLayoutItems.md) |
| `Direction: TsgcLayoutDirection` | [TsgcLayoutDirection](./TsgcLayoutDirection.md) |
| `Columns: Integer` | `Integer` |
| `CaptionPosition: TsgcLayoutCaptionPosition` | [TsgcLayoutCaptionPosition](./TsgcLayoutCaptionPosition.md) |
| `AlignCaptions: Boolean` | `Boolean` |
| `CaptionWidth: Integer` | `Integer` |
| `Padding: Integer` | `Integer` |
| `ItemSpacing: Integer` | `Integer` |
| `CaptionSpacing: Integer` | `Integer` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure BeginUpdate;
procedure EndUpdate;
procedure Changed;
function FindItem(const aName: string): TsgcLayoutItem;
function MoveItem(aItem, aNewParent: TsgcLayoutItem; aIndex: Integer): Boolean;
procedure HideItem(const aName: string);
procedure ShowItem(const aName: string);
function SaveToJSON: string;
function LoadFromJSON(const aJSON: string): Boolean;
```

