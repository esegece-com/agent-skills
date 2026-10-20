# TsgcRibbonItem

kind: class
unit: sgcToolbar_Ribbon_Model

## Properties

| Delphi | Type |
| --- | --- |
| `Group: TsgcRibbonGroup (read-only)` | [TsgcRibbonGroup](./TsgcRibbonGroup.md) |
| `BoundsRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) |
| `DropdownRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) |
| `Shown: Boolean (read-only)` | `Boolean` |
| `InGroupLevel: TsgcRibbonGroupLevel (read-only)` | [TsgcRibbonGroupLevel](./TsgcRibbonGroupLevel.md) |
| `LayoutSize: TsgcRibbonItemSize (read-only)` | [TsgcRibbonItemSize](./TsgcRibbonItemSize.md) |
| `LayoutShowCaption: Boolean (read-only)` | `Boolean` |
| `GalleryColumns: Integer (read-only)` | `Integer` |
| `EffectiveKeyTip: string (read-only)` | `string` |
| `Name: string` | `string` |
| `Kind: TsgcRibbonItemKind` | [TsgcRibbonItemKind](./TsgcRibbonItemKind.md) |
| `Caption: string` | `string` |
| `Hint: string` | `string` |
| `KeyTip: string` | `string` |
| `Glyph: string` | `string` |
| `MirrorGlyph: Boolean` | `Boolean` |
| `ImageIndex: Integer` | `Integer` |
| `LargeImageIndex: Integer` | `Integer` |
| `Badge: string` | `string` |
| `BadgeColor: TsgcUIColor` | `TsgcUIColor` |
| `Size: TsgcRibbonItemSize` | [TsgcRibbonItemSize](./TsgcRibbonItemSize.md) |
| `ShowCaption: Boolean` | `Boolean` |
| `Enabled: Boolean` | `Boolean` |
| `Visible: Boolean` | `Boolean` |
| `Down: Boolean` | `Boolean` |
| `GroupIndex: Integer` | `Integer` |
| `Width: Integer` | `Integer` |
| `DropdownMenu: TComponent` | `TComponent` |
| `Text: string` | `string` |
| `Items: TStrings` | `TStrings` |
| `ItemIndex: Integer` | `Integer` |
| `ReadOnly: Boolean` | `Boolean` |
| `Gallery: TsgcRibbonGallery` | [TsgcRibbonGallery](./TsgcRibbonGallery.md) |
| `Tag: Integer` | `Integer` |
| `Action: TBasicAction` | `TBasicAction` |

## Events

| Delphi | Type |
| --- | --- |
| `OnClick: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function HasIcon: Boolean;
function Model: TsgcRibbonModel;
procedure Click(aComponent: TComponent = nil);
procedure InitiateAction;
```

