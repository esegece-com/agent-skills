# Getting started

sgcUI .NET 2026.11.0 ships one model assembly per product, shared by every
host, and one host assembly per UI framework (WinForms, Wpf, Avalonia).
Each assembly is a NuGet package of the same id; the Community edition adds
`.Community` to the id. Reference the host package for your UI framework: it
brings the model and rendering packages it depends on.

## Assemblies of every product

| Assembly (NuGet id) | host | namespaces |
| --- | --- | --- |
| `esegece.sgcCharts` | none | `esegece.sgcCharts` |
| `esegece.sgcCharts.Avalonia` | Avalonia | `esegece.sgcCharts` |
| `esegece.sgcCharts.Rendering` | none | `esegece.sgcCharts` |
| `esegece.sgcCharts.sgcWebSockets` | none | `esegece.sgcCharts` |
| `esegece.sgcCharts.WinForms` | WinForms | `esegece.sgcCharts` |
| `esegece.sgcCharts.Wpf` | Wpf | `esegece.sgcCharts` |
| `esegece.sgcDashboard` | none | `esegece.sgcDashboard` |
| `esegece.sgcDashboard.Avalonia` | Avalonia | `esegece.sgcDashboard` |
| `esegece.sgcDashboard.Charts.Avalonia` | Avalonia | `esegece.sgcDashboard` |
| `esegece.sgcDashboard.Charts.WinForms` | WinForms | `esegece.sgcDashboard` |
| `esegece.sgcDashboard.Charts.Wpf` | Wpf | `esegece.sgcDashboard` |
| `esegece.sgcDashboard.Gauges.Avalonia` | Avalonia | `esegece.sgcDashboard` |
| `esegece.sgcDashboard.Gauges.WinForms` | WinForms | `esegece.sgcDashboard` |
| `esegece.sgcDashboard.Gauges.Wpf` | Wpf | `esegece.sgcDashboard` |
| `esegece.sgcDashboard.Grid.Avalonia` | Avalonia | `esegece.sgcDashboard` |
| `esegece.sgcDashboard.Grid.WinForms` | WinForms | `esegece.sgcDashboard` |
| `esegece.sgcDashboard.Grid.Wpf` | Wpf | `esegece.sgcDashboard` |
| `esegece.sgcDashboard.Maps.Avalonia` | Avalonia | `esegece.sgcDashboard` |
| `esegece.sgcDashboard.Maps.WinForms` | WinForms | `esegece.sgcDashboard` |
| `esegece.sgcDashboard.Maps.Wpf` | Wpf | `esegece.sgcDashboard` |
| `esegece.sgcDashboard.PivotGrid.Avalonia` | Avalonia | `esegece.sgcDashboard` |
| `esegece.sgcDashboard.PivotGrid.WinForms` | WinForms | `esegece.sgcDashboard` |
| `esegece.sgcDashboard.PivotGrid.Wpf` | Wpf | `esegece.sgcDashboard` |
| `esegece.sgcDashboard.Rendering` | none | `esegece.sgcDashboard` |
| `esegece.sgcDashboard.sgcWebSockets` | none | `esegece.sgcDashboard` |
| `esegece.sgcDashboard.WinForms` | WinForms | `esegece.sgcDashboard` |
| `esegece.sgcDashboard.Wpf` | Wpf | `esegece.sgcDashboard` |
| `esegece.sgcDiagram` | none | `esegece.sgcDiagram` |
| `esegece.sgcDiagram.Avalonia` | Avalonia | `esegece.sgcDiagram` |
| `esegece.sgcDiagram.Rendering` | none | `esegece.sgcDiagram` |
| `esegece.sgcDiagram.sgcWebSockets` | none | `esegece.sgcDiagram` |
| `esegece.sgcDiagram.WinForms` | WinForms | `esegece.sgcDiagram` |
| `esegece.sgcDiagram.Wpf` | Wpf | `esegece.sgcDiagram` |
| `esegece.sgcEditors` | none | `esegece.sgcEditors` |
| `esegece.sgcEditors.Avalonia` | Avalonia | `esegece.sgcEditors` |
| `esegece.sgcEditors.Rendering` | none | `esegece.sgcEditors` |
| `esegece.sgcEditors.WinForms` | WinForms | `esegece.sgcEditors` |
| `esegece.sgcEditors.Wpf` | Wpf | `esegece.sgcEditors` |
| `esegece.sgcGauges` | none | `esegece.sgcGauges` |
| `esegece.sgcGauges.Avalonia` | Avalonia | `esegece.sgcGauges` |
| `esegece.sgcGauges.Rendering` | none | `esegece.sgcGauges` |
| `esegece.sgcGauges.sgcWebSockets` | none | `esegece.sgcGauges` |
| `esegece.sgcGauges.WinForms` | WinForms | `esegece.sgcGauges` |
| `esegece.sgcGauges.Wpf` | Wpf | `esegece.sgcGauges` |
| `esegece.sgcGrid` | none | `esegece.sgcGrid` |
| `esegece.sgcGrid.Avalonia` | Avalonia | `esegece.sgcGrid` |
| `esegece.sgcGrid.Rendering` | none | `esegece.sgcGrid` |
| `esegece.sgcGrid.sgcHTML` | none | `esegece.sgcGrid` |
| `esegece.sgcGrid.sgcWebSockets` | none | `esegece.sgcGrid` |
| `esegece.sgcGrid.WinForms` | WinForms | `esegece.sgcGrid` |
| `esegece.sgcGrid.Wpf` | Wpf | `esegece.sgcGrid` |
| `esegece.sgcMaps` | none | `esegece.sgcMaps`, `esegece.sgcMaps.Services`, `esegece.sgcMaps.Vector` |
| `esegece.sgcMaps.Avalonia` | Avalonia | `esegece.sgcMaps` |
| `esegece.sgcMaps.Offline` | none | `esegece.sgcMaps.Offline` |
| `esegece.sgcMaps.Rendering` | none | `esegece.sgcMaps.Rendering` |
| `esegece.sgcMaps.WinForms` | WinForms | `esegece.sgcMaps.WinForms` |
| `esegece.sgcMaps.Wpf` | Wpf | `esegece.sgcMaps` |
| `esegece.sgcNavigation` | none | `esegece.sgcNavigation` |
| `esegece.sgcNavigation.Avalonia` | Avalonia | `esegece.sgcNavigation` |
| `esegece.sgcNavigation.Rendering` | none | `esegece.sgcNavigation` |
| `esegece.sgcNavigation.WinForms` | WinForms | `esegece.sgcNavigation` |
| `esegece.sgcNavigation.Wpf` | Wpf | `esegece.sgcNavigation` |
| `esegece.sgcPDF` | none | `esegece.sgcPDF` |
| `esegece.sgcPDF.Avalonia` | Avalonia | `esegece.sgcPDF` |
| `esegece.sgcPDF.sgcSign` | none | `esegece.sgcPDF` |
| `esegece.sgcPDF.WinForms` | WinForms | `esegece.sgcPDF` |
| `esegece.sgcPDF.Wpf` | Wpf | `esegece.sgcPDF` |
| `esegece.sgcPivotGrid` | none | `esegece.sgcPivotGrid` |
| `esegece.sgcPivotGrid.Avalonia` | Avalonia | `esegece.sgcPivotGrid` |
| `esegece.sgcPivotGrid.Rendering` | none | `esegece.sgcPivotGrid` |
| `esegece.sgcPivotGrid.sgcWebSockets` | none | `esegece.sgcPivotGrid` |
| `esegece.sgcPivotGrid.WinForms` | WinForms | `esegece.sgcPivotGrid` |
| `esegece.sgcPivotGrid.Wpf` | Wpf | `esegece.sgcPivotGrid` |
| `esegece.sgcPlanner` | none | `esegece.sgcPlanner` |
| `esegece.sgcPlanner.Avalonia` | Avalonia | `esegece.sgcPlanner` |
| `esegece.sgcPlanner.Rendering` | none | `esegece.sgcPlanner` |
| `esegece.sgcPlanner.sgcWebSockets` | none | `esegece.sgcPlanner` |
| `esegece.sgcPlanner.WinForms` | WinForms | `esegece.sgcPlanner` |
| `esegece.sgcPlanner.Wpf` | Wpf | `esegece.sgcPlanner` |
| `esegece.sgcReports` | none | `esegece.sgcReports` |
| `esegece.sgcReports.AspNetCore` | none | `esegece.sgcReports` |
| `esegece.sgcReports.Avalonia` | Avalonia | `esegece.sgcReports` |
| `esegece.sgcReports.HTML` | none | `esegece.sgcReports` |
| `esegece.sgcReports.sgcCharts` | none | `esegece.sgcReports` |
| `esegece.sgcReports.sgcGauges` | none | `esegece.sgcReports` |
| `esegece.sgcReports.sgcPivotGrid` | none | `esegece.sgcReports` |
| `esegece.sgcReports.sgcSign` | none | `esegece.sgcReports` |
| `esegece.sgcReports.WinForms` | WinForms | `esegece.sgcReports` |
| `esegece.sgcReports.Wpf` | Wpf | `esegece.sgcReports` |
| `esegece.sgcRichEdit` | none | `esegece.sgcRichEdit` |
| `esegece.sgcRichEdit.Avalonia` | Avalonia | `esegece.sgcRichEdit` |
| `esegece.sgcRichEdit.Rendering` | none | `esegece.sgcRichEdit` |
| `esegece.sgcRichEdit.WinForms` | WinForms | `esegece.sgcRichEdit` |
| `esegece.sgcRichEdit.Wpf` | Wpf | `esegece.sgcRichEdit` |
| `esegece.sgcToolbar` | none | `esegece.sgcToolbar` |
| `esegece.sgcToolbar.Avalonia` | Avalonia | `esegece.sgcToolbar` |
| `esegece.sgcToolbar.Rendering` | none | `esegece.sgcToolbar` |
| `esegece.sgcToolbar.WinForms` | WinForms | `esegece.sgcToolbar` |
| `esegece.sgcToolbar.Wpf` | Wpf | `esegece.sgcToolbar` |
| `esegece.sgcUICore` | none | `esegece.sgcUICore` |
| `esegece.sgcUICore.Avalonia` | Avalonia | `esegece.sgcUICore` |
| `esegece.sgcUICore.Rendering` | none | `esegece.sgcUICore` |
| `esegece.sgcUICore.sgcPDF` | none | `esegece.sgcUICore` |
| `esegece.sgcUICore.sgcWebSockets` | none | `esegece.sgcUICore` |
| `esegece.sgcUICore.WinForms` | WinForms | `esegece.sgcUICore` |
| `esegece.sgcUICore.Wpf` | Wpf | `esegece.sgcUICore` |
| `esegece.sgcWizard` | none | `esegece.sgcWizard` |
| `esegece.sgcWizard.Avalonia` | Avalonia | `esegece.sgcWizard` |
| `esegece.sgcWizard.Rendering` | none | `esegece.sgcWizard` |
| `esegece.sgcWizard.WinForms` | WinForms | `esegece.sgcWizard` |
| `esegece.sgcWizard.Wpf` | Wpf | `esegece.sgcWizard` |

## Naming

A Delphi host control, `TsgcVCL<Name>` and `TsgcFMX<Name>`, is `TsgcWinForms<Name>`, `TsgcWpf<Name>`, `TsgcAvalonia<Name>` in .NET:
the same control for each UI framework, with the same property, event and
method names. Classes without a host infix (models, series, data sources,
engines) keep their Delphi name and are shared by every host, so code written
against a model compiles unchanged for WinForms, WPF and Avalonia. Each API page
names the Delphi component it stands for.

## XAML

WPF and Avalonia controls are declared in XAML. The API page of each of them
gives the `xmlns` to put on the root element. WinForms controls are created in
code or with the Visual Studio designer.

## Coverage

644 .NET components cover 358 of the 400 components
the Delphi library registers; 42 are Delphi only. `concepts/coverage.md` in the
`sgcui-dotnet` skill maps every Delphi name to its .NET classes. Check it before
promising an API to a .NET caller.
