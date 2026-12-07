# TsgcReport

unit: sgcReports_Model

Add `sgcReports_Model` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcReports_Model

The report definition: pages, bands, items and styles. `TComponent` based and built on `TCollection`, so it streams as a DFM like any other component and can also be loaded from or saved to JSON, see JSON report definitions. See Report model for the full description of pages, bands, items and styles.

### Example

The bands have the script properties `BeforePrintScript`, `AfterPrintScript` and `AfterDataScript`, and the items `BeforePrintScript` and `AfterPrintScript`, see Report scripting.

See Getting started for a complete model API example (styles, one page, one band, one text item) and How to: invoice with master-detail data for a full report.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `InheritedBase: TsgcReport (read-only)` | [TsgcReport](../types/TsgcReport.md) | `__property TsgcReport * InheritedBase /* read-only */;` | The resolved base, with its own bases merged, owned by the report. nil when the report was not loaded with inheritance, for example after a DFM load. |
| `InheritedBaseKey: string (read-only)` | `string` | `__property UnicodeString InheritedBaseKey /* read-only */;` | The unique key of that base: its expanded file name, or the key returned by OnResolveBase. |
| `InheritsFrom: string` | `string` | `__property UnicodeString InheritsFrom;` | The name of the base definition this report inherits from, resolved by TsgcReportDefinition. Empty (default): no inheritance. See Report inheritance. |
| `Units: TsgcReportUnits` | [TsgcReportUnits](../types/TsgcReportUnits.md) | `__property TsgcReportUnits Units;` | Unit every geometry property (Left, Top, Width, Height, margins) is entered in: ruMillimeters, ruPoints or ruInches. |
| `Pages: TsgcReportPages` | [TsgcReportPages](../types/TsgcReportPages.md) | `__property TsgcReportPages * Pages;` | Collection of TsgcReportPage. |
| `Styles: TsgcReportStyles` | [TsgcReportStyles](../types/TsgcReportStyles.md) | `__property TsgcReportStyles * Styles;` | Collection of TsgcReportStyle, referenced by StyleName from bands and items. |
| `Title: string` | `string` | `__property UnicodeString Title;` | Report title; also the default PDF document title. |
| `Author: string` | `string` | `__property UnicodeString Author;` | Report author. |
| `Subject: string` | `string` | `__property UnicodeString Subject;` |  |
| `Keywords: string` | `string` | `__property UnicodeString Keywords;` |  |
| `Language: string` | `string` | `__property UnicodeString Language;` |  |
| `RightToLeft: Boolean` | `Boolean` | `__property bool RightToLeft;` |  |
| `Script: TStrings` | `TStrings` | `__property TStrings * Script;` | The report script: global variables and procedures that the engine runs while the report prints. Empty by default. See Report scripting. .NET: a TsgcStringList. |
| `StartScript: string` | `string` | `__property UnicodeString StartScript;` | The procedure of Script that runs once when Prepare starts. |
| `FinishScript: string` | `string` | `__property UnicodeString FinishScript;` | The procedure of Script that runs once after the last section of the report. |
| `Parameters: TsgcReportParameters` | [TsgcReportParameters](../types/TsgcReportParameters.md) | `__property TsgcReportParameters * Parameters;` | Collection of TsgcReportParameter: the typed values the report asks for, read as `:Name` in expressions and scripts, with defaults, value lists and checks. Empty by default, and an empty collection is not stored in the DFM or the JSON definition. See Report parameters. |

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
procedure SetInheritedBase(aBase: TsgcReport; const aKey: string);
function ExtractInheritedBase: TsgcReport;
function FindInherited(aObject: TPersistent): TPersistent;
function IsInherited(aObject: TPersistent): Boolean;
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
void __fastcall SetInheritedBase(TsgcReport * aBase, const UnicodeString aKey);
TsgcReport * __fastcall ExtractInheritedBase();
TPersistent * __fastcall FindInherited(TPersistent * aObject);
bool __fastcall IsInherited(TPersistent * aObject);
```

| Methods | Description |
| --- | --- |
| `SetInheritedBase` | Takes ownership of aBase as the base. nil detaches and frees the old base. InheritsFrom is not changed. |
| `ExtractInheritedBase` | Returns InheritedBase and releases its ownership; InheritedBaseKey becomes empty. |
| `FindInherited` | The counterpart in InheritedBase of a style, page, band or item (the report itself returns InheritedBase), or nil when the object is not inherited or there is no base. |
| `IsInherited` | True when FindInherited returns an object. |

## Method details

### SetInheritedBase

Takes ownership of aBase as the base. nil detaches and frees the old base. InheritsFrom is not changed.

```pascal
procedure SetInheritedBase(aBase: TsgcReport; const aKey: string);
```

```cpp
void __fastcall SetInheritedBase(TsgcReport * aBase, const UnicodeString aKey);
```

### ExtractInheritedBase

Returns InheritedBase and releases its ownership; InheritedBaseKey becomes empty.

```pascal
function ExtractInheritedBase: TsgcReport;
```

```cpp
TsgcReport * __fastcall ExtractInheritedBase();
```

### FindInherited

The counterpart in InheritedBase of a style, page, band or item (the report itself returns InheritedBase), or nil when the object is not inherited or there is no base.

```pascal
function FindInherited(aObject: TPersistent): TPersistent;
```

```cpp
TPersistent * __fastcall FindInherited(TPersistent * aObject);
```

### IsInherited

True when FindInherited returns an object.

```pascal
function IsInherited(aObject: TPersistent): Boolean;
```

```cpp
bool __fastcall IsInherited(TPersistent * aObject);
```

