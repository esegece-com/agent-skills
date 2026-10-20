# TsgcNavigationItem

kind: class
unit: sgcNavigation_Model

## Properties

| Delphi | Type |
| --- | --- |
| `BoundsRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) |
| `Shown: Boolean (read-only)` | `Boolean` |
| `Separator: Boolean (read-only)` | `Boolean` |
| `Level: Integer (read-only)` | `Integer` |
| `Caption: string` | `string` |
| `Glyph: string` | `string` |
| `ImageIndex: Integer` | `Integer` |
| `Badge: string` | `string` |
| `IsGroup: Boolean` | `Boolean` |
| `Expanded: Boolean` | `Boolean` |
| `Enabled: Boolean` | `Boolean` |
| `Visible: Boolean` | `Boolean` |
| `Hint: string` | `string` |
| `Tag: TsgcNavigationTag` | `TsgcNavigationTag` |
| `Depth: Integer` | `Integer` |
| `Placement: TsgcNavigationItemPlacement` | [TsgcNavigationItemPlacement](./TsgcNavigationItemPlacement.md) |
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
```

