---
name: sgcui-reports
description: Use for the eSeGeCe sgcReports reporting components in Delphi or C++Builder: report and report engine, dataset, JSON and event sources, PDF, CSV, XLSX and image export, preview, and the report designer.
compatibility: Requires Delphi 7 to Delphi 13 (FireMonkey from Delphi XE6), or C++Builder 2007 to 13. A valid eSeGeCe license is required.
metadata:
  author: eSeGeCe
  version: "2026.11.0"
  product: sgcUI
---

# sgcReports

sgcReports is a banded report engine for Delphi and C++Builder. A report is a
model of pages, bands and items; the engine runs it against your data sources
and produces prepared pages, which the previews show and the exporters write
to PDF, XLSX, CSV or PNG. It runs headless, so the same report works in a
desktop app, a Linux daemon or a web server.

## When to use this skill

- Build a report in code with the model API, the fluent builder or a JSON
  definition loaded at run time
- Bind a TDataSet, a JSON document or your own events as data sources
- Group records, with group headers, footers and Sum or Count totals
- Master and detail reports, such as invoices with their lines
- Preview and print in VCL or FireMonkey
- Export to PDF (including PDF/A and PDF/UA), XLSX, CSV and PNG
- Let end users edit reports with the embedded designer
- Migrate from QuickReport (there is a migration demo)

For PDF drawing outside a report, load `sgcui-pdf`. For a grid on screen
rather than a printed document, load `sgcui-grid`.

## Install and uses clause

sgcReports requires sgcPDF, and the sgcUI installer installs both. The units
you need for the model, data, engine and PDF export:

```pascal
uses
  sgcReports_Types, sgcReports_Model, sgcReports_Data, sgcReports_Layout,
  sgcReports_Engine, sgcReports_Export_PDF;
```

`sgcReports_Layout` declares `TsgcReportPreparedPages`, the result of
`Prepare`. Add `sgcReports_Fluent` for `TsgcReportBuilder`,
`sgcReports_Preview_VCL` or `sgcReports_Preview_FMX` for the previews, and
`sgcReports_Designer_VCL` for the designer.

## Before you start, ask the developer

1. **Model API, fluent builder or JSON?** All three produce the same report.
   JSON definitions can be edited by users and changed without recompiling.
2. **Where does the data come from?** A TDataSet (`TsgcReportDataSetSource`),
   a JSON array (`TsgcReportJSONSource`) or code (`TsgcReportEventSource`).
3. **Which outputs?** PDF, PDF/A, PDF/UA, XLSX, CSV, PNG are in every
   edition. DOCX export and the end-user designer are Registered only.
4. **Desktop or server?** On a server each thread needs its own engine,
   report and data sources.
5. **Which fonts?** A Linux daemon or an iOS app may have no usable system
   fonts; ship a TrueType file with the application.

## Components in this skill

| Component | Use it for |
| --- | --- |
| `TsgcReport` | The report model: pages, bands, items, styles |
| `TsgcReportEngine` | Runs the report against the data sources, `Prepare` |
| `TsgcReportDataSetSource` | A TDataSet as a named source, with master and detail fields |
| `TsgcReportJSONSource`, `TsgcReportEventSource` | JSON data and data supplied from events |
| `TsgcReportPDFExport` | PDF, PDF/A and PDF/UA output |
| `TsgcReportXLSXExport`, `TsgcReportCSVExport`, `TsgcReportImageExport` | Spreadsheet, CSV and PNG output |
| `TsgcReportPreviewVCL` / `TsgcReportPreviewFMX` | Preview with toolbar, print, save to PDF |
| `TsgcVCLReportDesigner` / `TsgcFMXReportDesigner` | Embedded end-user designer (Registered) |
| `TsgcReportHTTPEndpoint`, `TsgcReportHTMLViewer`, `TsgcReportHTMLDesigner` | Serve, view and design reports in a browser (needs sgcWebSockets) |

## Quickstart, fluent builder

```pascal
procedure TForm1.HelloFluent;
var
  vBuilder: TsgcReportBuilder;
begin
  vBuilder := TsgcReportBuilder.Create;
  try
    vBuilder.Units(ruPoints).Style('Title').Font('Helvetica', 18).Bold.EndStyle
      .Page.Paper(rpsA4).Margins(40, 40, 40, 40)
      .ReportTitle(40).Text('Hello, sgcReports', 0, 0, 400, 24).Style('Title')
      .EndBand.EndPage;
    vBuilder.SaveToPDF('hello.pdf');
  finally
    vBuilder.Free;
  end;
end;
```

## Binding a dataset: groups and totals

Bands refer to a source by its `SourceName`. Text items mix literal text with
`[expressions]`: fields as `[Source.Field]`, aggregates such as
`[Sum(Orders.Amount)]` and `[Count()]`, and `[Page]`, `[TotalPages]`,
`[Date]`.

