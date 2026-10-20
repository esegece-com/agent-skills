# TsgcCommandPaletteModel

kind: class
unit: sgcNavigation_Palette

## Properties

| Delphi | Type |
| --- | --- |
| `Results[Index: Integer]: TsgcCommandPaletteResult (read-only)` | [TsgcCommandPaletteResult](./TsgcCommandPaletteResult.md) |
| `ResultCount: Integer (read-only)` | `Integer` |
| `CommandCount: Integer (read-only)` | `Integer` |
| `ItemIndex: Integer` | `Integer` |
| `HotIndex: Integer (read-only)` | `Integer` |
| `TopIndex: Integer` | `Integer` |
| `Query: string` | `string` |
| `LayoutWidth: Integer (read-only)` | `Integer` |
| `LayoutHeight: Integer (read-only)` | `Integer` |
| `LayoutScale: Double (read-only)` | `Double` |
| `Commands: TsgcCommandPaletteCommands` | [TsgcCommandPaletteCommands](./TsgcCommandPaletteCommands.md) |
| `Sources: TsgcCommandPaletteSources` | [TsgcCommandPaletteSources](./TsgcCommandPaletteSources.md) |
| `Recent: TStrings` | `TStrings` |
| `MaxRecent: Integer` | `Integer` |
| `ShowDisabled: Boolean` | `Boolean` |
| `ShowCategory: Boolean` | `Boolean` |
| `ShowIcons: Boolean` | `Boolean` |
| `Placeholder: string` | `string` |
| `MaxResults: Integer` | `Integer` |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |
| `OnExecute: TsgcCommandPaletteExecuteEvent` | [TsgcCommandPaletteExecuteEvent](./TsgcCommandPaletteExecuteEvent.md) |
| `OnFilter: TsgcCommandPaletteFilterEvent` | [TsgcCommandPaletteFilterEvent](./TsgcCommandPaletteFilterEvent.md) |
| `OnShow: TNotifyEvent` | `TNotifyEvent` |
| `OnClose: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function GetNamePath: string;
procedure Refresh;
function Execute(aResultIndex: Integer): Boolean;
procedure AddRecent(const aId: string);
function SaveRecent: string;
function LoadRecent(const aJSON: string): Boolean;
function GetSourceImage(aResultIndex: Integer; out aImage: TsgcUIImage): Boolean;
procedure Layout(aWidth, aHeight: Integer; aScale: Double = 1; aCanvas: TsgcUICanvas = nil);
function HitTest(aX, aY: Double): Integer;
function RowHeight(aIndex: Integer; aScale: Double = 1): Double;
function IsSelectable(aIndex: Integer): Boolean;
function NextSelectable(aIndex: Integer): Integer;
function PrevSelectable(aIndex: Integer): Integer;
function FirstSelectable: Integer;
function LastSelectable: Integer;
function PageRows: Integer;
function MaxTopIndex: Integer;
function EnsureVisible(aIndex: Integer): Boolean;
function ScrollBy(aRows: Integer): Boolean;
procedure SetHot(aIndex: Integer);
function GetAccent: TsgcUIColor;
procedure DoShow;
procedure DoClose;
```

