---
name: sgcui-dotnet-reports
description: Use for the eSeGeCe sgcReports reporting components in C# or .NET: report and report engine, data sources, PDF, CSV, XLSX and image export, the report preview and the report designer for WinForms, WPF and Avalonia, and the HTML viewer and designer.
compatibility: Requires .NET 8 to 10 or .NET Framework 4.7.2 on Windows for the WinForms and WPF controls, .NET 8 to 10 with Avalonia 12 for the Avalonia controls; the models also target .NET Standard 2.0 and .NET 6. A valid eSeGeCe license is required.
metadata:
  author: eSeGeCe
  version: "2026.11.0"
  product: sgcUI .NET
---

# sgcReports .NET

sgcReports for .NET is a banded report engine. A report is a model of pages,
bands and items; `TsgcReportEngine` runs it against your data sources and
produces prepared pages, which the previews show and the exporters write to
PDF, XLSX, CSV, DOCX, HTML or PNG. It runs headless, so the same report works
in a desktop app, a Linux service or an ASP.NET Core server.

## When to use this skill

- Build a report in code with the fluent builder or the model, or load a JSON
  definition at run time
- Report over a `List<T>` or `ObservableCollection<T>`, a `DataTable`, an
  `IDataReader`, JSON or your own events
- Group records with headers, footers and `Sum` or `Count` totals
- Preview and print in WinForms or WPF, preview in Avalonia
- Export to PDF (also PDF/A and PDF/UA), XLSX, CSV, DOCX, HTML and PNG
- Let users edit reports in the embedded designer

For PDF drawing outside a report load `sgcui-dotnet-pdf`. For a grid on screen
load `sgcui-dotnet-grid`.

## Install

| Package | Contents |
| --- | --- |
| `esegece.sgcReports` | Model, engine, fluent builder, data sources, every export (netstandard2.0, net472, net6.0 to net10.0) |
| `esegece.sgcReports.WinForms` | `TsgcReportPreviewVCL`, `TsgcWinFormsReportDesigner` (net472, net8.0-windows) |
| `esegece.sgcReports.Wpf` | `TsgcWpfReportPreview`, `TsgcWpfReportDesigner` (net472, net8.0-windows to net10.0-windows) |
| `esegece.sgcReports.Avalonia` | `TsgcAvaloniaReportPreview`, `TsgcAvaloniaReportDesigner` (net8.0 to net10.0) |
| `esegece.sgcReports.AspNetCore`, `esegece.sgcReports.HTML` | Serve and view reports in a browser |
| `esegece.sgcReports.sgcSign` | Signed PDF output through sgcSign |
| `esegece.sgcReports.sgcCharts`, `esegece.sgcReports.sgcPivotGrid` | Chart and pivot table items (Registered only) |

```
dotnet add package esegece.sgcReports.Wpf
```

The host packages bring `esegece.sgcReports` and sgcPDF with them. Community:
the same ids with `.Community` (`esegece.sgcReports.Wpf.Community`); the
engine, the exports, the previews and the designers are in both editions, the
sgcCharts and sgcPivotGrid bridges are Registered only.

Namespace: `esegece.sgcReports` on every host. The report controls have no
`https://www.esegece.com/sgcui` mapping: in WPF XAML use
`xmlns:rep="clr-namespace:esegece.sgcReports;assembly=esegece.sgcReports.Wpf"`,
in Avalonia `xmlns:rep="using:esegece.sgcReports"`.

## Before you start, ask the developer

1. **Which host?** WinForms, WPF or Avalonia for the preview, or none at all
   (export only, for a service or a web server).
2. **Builder, model or JSON?** All three produce the same report. JSON
   definitions can be edited by users in the designer and loaded without
   recompiling.
3. **Where does the data come from?** Objects (`TsgcReportEnumerableSource`),
   a `DataTable` (`TsgcReportDataTableSource`), an `IDataReader`
   (`TsgcReportDataReaderSource`), JSON (`TsgcReportJSONSource`) or code
   (`TsgcReportEventSource`).
4. **Which outputs?** PDF, PDF/A, PDF/UA, XLSX, CSV, DOCX, HTML, PNG.
5. **Which fonts?** A Linux server may have no usable fonts; ship a TrueType
   file with the application.

## Components in this skill

| Class | Use it for |
| --- | --- |
| `TsgcReportBuilder` | Fluent builder: styles, page, bands, items, `Data`, `SaveToPDF` |
| `TsgcReport`, `TsgcReportEngine` | The model and the engine (`AddDataSource`, `Prepare`) |
| `TsgcReportEnumerableSource` | Any `IEnumerable`; the fields are the public properties |
| `TsgcReportDataTableSource`, `TsgcReportDataReaderSource`, `TsgcReportJSONSource`, `TsgcReportEventSource` | Other data sources |
| `TsgcReportPDFExport`, `TsgcReportXLSXExport`, `TsgcReportCSVExport`, `TsgcReportImageExport` | Exports of prepared pages |
| `TsgcReportPreviewVCL` / `TsgcWpfReportPreview` / `TsgcAvaloniaReportPreview` | Preview with toolbar and save as PDF |
| `TsgcWinFormsReportDesigner` / `TsgcWpfReportDesigner` / `TsgcAvaloniaReportDesigner` | End user designer |

