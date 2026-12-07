# TsgcReportPDFEInvoice

kind: class
unit: sgcReports_Export_PDF

## Properties

| Delphi | Type |
| --- | --- |
| `XML: TBytes` | `TBytes` |
| `Profile: TsgcReportEInvoiceProfile` | [TsgcReportEInvoiceProfile](./TsgcReportEInvoiceProfile.md) |
| `FileName: string` | `string` |
| `Version: string` | `string` |

## Methods

```pascal
procedure Assign(aSource: TPersistent);
procedure Clear;
procedure LoadXMLFromFile(const aFileName: string);
procedure LoadXMLFromStream(aStream: TStream);
procedure SetXML(const aXML: string);
```

