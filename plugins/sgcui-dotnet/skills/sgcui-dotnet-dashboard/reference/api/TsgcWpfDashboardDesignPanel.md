# TsgcWpfDashboardDesignPanel

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard.Wpf
host: Wpf
delphi: TsgcVCLDashboardDesignPanel, TsgcFMXDashboardDesignPanel (unit sgcDashboard_Designer_VCL)

Add `using esegece.sgcDashboard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcWpfDashboardDesignPanel x:Name="WpfDashboardDesignPanel1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Properties

| Property | Type |
| --- | --- |
| `Button AddButton { get; }` | `Button` |
| `TsgcWpfDashboard Dashboard { get; set; }` | `TsgcWpfDashboard` |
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
| `FrameworkElement PropertyEditor(string aName)` | `FrameworkElement` |
| `void RefreshDesign()` | `void` |
| `void RefreshPalette()` | `void` |

