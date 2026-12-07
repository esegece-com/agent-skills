# TsgcReport

namespace: esegece.sgcReports
assembly: esegece.sgcReports
host: none (model, shared by every host)
delphi: TsgcReport (unit sgcReports_Model)

Add `using esegece.sgcReports;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcReports_Model

The report definition: pages, bands, items and styles. `TComponent` based and built on `TCollection`, so it streams as a DFM like any other component and can also be loaded from or saved to JSON, see JSON report definitions. See Report model for the full description of pages, bands, items and styles.

### Inheritance members

These public members describe the base of a report loaded from a child definition, see Report inheritance.

| Member | Description |
| --- | --- |
| InheritedBase: TsgcReport | The resolved base, with its own bases merged, owned by the report. nil when the report was not loaded with inheritance, for example after a DFM load. |
| InheritedBaseKey: string | The unique key of that base: its expanded file name, or the key returned by OnResolveBase. |
| SetInheritedBase(aBase: TsgcReport; const aKey: string) | Takes ownership of aBase as the base. nil detaches and frees the old base. InheritsFrom is not changed. |
| ExtractInheritedBase: TsgcReport | Returns InheritedBase and releases its ownership; InheritedBaseKey becomes empty. |
| FindInherited(aObject: TPersistent): TPersistent | The counterpart in InheritedBase of a style, page, band or item (the report itself returns InheritedBase), or nil when the object is not inherited or there is no base. |
| IsInherited(aObject: TPersistent): Boolean | True when FindInherited returns an object. |

The function `sgcReportFindInheritedItem(aCollection, aBase: TCollection; aIndex: Integer): TCollectionItem` of the same unit returns the object of aBase that matches `aCollection.Items[aIndex]` by the matching rule of inheritance, or nil. Assign copies InheritsFrom, a copy of InheritedBase and the key; Clear resets the three.

In .NET the members have the same names: the property InheritsFrom (string, "" by default), InheritedBase, InheritedBaseKey, SetInheritedBase(TsgcReport aBase, string aKey), ExtractInheritedBase(), FindInherited(object) and IsInherited(object), and the static sgcReports_Model.sgcReportFindInheritedItem.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `string Author { get; set; }` | `string` | Report author. |
| `string FinishScript { get; set; }` | `string` | The procedure of Script that runs once after the last section of the report. |
| `TsgcReport InheritedBase { get; }` | `TsgcReport` | The resolved base, with its own bases merged, owned by the report. nil when the report was not loaded with inheritance, for example after a DFM load. |
| `string InheritedBaseKey { get; }` | `string` | The unique key of that base: its expanded file name, or the key returned by OnResolveBase. |
| `string InheritsFrom { get; set; }` | `string` | The name of the base definition this report inherits from, resolved by TsgcReportDefinition. Empty (default): no inheritance. See Report inheritance. |
| `string Keywords { get; set; }` | `string` | |
| `string Language { get; set; }` | `string` | |
| `string Name { get; set; }` | `string` | |
| `Component Owner { get; }` | `Component` | |
| `TsgcReportPages Pages { get; set; }` | [TsgcReportPages](../types/TsgcReportPages.md) | Collection of TsgcReportPage. |
| `TsgcReportParameters Parameters { get; set; }` | [TsgcReportParameters](../types/TsgcReportParameters.md) | Collection of TsgcReportParameter: the typed values the report asks for, read as `:Name` in expressions and scripts, with defaults, value lists and checks. Empty by default, and an empty collection is not stored in the DFM or the JSON definition. See Report parameters. |
| `bool RightToLeft { get; set; }` | `bool` | |
| `TsgcStringList Script { get; set; }` | [TsgcStringList](../types/TsgcStringList.md) | The report script: global variables and procedures that the engine runs while the report prints. Empty by default. See Report scripting. .NET: a TsgcStringList. |
| `string StartScript { get; set; }` | `string` | The procedure of Script that runs once when Prepare starts. |
| `TsgcReportStyles Styles { get; set; }` | [TsgcReportStyles](../types/TsgcReportStyles.md) | Collection of TsgcReportStyle, referenced by StyleName from bands and items. |
| `string Subject { get; set; }` | `string` | |
| `long Tag { get; set; }` | `long` | |
| `string Title { get; set; }` | `string` | Report title; also the default PDF document title. |
| `TsgcReportUnits Units { get; set; }` | [TsgcReportUnits](../types/TsgcReportUnits.md) | Unit every geometry property (Left, Top, Width, Height, margins) is entered in: ruMillimeters, ruPoints or ruInches. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Assign(object aSource)` | `void` | |
| `void Clear()` | `void` | |
| `TsgcReport ExtractInheritedBase()` | `TsgcReport` | Returns InheritedBase and releases its ownership; InheritedBaseKey becomes empty. |
| `object FindInherited(object aObject)` | `object` | The counterpart in InheritedBase of a style, page, band or item (the report itself returns InheritedBase), or nil when the object is not inherited or there is no base. |
| `bool IsInherited(object aObject)` | `bool` | True when FindInherited returns an object. |
| `void SetInheritedBase(TsgcReport aBase, string aKey)` | `void` | Takes ownership of aBase as the base. nil detaches and frees the old base. InheritsFrom is not changed. |
| `double UnitsToPoints(double aValue)` | `double` | |

