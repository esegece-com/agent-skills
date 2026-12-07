# TsgcPDFGraphicsResources

kind: class
unit: sgcPDF_Graphics

## Methods

```pascal
function AddExtGState(AFillAlpha, AStrokeAlpha: Double; const ABlendMode: TsgcPDFAnsiString = 'Normal'): TsgcPDFAnsiString;
function AddTransparency(AOpacity: Double): TsgcPDFAnsiString;
function AddLinearGradient(X0, Y0, X1, Y1: Double; R0, G0, B0, R1, G1, B1: Double): TsgcPDFAnsiString;
function AddRadialGradient(X0, Y0, R0, X1, Y1, R1: Double; CR0, CG0, CB0, CR1, CG1, CB1: Double): TsgcPDFAnsiString;
function AddLinearGradient(X0, Y0, X1, Y1: Double; const AOffsets, AColors: array of Double): TsgcPDFAnsiString;
function AddRadialGradient(X0, Y0, R0, X1, Y1, R1: Double; const AOffsets, AColors: array of Double): TsgcPDFAnsiString;
function AddLinearShading(X0, Y0, X1, Y1: Double; R0, G0, B0, R1, G1, B1: Double): TsgcPDFAnsiString;
function AddLinearShading(X0, Y0, X1, Y1: Double; const AOffsets, AColors: array of Double): TsgcPDFAnsiString;
function AddRadialShading(X0, Y0, R0, X1, Y1, R1: Double; CR0, CG0, CB0, CR1, CG1, CB1: Double): TsgcPDFAnsiString;
function AddRadialShading(X0, Y0, R0, X1, Y1, R1: Double; const AOffsets, AColors: array of Double): TsgcPDFAnsiString;
function AddShading(AShading: TsgcPDFShading): TsgcPDFAnsiString;
function AddShadingPattern(AShading: TsgcPDFShading): TsgcPDFAnsiString;
function AddOverprintGState(AStroke, AFill: Boolean; AMode: Integer): TsgcPDFAnsiString;
function AddSeparationColorSpace(const AName: TsgcPDFAnsiString; AC, AM, AY, AK: Double): TsgcPDFAnsiString;
function AddRegistrationColorSpace: TsgcPDFAnsiString;
function AddDeviceNColorSpace(const ANames: array of TsgcPDFAnsiString; const ACMYK: array of Double): TsgcPDFAnsiString;
procedure AddToResourceDict(AResources: TsgcPDFDictionary; AWriter: TObject);
function ExtGStateCount: Integer;
function ShadingCount: Integer;
function PatternCount: Integer;
function ColorSpaceCount: Integer;
procedure Clear;
```

