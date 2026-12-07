# TsgcReportBand

namespace: esegece.sgcReports
assembly: esegece.sgcReports

## Properties

| Property | Type |
| --- | --- |
| `string AfterDataScript { get; set; }` | `string` |
| `string AfterPrintScript { get; set; }` | `string` |
| `string Anchor { get; set; }` | `string` |
| `TsgcReportBandType BandType { get; set; }` | [TsgcReportBandType](TsgcReportBandType.md) |
| `string BeforePrintScript { get; set; }` | `string` |
| `TsgcReportBiDiMode BiDiMode { get; set; }` | [TsgcReportBiDiMode](TsgcReportBiDiMode.md) |
| `string Bookmark { get; set; }` | `string` |
| `bool CanGrow { get; set; }` | `bool` |
| `bool CanShrink { get; set; }` | `bool` |
| `string ChildBandName { get; set; }` | `string` |
| `TCollection Collection { get; set; }` | [TCollection](TCollection.md) |
| `string DataSourceName { get; set; }` | `string` |
| `string DisplayName { get; }` | `string` |
| `bool DrillDown { get; set; }` | `bool` |
| `bool DrillExpanded { get; set; }` | `bool` |
| `string GroupExpression { get; set; }` | `string` |
| `double Height { get; set; }` | `double` |
| `int Index { get; set; }` | `int` |
| `TsgcReportItems Items { get; set; }` | `TsgcReportItems` |
| `bool KeepTogether { get; set; }` | `bool` |
| `string Name { get; set; }` | `string` |
| `bool PrintOnFirstPage { get; set; }` | `bool` |
| `bool PrintOnLastPage { get; set; }` | `bool` |
| `bool RepeatOnEveryPage { get; set; }` | `bool` |
| `bool StartNewPage { get; set; }` | `bool` |
| `string StyleName { get; set; }` | `string` |
| `string VisibleExpression { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(object aSource)` | `void` |
| `TsgcReport GetReport()` | `TsgcReport` |
| `bool IsRightToLeft()` | `bool` |

