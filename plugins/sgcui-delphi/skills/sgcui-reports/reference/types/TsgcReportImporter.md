# TsgcReportImporter

kind: class
unit: sgcReports_Import

## Properties

| Delphi | Type |
| --- | --- |
| `Format: TsgcReportImportFormat` | [TsgcReportImportFormat](./TsgcReportImportFormat.md) |
| `DataSourceMap: TStrings` | `TStrings` |
| `ReportName: string` | `string` |
| `ImportResult: TsgcReportImportResult (read-only)` | [TsgcReportImportResult](./TsgcReportImportResult.md) |

## Methods

```pascal
procedure ImportFromStream(aReport: TsgcReport; aStream: TStream);
procedure ImportFromFile(aReport: TsgcReport; const aFileName: string);
function ImportToJSON(const aFileName: string): string;
```

