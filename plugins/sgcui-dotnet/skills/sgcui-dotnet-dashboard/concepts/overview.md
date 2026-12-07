# Getting started

sgcUI .NET 2026.11.0 ships one model assembly per product, shared by every
host, and one host assembly per UI framework (WinForms, Wpf, Avalonia).
Each assembly is a NuGet package of the same id; the Community edition adds
`.Community` to the id. Reference the host package for your UI framework: it
brings the model and rendering packages it depends on.

## Assemblies of this skill

| Assembly (NuGet id) | host | namespaces |
| --- | --- | --- |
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
