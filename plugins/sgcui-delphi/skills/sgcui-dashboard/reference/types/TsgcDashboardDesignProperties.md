# TsgcDashboardDesignProperties

kind: class
unit: sgcDashboard_Designer

## Properties

| Delphi | Type |
| --- | --- |
| `Count: Integer (read-only)` | `Integer` |
| `Items[Index: Integer]: TsgcDashboardDesignProperty (read-only)` | [TsgcDashboardDesignProperty](./TsgcDashboardDesignProperty.md) |

## Methods

```pascal
function Add(const aName, aCaption: string; aKind: TsgcDashboardDesignPropertyKind; const aValue: string) : TsgcDashboardDesignProperty;
function Find(const aName: string): TsgcDashboardDesignProperty;
procedure Clear;
```

