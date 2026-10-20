# TsgcToolbarItem

kind: class
unit: sgcToolbar_Model

## Properties

| Delphi | Type |
| --- | --- |
| `BoundsRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) |
| `Shown: Boolean (read-only)` | `Boolean` |
| `InOverflow: Boolean (read-only)` | `Boolean` |
| `Kind: TsgcToolbarItemKind` | [TsgcToolbarItemKind](./TsgcToolbarItemKind.md) |
| `Caption: string` | `string` |
| `Glyph: string` | `string` |
| `MirrorGlyph: Boolean` | `Boolean` |
| `ImageIndex: Integer` | `Integer` |
| `Hint: string` | `string` |
| `Enabled: Boolean` | `Boolean` |
| `Visible: Boolean` | `Boolean` |
| `Down: Boolean` | `Boolean` |
| `GroupIndex: Integer` | `Integer` |
| `Width: Integer` | `Integer` |
| `Badge: string` | `string` |
| `BadgeColor: TsgcUIColor` | `TsgcUIColor` |
| `Tag: Integer` | `Integer` |
| `DropdownMenu: TComponent` | `TComponent` |
| `Action: TBasicAction` | `TBasicAction` |

## Events

| Delphi | Type |
| --- | --- |
| `OnClick: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure Click(aComponent: TComponent = nil);
procedure InitiateAction;
function IsButton: Boolean;
```

