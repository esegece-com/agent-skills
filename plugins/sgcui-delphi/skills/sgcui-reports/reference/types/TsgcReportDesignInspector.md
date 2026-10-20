# TsgcReportDesignInspector

kind: class
unit: sgcReportDesign_Inspector

## Properties

| Delphi | Type |
| --- | --- |
| `Document: TsgcReportDesignDocument (read-only)` | [TsgcReportDesignDocument](./TsgcReportDesignDocument.md) |
| `Count: Integer (read-only)` | `Integer` |
| `Properties[aIndex: Integer]: TsgcReportDesignProperty (read-only)` | [TsgcReportDesignProperty](./TsgcReportDesignProperty.md) |
| `DataSourceCount: Integer (read-only)` | `Integer` |
| `DataSources[aIndex: Integer]: TsgcReportDataSource (read-only)` | [TsgcReportDataSource](./TsgcReportDataSource.md) |
| `PageName: string` | `string` |
| `LastError: string (read-only)` | `string` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChanged: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure Build;
function Find(const aPath: string): TsgcReportDesignProperty;
function SetValue(const aPath, aValue: string): Boolean;
function RemoveUnusedAutoStyles: Integer;
procedure AddDataSource(aSource: TsgcReportDataSource);
procedure RemoveDataSource(aSource: TsgcReportDataSource);
procedure ClearDataSources;
procedure DocumentChange(Sender: TObject; aKind: TsgcReportDesignChangeKind; aObject: TObject);
procedure DocumentSelectionChange(Sender: TObject);
```

