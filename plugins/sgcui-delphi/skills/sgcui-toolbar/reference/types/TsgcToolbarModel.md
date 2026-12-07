# TsgcToolbarModel

kind: class
unit: sgcToolbar_Model

## Properties

| Delphi | Type |
| --- | --- |
| `HotIndex: Integer` | `Integer` |
| `PressedIndex: Integer` | `Integer` |
| `FocusedIndex: Integer` | `Integer` |
| `HasOverflow: Boolean (read-only)` | `Boolean` |
| `OverflowRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) |
| `OverflowCount: Integer (read-only)` | `Integer` |
| `OverflowItem[Index: Integer]: TsgcToolbarItem (read-only)` | [TsgcToolbarItem](./TsgcToolbarItem.md) |
| `Owner: TPersistent` | `TPersistent` |
| `CommandSource: TsgcToolbarCommandSource (read-only)` | [TsgcToolbarCommandSource](./TsgcToolbarCommandSource.md) |
| `Items: TsgcToolbarItems` | [TsgcToolbarItems](./TsgcToolbarItems.md) |
| `ShowCaptions: Boolean` | `Boolean` |
| `ButtonSize: Integer` | `Integer` |
| `Spacing: Integer` | `Integer` |
| `Padding: Integer` | `Integer` |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |
| `OnGetImage: TsgcToolbarImageEvent` | [TsgcToolbarImageEvent](./TsgcToolbarImageEvent.md) |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure BeginUpdate;
procedure EndUpdate;
function GetAccent: TsgcUIColor;
function ShowsCaption(aItem: TsgcToolbarItem): Boolean;
function HasIcon(aItem: TsgcToolbarItem): Boolean;
procedure Layout(aWidth, aHeight: Integer; aScale: Double; aMeasure: TsgcToolbarMeasureEvent);
procedure Layout(aWidth, aHeight: Integer; aScale: Double; aCanvas: TsgcUICanvas);
function HitTest(aX, aY: Double): Integer;
procedure Render(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
```

