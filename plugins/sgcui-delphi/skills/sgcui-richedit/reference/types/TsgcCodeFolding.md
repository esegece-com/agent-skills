# TsgcCodeFolding

kind: class
unit: sgcRichEdit_Code_Fold

## Properties

| Delphi | Type |
| --- | --- |
| `Regions[aIndex: Integer]: TsgcCodeFoldRegion (read-only)` | `TsgcCodeFoldRegion` |
| `Buffer: TsgcCodeBuffer (read-only)` | `TsgcCodeBuffer` |
| `Enabled: Boolean` | `Boolean` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure Rebuild(aEngine: TsgcCodeHighlightEngine);
procedure LinesChanged(aFirst, aOldCount, aNewCount: Integer);
function Count: Integer;
function RegionStartingAt(aLine: Integer): Integer;
function InnermostAt(aLine: Integer): Integer;
function Collapse(aIndex: Integer): Boolean;
function Expand(aIndex: Integer): Boolean;
function Toggle(aIndex: Integer): Boolean;
procedure CollapseAll;
procedure ExpandAll;
function ExpandToShow(aLine: Integer): Boolean;
function RowCount: Integer;
function RowToLine(aRow: Integer): Integer;
function LineToRow(aLine: Integer): Integer;
function IsVisible(aLine: Integer): Boolean;
function NextVisibleLine(aLine, aDelta: Integer): Integer;
```