```pascal
function TForm1.AddText(aBand: TsgcReportBand; const aText: string;
  aLeft, aWidth: Double): TsgcReportItem;
begin
  Result := aBand.Items.Add;
  Result.Kind := rikText;
  Result.Text.Text := aText; // literal text and [expressions]
  Result.Left := aLeft;
  Result.Width := aWidth;
  Result.Height := 14;
end;

procedure TForm1.BuildOrdersReport(aOrders: TDataSet);
var
  oPage: TsgcReportPage;
  oBand: TsgcReportBand;
begin
  FReport := TsgcReport.Create(Self);
  FReport.Units := ruPoints;
  FEngine := TsgcReportEngine.Create(Self);
  FEngine.Report := FReport;

  // the band refers to the source by SourceName, not by component
  FOrders := TsgcReportDataSetSource.Create(Self);
  FOrders.SourceName := 'Orders';
  FOrders.DataSet := aOrders; // sorted by Customer for the group
  FEngine.AddDataSource(FOrders);

  oPage := FReport.Pages.Add;
  oPage.PaperSize := rpsA4;

  oBand := oPage.Bands.Add;
  oBand.BandType := rbtGroupHeader;
  oBand.GroupExpression := 'Orders.Customer';
  oBand.Height := 20;
  AddText(oBand, '[Orders.Customer]', 0, 300);

  oBand := oPage.Bands.Add;
  oBand.BandType := rbtMasterData;
  oBand.DataSourceName := 'Orders';
  oBand.Height := 16;
  AddText(oBand, '[Orders.OrderNo]', 0, 100);
  AddText(oBand, '[Orders.Amount]', 400, 100).Text.DisplayFormat := '#,##0.00';

  oBand := oPage.Bands.Add;
  oBand.BandType := rbtGroupFooter; // aggregates reset per group
  oBand.Height := 20;
  AddText(oBand, 'Total [Sum(Orders.Amount)]', 300, 200);

  oBand := oPage.Bands.Add;
  oBand.BandType := rbtPageFooter;
  oBand.Height := 20;
  AddText(oBand, 'Page [Page] of [TotalPages]', 0, 200);
end;
```

For a detail band, add a second source with `MasterSource`, `MasterFields`
and `DetailFields` set, and a band with `BandType := rbtDetailData` and that
`DataSourceName`.

## Preview and export

```pascal
oPages := FEngine.Prepare; // the caller owns the prepared pages
oPDF := TsgcReportPDFExport.Create(nil);
oXLSX := TsgcReportXLSXExport.Create(nil);
try
  oPDF.Title := 'Orders by customer';
  oPDF.Language := 'en-US';
  oPDF.SaveToFile(oPages, 'orders.pdf');
  oXLSX.SaveToFile(oPages, 'orders.xlsx');
finally
  oXLSX.Free;
  oPDF.Free;
  oPages.Free;
end;

FPreview := TsgcReportPreviewVCL.Create(Self);
FPreview.Parent := Self;
FPreview.Align := alClient;
FPreview.Engine := FEngine;
FPreview.Prepare;
```

The end-user designer edits `Engine.Report`: set `Engine`, call
`AddDataSource` for every source the user may bind, then `LoadFromFile` or
`NewReport`. Its files are JSON definitions that `sgcReportLoadFromJSON` and
`sgcReportLoadFromJSONFile` load at run time.

## Things that catch people out

- `Prepare` returns a `TsgcReportPreparedPages` that you free. The preview's
  own `Prepare` manages its pages.
- A band's `DataSourceName` must match the source's `SourceName`, and the
  source must be added to the engine with `AddDataSource`.
- Group headers compare consecutive records. Sort the dataset by the group
  expression first, or the same group prints several times.
- `Sum` in a group footer resets for every group; the same expression in a
  summary band totals the whole report.
- `rikRichText` items take HTML-like markup, not RTF.
- An engine, its report, its sources and its exports belong to one thread.
  Share only a read-only JSON definition and the font manager. Call
  `sgcReportsConfigureForServer` once at start up in a multi-threaded server.
- In the Community edition reports with Chart or PivotTable items still
  export, with a placeholder and a warning instead of the item.

## Routing

- **Find a component**: `reference/components-index.md` lists every component and its `unit`, grouped by module.
- **Uses clause**: add the component's `unit:` value (shown on its API page) to your `uses` clause. Nothing compiles without it.
- **API detail**: `reference/api/<Component>.md` has the Properties, Events and Methods, each in both Delphi and C++Builder form. Where the help documents a component, the page also opens with an `Overview` section (what it is and how to set it up) and ends with `Method details` (parameters, return value, remarks and examples for each documented method).
- **Option / enum / event types**: property and event types link to `reference/types/<TypeName>.md`, which documents the sub-properties of option classes, the values of enums, and the parameter list of event handlers.
- **Examples**: `examples/index.md` is the full demo catalog; `examples/<Component>.md` is a focused, real usage snippet.
- **Concepts**: `concepts/overview.md` (getting started + uses-clause rule).
- **Version history**: `reference/history.md` lists what changed in each sgcUI release.

Only public and published members are documented. Method bodies, private fields and protected members are intentionally not included.

