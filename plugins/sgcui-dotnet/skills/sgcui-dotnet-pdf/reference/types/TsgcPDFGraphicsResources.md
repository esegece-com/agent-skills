# TsgcPDFGraphicsResources

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF

## Methods

| Method | Returns |
| --- | --- |
| `string AddDeviceNColorSpace(string[] ANames, double[] ACMYK)` | `string` |
| `string AddExtGState(double AFillAlpha, double AStrokeAlpha, string ABlendMode)` | `string` |
| `string AddLinearGradient(double X0, double Y0, double X1, double Y1, double R0, double G0, double B0, double R1, double G1, double B1)` | `string` |
| `string AddLinearGradient(double X0, double Y0, double X1, double Y1, double[] AOffsets, double[] AColors)` | `string` |
| `string AddLinearShading(double X0, double Y0, double X1, double Y1, double R0, double G0, double B0, double R1, double G1, double B1)` | `string` |
| `string AddLinearShading(double X0, double Y0, double X1, double Y1, double[] AOffsets, double[] AColors)` | `string` |
| `string AddOverprintGState(bool AStroke, bool AFill, int AMode)` | `string` |
| `string AddRadialGradient(double X0, double Y0, double R0, double X1, double Y1, double R1, double CR0, double CG0, double CB0, double CR1, double CG1, double CB1)` | `string` |
| `string AddRadialGradient(double X0, double Y0, double R0, double X1, double Y1, double R1, double[] AOffsets, double[] AColors)` | `string` |
| `string AddRadialShading(double X0, double Y0, double R0, double X1, double Y1, double R1, double CR0, double CG0, double CB0, double CR1, double CG1, double CB1)` | `string` |
| `string AddRadialShading(double X0, double Y0, double R0, double X1, double Y1, double R1, double[] AOffsets, double[] AColors)` | `string` |
| `string AddRegistrationColorSpace()` | `string` |
| `string AddSeparationColorSpace(string AName, double AC, double AM, double AY, double AK)` | `string` |
| `string AddShading(TsgcPDFShading AShading)` | `string` |
| `string AddShadingPattern(TsgcPDFShading AShading)` | `string` |
| `void AddToResourceDict(TsgcPDFDictionary AResources, object AWriter)` | `void` |
| `string AddTransparency(double AOpacity)` | `string` |
| `void Clear()` | `void` |
| `int ColorSpaceCount()` | `int` |
| `int ExtGStateCount()` | `int` |
| `int PatternCount()` | `int` |
| `int ShadingCount()` | `int` |