## Quickstart, the report

One report class, used by every host below. Bands bind to a source by its
`SourceName`; fields are written `[Source.Field]`.

```csharp
using System.Collections.Generic;
using esegece.sgcReports;

namespace ReportsDemo
{
    public sealed class TSale
    {
        public string Region { get; set; }
        public string Customer { get; set; }
        public double Amount { get; set; }
    }

    public static class TSalesReport
    {
        private const string CS_TOTAL = "[FormatFloat('#,0.00', Sum(Sales.Amount))]";

        // aSales must be sorted by Region: a group starts when the value changes
        public static TsgcReportBuilder Build(IEnumerable<TSale> aSales)
        {
            TsgcReportEnumerableSource oSource = new TsgcReportEnumerableSource();
            oSource.SourceName = "Sales";
            oSource.Items = aSales;

            TsgcReportBuilder oBuilder = new TsgcReportBuilder();
            oBuilder.Title("Sales by region").Units(TsgcReportUnits.ruMillimeters)
                .Style("Base").Font("Arial", 10).EndStyle()
                .Style("Group").Font("Arial", 11).Bold().BackColor(0xEEEEEE).EndStyle()
                .Page().Paper(TsgcReportPaperSize.rpsA4).Margins(15)
                .ReportTitle(14).Style("Base").Text("Sales by region", 0, 0, 180, 10).Bold().EndBand()
                .GroupHeader("Sales.Region", 9).Style("Group")
                .Text("Region: [Sales.Region]", 0, 1, 180, 7).EndBand()
                .MasterData("Sales", 6).Style("Base").Text("[Sales.Customer]", 2, 0, 120, 6)
                .Text("[Sales.Amount]", 130, 0, 50, 6).AlignRight().Format("#,0.00").EndBand()
                .GroupFooter(9).Style("Base").Text("Region total " + CS_TOTAL, 80, 1, 100, 6)
                .AlignRight().Bold().EndBand()
                .Summary(12).Style("Base").Text("Grand total " + CS_TOTAL, 80, 4, 100, 7)
                .AlignRight().Bold().EndBand()
                .PageFooter(8).Style("Base").Text("Page [Page] of [TotalPages]", 0, 1, 180, 6)
                .AlignCenter().EndBand()
                .EndPage().Data(oSource);
            oBuilder.Flush();
            return oBuilder;
        }

        public static List<TSale> Sample() => new List<TSale>
        {
            new TSale { Region = "East", Customer = "Acme Corp", Amount = 1450 },
            new TSale { Region = "East", Customer = "Blue Harbor", Amount = 600 },
            new TSale { Region = "North", Customer = "Nordic Tools", Amount = 980.5 }
        };
    }
}
```

## Export with no window

```csharp
using esegece.sgcReports;

namespace ReportsDemo
{
    public static class TExportSample
    {
        public static void Export()
        {
            using (TsgcReportBuilder oBuilder = TSalesReport.Build(TSalesReport.Sample()))
            {
                oBuilder.SaveToPDF("sales.pdf"); // the shortcut

                // or prepare once and write several formats
                TsgcReportPreparedPages oPages = oBuilder.Engine.Prepare();
                using (TsgcReportPDFExport oPDF = new TsgcReportPDFExport())
                {
                    oPDF.Title = "Sales by region";
                    oPDF.Language = "en-US";
                    oPDF.PDFUA = true; // tagged, accessible
                    oPDF.SaveToFile(oPages, "sales_ua.pdf");
                }
                using (TsgcReportXLSXExport oXLSX = new TsgcReportXLSXExport())
                    oXLSX.SaveToFile(oPages, "sales.xlsx");
            }
        }
    }
}
```

## Preview, WinForms

```csharp
using System;
using System.Windows.Forms;
using esegece.sgcReports;

namespace ReportsDemo
{
    public sealed class TPreviewForm : Form
    {
        private readonly TsgcReportBuilder FBuilder = TSalesReport.Build(TSalesReport.Sample());
        private readonly TsgcReportPreviewVCL FPreview = new TsgcReportPreviewVCL();

        public TPreviewForm()
        {
            Width = 1000;
            Height = 800;
            FPreview.Dock = DockStyle.Fill;
            Controls.Add(FPreview);
            FPreview.Engine = FBuilder.Engine;
            FPreview.Prepare();
        }

        protected override void OnFormClosed(FormClosedEventArgs e)
        {
            FPreview.Engine = null;
            FBuilder.Dispose();
            base.OnFormClosed(e);
        }
    }
}
```

## Preview, WPF

```xml
<Window x:Class="ReportsDemo.TPreviewWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:rep="clr-namespace:esegece.sgcReports;assembly=esegece.sgcReports.Wpf"
        Title="Sales" Width="1000" Height="800">
  <rep:TsgcWpfReportPreview x:Name="Preview" />
</Window>
```

