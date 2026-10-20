# TsgcWinFormsDashboardDesignPanel

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard.WinForms
host: WinForms
delphi: TsgcVCLDashboardDesignPanel, TsgcFMXDashboardDesignPanel (unit sgcDashboard_Designer_VCL)

Add `using esegece.sgcDashboard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `Button AddButton { get; }` | `Button` |
| `TsgcWinFormsDashboard Dashboard { get; set; }` | `TsgcWinFormsDashboard` |
| `CheckBox EditModeCheck { get; }` | `CheckBox` |
| `ListBox Palette { get; }` | `ListBox` |
| `Button RedoButton { get; }` | `Button` |
| `Button RemoveButton { get; }` | `Button` |
| `string SelectedKind { get; }` | `string` |
| `Button UndoButton { get; }` | `Button` |

## Methods

| Method | Returns |
| --- | --- |
| `bool ApplyProperty(string aName, string aValue)` | `bool` |
| `Control PropertyEditor(string aName)` | `Control` |
| `void RefreshDesign()` | `void` |
| `void RefreshPalette()` | `void` |

