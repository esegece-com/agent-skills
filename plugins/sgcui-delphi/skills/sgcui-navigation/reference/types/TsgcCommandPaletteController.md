# TsgcCommandPaletteController

kind: class
unit: sgcNavigation_Palette

## Properties

| Delphi | Type |
| --- | --- |
| `Model: TsgcCommandPaletteModel (read-only)` | [TsgcCommandPaletteModel](./TsgcCommandPaletteModel.md) |
| `Host: IsgcCommandPaletteHost` | [IsgcCommandPaletteHost](./IsgcCommandPaletteHost.md) |

## Methods

```pascal
procedure QueryChanged(const aQuery: string);
function KeyDown(aKey: TsgcCommandPaletteKey; aShift: TShiftState): Boolean;
procedure MouseMove(aX, aY: Double);
procedure MouseLeave;
procedure MouseDown(aX, aY: Double);
function MouseUp(aX, aY: Double): Boolean;
function MouseWheel(aDelta: Integer): Boolean;
```

