# TsgcDiagramPaletteItems

kind: class
unit: sgcDiagram_Palette

## Properties

| Delphi | Type |
| --- | --- |
| `Model: TsgcDiagramPaletteModel (read-only)` | [TsgcDiagramPaletteModel](./TsgcDiagramPaletteModel.md) |
| `Items[aIndex: Integer]: TsgcDiagramPaletteItem` | [TsgcDiagramPaletteItem](./TsgcDiagramPaletteItem.md) |

## Methods

```pascal
function Add: TsgcDiagramPaletteItem;
function AddShape(const aCategory, aCaption: string; aShape: TsgcDiagramShape; const aWidth, aHeight: Double; const aText: string = ''): TsgcDiagramPaletteItem;
function AddFragment(const aCategory, aCaption, aFragment: string) : TsgcDiagramPaletteItem;
```

