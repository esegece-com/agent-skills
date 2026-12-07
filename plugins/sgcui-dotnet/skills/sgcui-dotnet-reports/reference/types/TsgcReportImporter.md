# TsgcReportImporter

namespace: esegece.sgcReports
assembly: esegece.sgcReports

## Properties

| Property | Type |
| --- | --- |
| `Dictionary<string, string> DataSourceMap { get; set; }` | `Dictionary<string, string>` |
| `TsgcReportImportFormat Format { get; set; }` | [TsgcReportImportFormat](TsgcReportImportFormat.md) |
| `TsgcReportImportResult ImportResult { get; }` | [TsgcReportImportResult](TsgcReportImportResult.md) |
| `string ReportName { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void ImportFromFile(TsgcReport aReport, string aFileName)` | `void` |
| `void ImportFromStream(TsgcReport aReport, Stream aStream)` | `void` |
| `string ImportToJSON(string aFileName)` | `string` |

