# TsgcPDFShading

kind: class
unit: sgcPDF_Graphics

## Properties

| Delphi | Type |
| --- | --- |
| `ShadingType: TsgcPDFShadingType (read-only)` | [TsgcPDFShadingType](./TsgcPDFShadingType.md) |
| `ColorSpace: TsgcPDFAnsiString` | `TsgcPDFAnsiString` |

## Methods

```pascal
class function CreateLinearGradient(X0, Y0, X1, Y1: Double; R0, G0, B0, R1, G1, B1: Double): TsgcPDFShading;
class function CreateRadialGradient(X0, Y0, R0, X1, Y1, R1: Double; CR0, CG0, CB0, CR1, CG1, CB1: Double): TsgcPDFShading;
class function CreateLinearGradientStops(X0, Y0, X1, Y1: Double; const AOffsets, AColors: array of Double): TsgcPDFShading;
class function CreateRadialGradientStops(X0, Y0, R0, X1, Y1, R1: Double; const AOffsets, AColors: array of Double): TsgcPDFShading;
function CreatePDFDictionary: TsgcPDFDictionary;
```

