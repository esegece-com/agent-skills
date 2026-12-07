# TsgcRibbonModel

kind: class
unit: sgcToolbar_Ribbon_Model

## Properties

| Delphi | Type |
| --- | --- |
| `ScrollPosition: Integer` | `Integer` |
| `LayoutScale: Double (read-only)` | `Double` |
| `LayoutWidth: Integer (read-only)` | `Integer` |
| `LayoutTab: Integer (read-only)` | `Integer` |
| `AppButtonRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) |
| `QATRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) |
| `QATCustomizeRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) |
| `QATExternal: Boolean` | `Boolean` |
| `QATExternalRect: TsgcUIRect` | [TsgcUIRect](./TsgcUIRect.md) |
| `TabRowRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) |
| `MinimizeRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) |
| `BodyRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) |
| `ScrollLeftRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) |
| `ScrollRightRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) |
| `HasScroll: Boolean (read-only)` | `Boolean` |
| `MaxScroll: Integer (read-only)` | `Integer` |
| `AppButtonEffectiveKeyTip: string (read-only)` | `string` |
| `HotHit: TsgcRibbonHit` | [TsgcRibbonHit](./TsgcRibbonHit.md) |
| `PressedHit: TsgcRibbonHit` | [TsgcRibbonHit](./TsgcRibbonHit.md) |
| `FocusedHit: TsgcRibbonHit` | [TsgcRibbonHit](./TsgcRibbonHit.md) |
| `KeyTipsVisible: Boolean (read-only)` | `Boolean` |
| `KeyTipScope: TsgcRibbonKeyTipScope (read-only)` | [TsgcRibbonKeyTipScope](./TsgcRibbonKeyTipScope.md) |
| `Owner: TPersistent` | `TPersistent` |
| `CommandSource: TsgcRibbonCommandSource (read-only)` | [TsgcRibbonCommandSource](./TsgcRibbonCommandSource.md) |
| `Tabs: TsgcRibbonTabs` | [TsgcRibbonTabs](./TsgcRibbonTabs.md) |
| `ActiveTab: Integer` | `Integer` |
| `Minimized: Boolean` | `Boolean` |
| `QuickAccess: TsgcRibbonQATItems` | [TsgcRibbonQATItems](./TsgcRibbonQATItems.md) |
| `QATPosition: TsgcRibbonQATPosition` | [TsgcRibbonQATPosition](./TsgcRibbonQATPosition.md) |
| `ShowQAT: Boolean` | `Boolean` |
| `ApplicationButtonCaption: string` | `string` |
| `ShowApplicationButton: Boolean` | `Boolean` |
| `BackstageCommands: TsgcRibbonBackstageCommands` | [TsgcRibbonBackstageCommands](./TsgcRibbonBackstageCommands.md) |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |
| `OnGetImage: TsgcRibbonImageEvent` | [TsgcRibbonImageEvent](./TsgcRibbonImageEvent.md) |
| `OnItemClick: TsgcRibbonItemEvent` | [TsgcRibbonItemEvent](./TsgcRibbonItemEvent.md) |
| `OnGalleryItemClick: TsgcRibbonGalleryItemEvent` | [TsgcRibbonGalleryItemEvent](./TsgcRibbonGalleryItemEvent.md) |
| `OnDialogLauncherClick: TsgcRibbonGroupEvent` | [TsgcRibbonGroupEvent](./TsgcRibbonGroupEvent.md) |
| `OnTabChange: TNotifyEvent` | `TNotifyEvent` |
| `OnMinimizedChange: TNotifyEvent` | `TNotifyEvent` |
| `OnQATChange: TNotifyEvent` | `TNotifyEvent` |
| `OnItemTextChange: TsgcRibbonItemEvent` | [TsgcRibbonItemEvent](./TsgcRibbonItemEvent.md) |
| `OnApplicationButtonClick: TNotifyEvent` | `TNotifyEvent` |
| `OnBackstageCommand: TsgcRibbonBackstageCommandEvent` | [TsgcRibbonBackstageCommandEvent](./TsgcRibbonBackstageCommandEvent.md) |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure BeginUpdate;
procedure EndUpdate;
function GetAccent: TsgcUIColor;
function FindItem(const aName: string): TsgcRibbonItem;
function FlatItemCount: Integer;
function FlatItem(aIndex: Integer): TsgcRibbonItem;
function FlatIndexOf(aItem: TsgcRibbonItem): Integer;
function ActiveTabItem: TsgcRibbonTab;
function PreferredHeight(aScale: Double = 1): Integer;
procedure Layout(aWidth: Integer; aScale: Double; aMeasure: TsgcToolbarMeasureEvent);
procedure Layout(aWidth: Integer; aScale: Double; aCanvas: TsgcUICanvas);
function HitTest(aX, aY: Double): TsgcRibbonHit;
procedure AssignKeyTips;
procedure Render(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
function SaveLayout: string;
procedure LoadLayout(const aJSON: string);
procedure SaveLayoutToFile(const aFileName: string);
procedure LoadLayoutFromFile(const aFileName: string);
procedure SaveLayoutToStream(aStream: TStream);
procedure LoadLayoutFromStream(aStream: TStream);
function QATOutside: Boolean;
procedure SetKeyTipState(aVisible: Boolean; aScope: TsgcRibbonKeyTipScope);
```

