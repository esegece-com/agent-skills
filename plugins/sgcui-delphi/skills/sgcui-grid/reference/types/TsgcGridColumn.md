# TsgcGridColumn

kind: class
unit: sgcGrid_Columns

## Properties

| Delphi | Type |
| --- | --- |
| `Filter: TsgcGridColumnFilter (read-only)` | [TsgcGridColumnFilter](./TsgcGridColumnFilter.md) |
| `FieldName: string` | `string` |
| `Caption: string` | `string` |
| `DataType: TsgcGridDataType` | [TsgcGridDataType](./TsgcGridDataType.md) |
| `Width: Integer` | `Integer` |
| `MinWidth: Integer` | `Integer` |
| `MaxWidth: Integer` | `Integer` |
| `Alignment: TsgcGridAlignment` | [TsgcGridAlignment](./TsgcGridAlignment.md) |
| `DisplayFormat: string` | `string` |
| `TrueValue: string` | `string` |
| `FalseValue: string` | `string` |
| `Visible: Boolean` | `Boolean` |
| `Editable: Boolean` | `Boolean` |
| `SortOrder: TsgcGridSortOrder` | [TsgcGridSortOrder](./TsgcGridSortOrder.md) |
| `SortIndex: Integer` | `Integer` |
| `Tag: Integer` | `Integer` |
| `PickList: TStrings` | `TStrings` |
| `GroupIndex: Integer` | `Integer` |
| `SummaryType: TsgcGridSummaryType` | [TsgcGridSummaryType](./TsgcGridSummaryType.md) |
| `SummaryFormat: string` | `string` |
| `Band: Integer` | `Integer` |
| `CellKind: TsgcGridCellKind` | [TsgcGridCellKind](./TsgcGridCellKind.md) |
| `EditorKind: TsgcGridEditorKind` | [TsgcGridEditorKind](./TsgcGridEditorKind.md) |
| `FilterRowOperator: TsgcGridFilterOperator` | [TsgcGridFilterOperator](./TsgcGridFilterOperator.md) |
| `ProgressMin: Double` | `Double` |
| `ProgressMax: Double` | `Double` |
| `ProgressColor: TsgcUIColor` | `TsgcUIColor` |
| `SparklineColor: TsgcUIColor` | `TsgcUIColor` |
| `SparklineKind: TsgcGridSparklineKind` | [TsgcGridSparklineKind](./TsgcGridSparklineKind.md) |
| `TagSeparator: string` | `string` |
| `TagMaxVisible: Integer` | `Integer` |
| `TagColors: TsgcGridTagColors` | [TsgcGridTagColors](./TsgcGridTagColors.md) |
| `WordWrap: Boolean` | `Boolean` |
| `MemoLines: Integer` | `Integer` |
| `LookupItems: TStrings` | `TStrings` |
| `LookupKeyColumn: Integer` | `Integer` |
| `LookupDisplayColumn: Integer` | `Integer` |
| `LookupListFields: string` | `string` |
| `LinkField: string` | `string` |
| `HeaderImageIndex: Integer` | `Integer` |
| `HeaderButton: Boolean` | `Boolean` |
| `HeaderButtonImageIndex: Integer` | `Integer` |
| `ImagePreview: Boolean` | `Boolean` |
| `ShowInChooser: Boolean` | `Boolean` |
| `AutoFit: Boolean` | `Boolean` |
| `Formula: string` | `string` |
| `SpellCheck: Boolean` | `Boolean` |
| `Validation: TsgcGridColumnValidation` | [TsgcGridColumnValidation](./TsgcGridColumnValidation.md) |
| `CellMerging: Boolean` | `Boolean` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function IsNumeric: Boolean;
function EffectiveAlignment: TsgcGridAlignment;
```

