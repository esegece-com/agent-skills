# TsgcDashboardFilter

kind: class
unit: sgcDashboard_Data

## Properties

| Delphi | Type |
| --- | --- |
| `Items[aIndex: Integer]: TsgcDashboardFilterCondition (read-only)` | `TsgcDashboardFilterCondition` |
| `Source: TsgcDashboardDataSource (read-only)` | `TsgcDashboardDataSource` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |
| `OnChanging: TsgcDashboardFilterChangingEvent` | `TsgcDashboardFilterChangingEvent` |

## Methods

```pascal
procedure SetValue(aTile: TComponent; const aField: string; const aValue: Variant);
procedure Remove(const aField: string);
procedure Clear;
function Count: Integer;
function Matches(const aTable: IsgcUITable; aRow: Integer; aSkipTile: TComponent = nil): Boolean;
```

