# TsgcDiagramImages

kind: class
unit: sgcDiagram_Model

## Properties

| Delphi | Type |
| --- | --- |
| `Count: Integer (read-only)` | `Integer` |
| `Items[aIndex: Integer]: TsgcDiagramImage (read-only)` | `TsgcDiagramImage` |

## Methods

```pascal
function Add(const aKey: string; const aImage: TsgcUIImage) : TsgcDiagramImage;
function AddPNG(const aKey: string; aStream: TStream): TsgcDiagramImage;
function Find(const aKey: string): TsgcDiagramImage;
procedure Delete(const aKey: string);
procedure Clear;
```