```csharp
using System;
using System.Collections.Generic;
using System.Threading.Tasks;
using System.Windows;
using esegece.sgcReports;

namespace ReportsDemo
{
    public partial class TPreviewWindow : Window
    {
        public TPreviewWindow()
        {
            InitializeComponent();
            Loaded += async (s, e) => await ShowReportAsync(TSalesReport.Sample());
        }

        // prepare on a worker thread, show on the UI thread
        private async Task ShowReportAsync(List<TSale> aSales)
        {
            TsgcReportBuilder oBuilder = TSalesReport.Build(aSales);
            try
            {
                TsgcReportPreparedPages oPages = await Task.Run(() => oBuilder.Engine.Prepare());
                Preview.LoadPrepared(oPages);
            }
            finally
            {
                oBuilder.Dispose();
            }
        }
    }
}
```

`Preview.Engine = oBuilder.Engine; Preview.Prepare();` is the synchronous
form, as on WinForms. `Print`, `PrintWithDialog` and `SaveToPDF` are on the
WPF preview too.

## Preview, Avalonia

```xml
<Window xmlns="https://github.com/avaloniaui"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:rep="using:esegece.sgcReports"
        x:Class="ReportsDemo.TPreviewWindowAvalonia"
        Title="Sales" Width="1000" Height="800">
  <rep:TsgcAvaloniaReportPreview x:Name="Preview" />
</Window>
```

```csharp
using System;
using Avalonia.Controls;
using esegece.sgcReports;

namespace ReportsDemo
{
    public partial class TPreviewWindowAvalonia : Window
    {
        private readonly TsgcReportBuilder FBuilder = TSalesReport.Build(TSalesReport.Sample());

        public TPreviewWindowAvalonia()
        {
            InitializeComponent();
            Preview.Engine = FBuilder.Engine;
            Preview.Prepare();
        }

        protected override void OnClosed(EventArgs e)
        {
            Preview.Engine = null;
            FBuilder.Dispose();
            base.OnClosed(e);
        }
    }
}
```

The Avalonia preview has no print method: save the PDF (`SaveToPDF`, or
`SaveToPDFWithDialog` for the save dialog) and print that file.

## The end user designer

The designers edit `Engine.Report`. Give them the engine and every source the
user may bind, then start a report or open a JSON definition:

```csharp
using esegece.sgcReports;

namespace ReportsDemo
{
    public static class TDesignerSample
    {
        public static void Setup(TsgcWpfReportDesigner aDesigner, TsgcReportEngine aEngine,
            TsgcReportDataSource aSales)
        {
            aDesigner.Engine = aEngine;
            aDesigner.AddDataSource(aSales);
            aDesigner.LoadFromFile("sales_report.json"); // or NewReport()
        }
    }
}
```

`TsgcWinFormsReportDesigner` and `TsgcAvaloniaReportDesigner` have the same
members. `SaveToFile` writes the JSON definition, and
`sgcReports_Definition.sgcReportLoadFromJSONFile(engine.Report, fileName)`
loads it in an app that has no designer.

## Things that catch people out

- A band's source name (`MasterData("Sales", ...)`) must match the source's
  `SourceName`, and the source must be added to the engine (`Data` on the
  builder, `AddDataSource` on the engine).
- Group headers compare consecutive records. Sort the data by the group
  expression first, or the same group prints several times.
- `Sum` in a group footer resets for every group; in the summary band it
  totals the whole report.
- `TsgcReportEnumerableSource` enumerates `Items` once per run: changes to an
  `ObservableCollection` show at the next `Prepare`, not live.
- An engine, its report, its sources and its exports belong to one thread at
  a time. On a server create them per request.
- Keep the engine alive while a preview shows it, and set `Engine = null`
  before disposing the builder.
- In WPF XAML the report controls need the `clr-namespace` mapping; the
  `sgc` URI of the other sgcUI products does not include them.

## Routing

- **API detail**: `reference/api/<Component>.md` has the properties, events and methods, each with its C# signature and, where the help documents it, a description. A documented component also has an `## Overview` section and a `## Method details` section with each method's parameters, return value, remarks and C# example.
- **Option / enum / delegate types**: property and event types link to `reference/types/<TypeName>.md`.
- **Examples**: `examples/<Component>.md` is a trimmed snippet from the shipped demo; `examples/index.md` maps every component to its demo.
- **Getting started**: `concepts/overview.md` covers the packages, the namespaces, the host naming rule and XAML.

## What is documented

Public instance properties, events and methods declared anywhere in the
library's own class chain. Members inherited from the .NET base classes are
left out, as are internals, so a page shows the surface a caller writes
against and nothing else.

If a component you need is not here, read `concepts/coverage.md` in the
`sgcui-dotnet` skill before assuming a different name for it.
The .NET assemblies carry fewer components than the Delphi library, and saying
so is more useful than guessing an API that does not exist.
