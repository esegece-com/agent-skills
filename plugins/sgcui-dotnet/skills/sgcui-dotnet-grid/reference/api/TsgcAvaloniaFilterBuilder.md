# TsgcAvaloniaFilterBuilder

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid.Avalonia
host: Avalonia
delphi: TsgcVCLFilterBuilder, TsgcFMXFilterBuilder (unit sgcGrid_FilterBuilder_VCL)

Add `using esegece.sgcGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Class:** TsgcVCLFilterBuilder (unit sgcGrid_FilterBuilder_VCL, Windows only). FireMonkey: TsgcFMXFilterBuilder. In .NET: TsgcWinFormsFilterBuilder, see .NET Filter Builder.

The VCL control of the filter builder. It shows a **TsgcUIFilter** tree (see Filter Conditions) through a TsgcGridFilterBuilderView, edits it in place with the sgcEditors controls and applies it to a grid. It is on the SGC Grid page of the component palette and in every edition, Community included.

### Dialog

- **sgcVCLFilterBuilderExecute**(aGrid: TComponent; const aCaption: string = ''): Boolean shows the builder in a themed, sizeable form with Clear, OK and Cancel. It loads the filter of the grid, and OK applies it. While Apply fails the error shows in the form and the form stays open. Esc cancels, Ctrl+Enter is OK.
- The overload (aFilter: TsgcUIFilter; aFields: TsgcUIFilterFields; const aCaption: string = '') edits a tree of your own, validated on OK, with no grid.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaFilterBuilder x:Name="AvaloniaFilterBuilder1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `ApplyModeProperty` | `TsgcGridFilterApplyMode` | `TsgcAvaloniaFilterBuilder` |
| `AutoApplyProperty` | `bool` | `TsgcAvaloniaFilterBuilder` |
| `AutoFieldsProperty` | `bool` | `TsgcAvaloniaFilterBuilder` |
| `GridProperty` | `TsgcAvaloniaGrid` | `TsgcAvaloniaFilterBuilder` |
| `ReadOnlyProperty` | `bool` | `TsgcAvaloniaFilterBuilder` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcAvaloniaFilterBuilder` |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcGridFilterApplyMode ApplyMode { get; set; }` | [TsgcGridFilterApplyMode](../types/TsgcGridFilterApplyMode.md) | fbaAuto (default), fbaColumnFilters or fbaCondition: how Apply writes the tree, see Filter Builder. |
| `bool AutoApply { get; set; }` | `bool` | Default False. Applies after every change that leaves a valid tree. |
| `bool AutoFields { get; set; }` | `bool` | Default True. Takes the fields from the columns while Fields is empty. |
| `TsgcUIFilterFields Fields { get; }` | [TsgcUIFilterFields](../types/TsgcUIFilterFields.md) | The fields offered: Name, Caption, DataType, Values and DisplayFormat each. When empty and AutoFields is True, the fields come from the columns of the grid. |
| `TsgcUIFilter Filter { get; }` | [TsgcUIFilter](../types/TsgcUIFilter.md) | Public, read only. The tree being edited. |
| `string FilterJson { get; set; }` | `string` | The tree as canonical JSON. It is streamed with the form and loaded in Loaded. |
| `uint FrameCount { get; }` | `uint` | |
| `TsgcAvaloniaGrid Grid { get; set; }` | `TsgcAvaloniaGrid` | The grid to filter: any component with a TsgcGridData, such as a TsgcVCLGrid. |
| `TsgcGridData GridData { get; set; }` | [TsgcGridData](../types/TsgcGridData.md) | Public. The data to filter directly. It wins over Grid. |
| `string LastError { get; }` | `string` | Public, read only. The reason of the last failed Apply. |
| `int MaxFPS { get; set; }` | `int` | |
| `uint OverlayFrameCount { get; }` | `uint` | |
| `bool ReadOnly { get; set; }` | `bool` | Default False. Shows the tree without editing. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) | Default utDefault. The sgcUI theme of the control and of its editors. |
| `TsgcGridFilterBuilderView View { get; }` | [TsgcGridFilterBuilderView](../types/TsgcGridFilterBuilderView.md) | Public, read only. The neutral view that lays out, paints and handles the keys. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `Applied` | `EventHandler` | |
| `ApplyFailed` | `EventHandler<TsgcAvaloniaFilterBuilderErrorEventArgs>` | |
| `Changed` | `EventHandler` | |
| `GetFieldValues` | `EventHandler<TsgcAvaloniaFilterBuilderValuesEventArgs>` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `TsgcUIFilterCondition AddCondition()` | [TsgcUIFilterCondition](../types/TsgcUIFilterCondition.md) | Add a condition or a group at the focused node, like Insert and Ctrl+Insert. |
| `TsgcUIFilterGroup AddGroup()` | [TsgcUIFilterGroup](../types/TsgcUIFilterGroup.md) | Add a condition or a group at the focused node, like Insert and Ctrl+Insert. |
| `bool Apply()` | `bool` | Validates the tree and writes it to the grid in ApplyMode. False with LastError and OnApplyError, else OnApply. |
| `string AsText()` | `string` | The readable, localized text form of the tree. |
| `void Clear()` | `void` | Empties the tree. |
| `Point ClientToLogical(Point aPoint)` | `Point` | |
| `void ContentChanged()` | `void` | |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) | |
| `bool HitTest(Point point)` | `bool` | |
| `void LoadFromAI(TsgcGridAI aAI)` | `void` | Fills the tree with the filters of the last question of the AI (LastOps) as a root AND. Call aAI.Reset before Apply, so the AI filter does not stay on top. |
| `void LoadFromGrid()` | `void` | Reads the column filters and the filter condition of the grid into the tree. |
| `Rect LogicalToClient(Rect aRect)` | `Rect` | |
| `void OverlayChanged()` | `void` | |
| `bool RemoveFocused()` | `bool` | Removes the focused node (never the root). |
| `void Render(DrawingContext context)` | `void` | |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` | |
| `string RowFilter()` | `string` | |
| `string SqlWhere(TsgcUIFilterSQLDialect aDialect, TsgcUIFilterSQLParams aParams)` | `string` | The tree as an SQL WHERE clause without the WHERE word, '' when empty or invalid. aParams (TsgcUIFilterSQLParams) gets the parameter values; nil writes literals. |

