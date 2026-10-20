# TsgcGridDetailSet

kind: class
unit: sgcGrid_Detail

## Properties

| Delphi | Type |
| --- | --- |
| `Views[Index: Integer]: TsgcGridDetailView (read-only)` | `TsgcGridDetailView` |
| `Master: TsgcGridData (read-only)` | `TsgcGridData` |
| `Options: TsgcGridDetailOptions (read-only)` | `TsgcGridDetailOptions` |
| `SourceData: TsgcGridData (read-only)` | `TsgcGridData` |
| `Version: Cardinal (read-only)` | `Cardinal` |

## Events

| Delphi | Type |
| --- | --- |
| `OnGetDetailData: TsgcGridGetDetailDataEvent` | `TsgcGridGetDetailDataEvent` |
| `OnSourceChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
function Active: Boolean;
function MasterKey(aRow: Integer): string;
function Expanded(aRow: Integer): Boolean;
procedure SetExpanded(aRow: Integer; aExpanded: Boolean);
function ExpandedByKey(const aKey: string): Boolean;
procedure SetExpandedByKey(const aKey: string; aExpanded: Boolean);
procedure CollapseAll;
function View(aRow: Integer): TsgcGridDetailView;
function ViewByKey(const aKey: string): TsgcGridDetailView;
procedure Update;
procedure Refresh;
function Count: Integer;
```

