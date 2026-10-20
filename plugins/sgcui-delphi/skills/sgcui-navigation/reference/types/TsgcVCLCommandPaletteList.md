# TsgcVCLCommandPaletteList

kind: class
unit: sgcNavigation_Palette_VCL

## Properties

| Delphi | Type |
| --- | --- |
| `Palette: TsgcVCLCommandPalette (read-only)` | `TsgcVCLCommandPalette` |
| `FrameCount: Cardinal (read-only)` | `Cardinal` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` |
| `MaxFPS: Integer` | `Integer` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |
| `ParentBiDiMode: Boolean` | `Boolean` |
| `AccessibleName: string` | `string` |
| `AccessibleDescription: string` | `string` |

## Methods

```pascal
procedure NotifyAcc(aChange: TsgcCommandPaletteAccChange; aIndex: Integer);
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

