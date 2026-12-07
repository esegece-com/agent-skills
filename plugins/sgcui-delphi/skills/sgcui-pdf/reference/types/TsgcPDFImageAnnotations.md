# TsgcPDFImageAnnotations

kind: class
unit: sgcPDF_ImageEditor

## Properties

| Delphi | Type |
| --- | --- |
| `Count: Integer (read-only)` | `Integer` |
| `Items[aIndex: Integer]: TsgcPDFImageAnnotation (read-only)` | `TsgcPDFImageAnnotation` |
| `Selected: Integer (read-only)` | `Integer` |
| `SelectedCount: Integer (read-only)` | `Integer` |

## Methods

```pascal
function Add(aKind: TsgcPDFImageAnnotationKind): TsgcPDFImageAnnotation;
function Add(aAnnotation: TsgcPDFImageAnnotation): Integer;
procedure Delete(aIndex: Integer);
procedure Clear;
function IndexOf(aAnnotation: TsgcPDFImageAnnotation): Integer;
function HitTest(aX, aY, aTolerance: Double): Integer;
procedure BringToFront(aIndex: Integer);
procedure SendToBack(aIndex: Integer);
procedure ClearSelection;
```

