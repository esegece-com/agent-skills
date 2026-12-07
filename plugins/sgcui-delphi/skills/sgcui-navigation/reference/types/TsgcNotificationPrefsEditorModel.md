# TsgcNotificationPrefsEditorModel

kind: class
unit: sgcNavigation_NotifyPrefs

## Properties

| Delphi | Type |
| --- | --- |
| `FocusRow: Integer (read-only)` | `Integer` |
| `FocusColumn: Integer (read-only)` | `Integer` |
| `HotRow: Integer (read-only)` | `Integer` |
| `HotColumn: Integer (read-only)` | `Integer` |
| `LayoutWidth: Integer (read-only)` | `Integer` |
| `LayoutHeight: Integer (read-only)` | `Integer` |
| `LayoutScale: Double (read-only)` | `Double` |
| `Preferences: TsgcNotificationPreferences` | [TsgcNotificationPreferences](./TsgcNotificationPreferences.md) |
| `RowHeight: Integer` | `Integer` |
| `ShowFocus: Boolean` | `Boolean` |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |
| `OnToggle: TsgcNotificationToggleEvent` | [TsgcNotificationToggleEvent](./TsgcNotificationToggleEvent.md) |

## Methods

```pascal
function RowCount: Integer;
function ColumnCount: Integer;
function ColumnChannel(aColumn: Integer): TsgcNotificationChannel;
function ColumnOf(aChannel: TsgcNotificationChannel): Integer;
function RowCategory(aRow: Integer): TsgcNotificationCategory;
function RowCaption(aRow: Integer): string;
function IsChecked(aRow, aColumn: Integer): Boolean;
function Toggle(aRow, aColumn: Integer): Boolean;
procedure Layout(aWidth, aHeight: Integer; aScale: Double = 1);
function HeaderRect: TsgcUIRect;
function CellRect(aRow, aColumn: Integer): TsgcUIRect;
function CheckRect(aRow, aColumn: Integer): TsgcUIRect;
function HitTest(aX, aY: Double): TsgcNotificationPrefsHit;
function KeyDown(aKey: TsgcNotificationPrefsKey; aRightToLeft: Boolean = False): Boolean;
function Click(aX, aY: Double): Boolean;
function PointerMove(aX, aY: Double): Boolean;
procedure PointerLeave;
procedure SetFocusCell(aRow, aColumn: Integer);
procedure SetHotCell(aRow, aColumn: Integer);
```

