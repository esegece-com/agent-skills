# Getting started

sgcUI .NET 2026.11.0 ships one model assembly per product, shared by every
host, and one host assembly per UI framework (WinForms, Wpf, Avalonia).
Each assembly is a NuGet package of the same id; the Community edition adds
`.Community` to the id. Reference the host package for your UI framework: it
brings the model and rendering packages it depends on.

## Assemblies of this skill

| Assembly (NuGet id) | host | namespaces |
| --- | --- | --- |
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
