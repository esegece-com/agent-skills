# TsgcPDFOptimizer

unit: sgcPDF_Optimize

Add `sgcPDF_Optimize` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Options: TsgcPDFOptimizeOptions` | [TsgcPDFOptimizeOptions](../types/TsgcPDFOptimizeOptions.md) | `__property TsgcPDFOptimizeOptions Options;` |

## Methods

Delphi

```pascal
procedure Optimize(const AInputFile, AOutputFile: string);
procedure OptimizeStream(AInputStream, AOutputStream: TStream);
function GetSizeReduction: Int64;
function GetLog: TStringList;
```

C++Builder

```cpp
void __fastcall Optimize(const UnicodeString AInputFile, const UnicodeString AOutputFile);
void __fastcall OptimizeStream(TStream * AInputStream, TStream * AOutputStream);
long long __fastcall GetSizeReduction();
TStringList * __fastcall GetLog();
```

