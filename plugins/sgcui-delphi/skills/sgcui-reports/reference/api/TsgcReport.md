# TsgcReport

unit: sgcReports_Model

Add `sgcReports_Model` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Units: TsgcReportUnits` | [TsgcReportUnits](../types/TsgcReportUnits.md) | `__property TsgcReportUnits Units;` |
| `Pages: TsgcReportPages` | [TsgcReportPages](../types/TsgcReportPages.md) | `__property TsgcReportPages * Pages;` |
| `Styles: TsgcReportStyles` | [TsgcReportStyles](../types/TsgcReportStyles.md) | `__property TsgcReportStyles * Styles;` |
| `Title: string` | `string` | `__property UnicodeString Title;` |
| `Author: string` | `string` | `__property UnicodeString Author;` |
| `Subject: string` | `string` | `__property UnicodeString Subject;` |
| `Keywords: string` | `string` | `__property UnicodeString Keywords;` |
| `Language: string` | `string` | `__property UnicodeString Language;` |
| `RightToLeft: Boolean` | `Boolean` | `__property bool RightToLeft;` |

## Methods

Delphi

```pascal
procedure Assign(aSource: TPersistent);
procedure Clear;
procedure SaveToStream(aStream: TStream);
procedure LoadFromStream(aStream: TStream);
procedure SaveToFile(const aFileName: string);
procedure LoadFromFile(const aFileName: string);
function UnitsToPoints(aValue: Double): Double;
```

C++Builder

```cpp
void __fastcall Assign(TPersistent * aSource);
void __fastcall Clear();
void __fastcall SaveToStream(TStream * aStream);
void __fastcall LoadFromStream(TStream * aStream);
void __fastcall SaveToFile(const UnicodeString aFileName);
void __fastcall LoadFromFile(const UnicodeString aFileName);
double __fastcall UnitsToPoints(double aValue);
```

