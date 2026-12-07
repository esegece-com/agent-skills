# TIdObjectList

kind: class
unit: IdContainers

## Properties

| Delphi | Type |
| --- | --- |
| `Items[AIndex: Integer]: TObject` | `TObject` |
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

