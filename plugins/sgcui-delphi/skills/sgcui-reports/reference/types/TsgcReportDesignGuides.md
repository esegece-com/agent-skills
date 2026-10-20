# TsgcReportDesignGuides

kind: class
unit: sgcReportDesign_Ruler

## Properties

| Delphi | Type |
| --- | --- |
| `Count: Integer (read-only)` | `Integer` |
| `Items[aIndex: Integer]: TsgcReportDesignGuide (read-only)` | `TsgcReportDesignGuide` |

## Methods

```pascal
function Add(aVertical: Boolean; const aPosition: Double; const aBandName: string = ''): Integer;
procedure Delete(aIndex: Integer);
procedure Clear;
procedure SetPosition(aIndex: Integer; const aPosition: Double);
function Find(aVertical: Boolean; const aBandName: string; const aPosition, aTolerance: Double): Integer;
```

