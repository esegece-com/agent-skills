# TIdTextModeRRs

kind: class
unit: IdDNSCommon

## Properties

| Delphi | Type |
| --- | --- |
| `ItemNames: TStrings` | `TStrings` |
| `Items[Index: Integer]: TIdTextModeResourceRecord` | `TIdTextModeResourceRecord` |
| `OwnsObjects: Boolean` | `Boolean` |

## Methods

```pascal
procedure BubbleSort(ACompare : TIdSortCompare<T>);
procedure Assign(Source: TIdObjectList<T>);
function Add(AObject: TObject): Integer;
function FindInstanceOf(AClassRef: TClass; AMatchExact: Boolean = True; AStartPos: Integer = 0): Integer;
function IndexOf(AObject: TObject): Integer;
function Remove(AObject: TObject): Integer;
procedure Insert(AIndex: Integer; AObject: TObject);
```

