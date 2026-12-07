# TsgcReportImporter

kind: class
unit: sgcReports_Import

## Overview

**Unit:** sgcReports_Import (.NET: namespace esegece.sgcReports)

Converts a FastReport report (.fr3), a QuickReport form (.dfm with a TQuickRep) or a ReportBuilder template (.rtm) into a TsgcReport, which you save as a JSON report definition. It maps the pages, bands, items, styles, data fields and expressions it knows, and lists everything else in `ImportResult.Issues`, so you know what to check or build again. The importer only reads the file: FastReport, QuickReport and ReportBuilder do not need to be installed. It converts the layout, not the data. The data sources are added at run time, as for any other report.

TsgcReportImporter is a class, not a palette component, and it has no events. It is part of the Registered edition: in Delphi the unit compiles only with `SGC_REPORTS_ADVANCED`, which the Community edition does not define. The report designers use it for their Import... command. See How to: import FastReport, QuickReport and ReportBuilder reports.

### Formats

| Format | File | Detected by | Notes |
| --- | --- | --- | --- |
| rifFastReport | FastReport VCL report, .fr3 (XML) | The root element TfrxReport. | UTF-8. A declared encoding other than utf-8 or windows-1252 raises "Unsupported encoding". FastReport .NET .frx files are not read. |
| rifQuickReport | Delphi form with a TQuickRep, .dfm, text or binary | A form whose objects contain a TQuickRep, or objects that own TQRBand, TQRSubDetail or TQRGroup children. | A text form is read as UTF-8 when it has a BOM, else as ANSI (code page 1252). `ReportName` picks the TQuickRep. |
| rifReportBuilder | ReportBuilder template, .rtm, text or binary, or a form that holds a TppReport | A form or template whose objects contain a TppReport. | `ReportName` picks the TppReport. RAP code is not converted. |
| rifAuto | — | — | The default. The format is detected from the first bytes, after a UTF-8 BOM and white space. A file that matches no format raises "Unknown report format". |

### Errors

The importer raises `ESgcReportImportError` (.NET: an exception class of the same name) when it can not read the file as a report:

- "Unknown report format": the first bytes match no supported format.
- "No report found": a FastReport file without a report page, or a form or template without a TQuickRep or TppReport.
- "Report <name> not found": ReportName names no TQuickRep or TppReport of the file.
- "Malformed XML at line N: ...", "Malformed DFM at line N: ..." and "Malformed binary DFM: ...": the file is damaged or is not a report file. The message has the line and the reason.
- "Unsupported encoding ...": an .fr3 file that declares an encoding other than utf-8 or windows-1252.

Unknown objects, properties and expressions never raise. They are issues.

### TsgcReportImportResult

| Property | Type | Description |
| --- | --- | --- |
| Format | TsgcReportImportFormat | The format that was read. |
| PageCount / BandCount / ItemCount / StyleCount | Integer | The pages, bands, items and styles written to the report. |
| ExpressionCount | Integer | The expressions the importer met. |
| TranslatedCount | Integer | The expressions that were translated and accepted by the sgcReports expression parser. |
| Issues | TsgcReportImportIssues | What could not be imported, in document order. See Issues. |
| DataSourceNames | TStrings (.NET: List<string>) | The data sources the report reads, after DataSourceMap, sorted and without duplicates. Add a data source with each SourceName to the engine before you prepare the report. |
| Variables | TStrings (.NET: List<string>) | The FastReport variables and the ReportBuilder parameters, as Name=Value lines. |

`Clear` empties the result. Every import calls it first.

### Issues

`ImportResult.Issues` is a TsgcReportImportIssues collection (.NET: a List<TsgcReportImportIssue>). `Count` and `Items[i]`, the default property, read it, and `CountOf(aKind)` returns the number of issues of one kind. Each TsgcReportImportIssue has these properties:

| Property | Description |
| --- | --- |
| Kind | TsgcReportImportIssueKind, see the next table. |
| ObjectName | The name of the object in the source file, for example `Memo5`. |
| ObjectClass | The class of the object in the source file, for example `TfrxRichView`. `DataSet` for a data source and `Variable` for a variable. |
| Path | Where the object is in the imported report, with the final names: `Report` for the FastReport report itself, the page name, `Page/Band` or `Page/Band/Item`, and `Datasets/<name>`, `Variables/<name>` or `Data/<name>` for data. A QuickReport or ReportBuilder page is named after its TQuickRep or TppReport. |
| PropertyName | The property in the source file, for example `Frame.Style`. Empty for riiObject. |
| Reason | An English sentence, for example "Object type not supported". |
| SourceText | The original expression, script, handler name or value. |

| Kind | Meaning | What to do |
| --- | --- | --- |
| riiObject | The object was not imported, for example a rich text, a chart, a crosstab or a dialog page. | Build it again in the designer, for example as a crosstab or a custom item. |
| riiProperty | The object was imported, but a property was ignored or approximated. | Check the object in the designer and in the preview. |
| riiExpression | An expression was kept as literal text (each [ doubled) or translated with a loss. A group, highlight or visible condition that can not be translated is left empty. SourceText holds the original. | Write the expression again, see Expressions and Expression functions. |
| riiScript | A report script, an event handler or ReportBuilder RAP code was not converted. SourceText holds the code or the handler name. Nothing is written to `TsgcReport.Script`. | Write it again as a report script or as code of your application. |
| riiDataSource | A data source or a variable the report needs at run time. The issue of a detail band also says "link it to its master X at run time (MasterSource, MasterFields)". | Add a data source with that SourceName to the engine, or give the variable a value. |

### Units, fonts and styles

- The report keeps millimetres. FastReport pixels are converted at 96 pixels per inch, QuickReport sizes come from Size.Values (tenths of a millimetre) and ReportBuilder sizes from its mm values (thousandths of a millimetre). Lengths are rounded to 0.001 mm.
- Font sizes come from Font.Height (FastReport, and QuickReport with the PixelsPerInch of the form) or from Font.Size (ReportBuilder), rounded to 0.01 pt. Frame and pen widths are converted to points.
- TColor values are converted to RGB. Named and system colours such as clWindowText, clWindow and clBtnFace map to fixed values. clNone and clDefault give no colour. A transparent object has no fill.
- A3, A4, A5, Letter and Legal map to the paper sizes of sgcReports. Any other size is a custom paper with its width and height. Orientation, margins and page columns are imported. A FastReport page prints the report title above the page header unless its TitleBeforeHeader is False, and the importer copies that setting into TsgcReportPage.TitleBeforeHeader, so the imported report keeps the order of its source.
- Each item gets a style from its font, fill, frame and padding, and identical styles are shared. A style keeps the FastReport style name when its values match, else it is named Style1, Style2 and so on. Alignment goes to the text item, not to the style.
- Pages, bands and items keep their names (ReportBuilder: UserName when set). An empty or duplicate name gets the class name without the T and a number.
- The FastReport ReportOptions.Name, Author and Description become Title, Author and Subject. The title comes from ReportTitle in QuickReport and from PrinterSetup.DocumentName in ReportBuilder.

### Bands

| sgcReports band | FastReport | QuickReport | ReportBuilder |
| --- | --- | --- | --- |
| rbtReportTitle | TfrxReportTitle | TQRBand rbTitle | TppTitleBand |
| rbtReportSummary | TfrxReportSummary | TQRBand rbSummary | TppSummaryBand |
| rbtPageHeader | TfrxPageHeader | TQRBand rbPageHeader | TppHeaderBand |
| rbtPageFooter | TfrxPageFooter | TQRBand rbPageFooter | TppFooterBand |
| rbtColumnHeader | TfrxColumnHeader | TQRBand rbColumnHeader | TppColumnHeaderBand |
| rbtColumnFooter | TfrxColumnFooter | — | TppColumnFooterBand |
| rbtMasterData | TfrxMasterData | TQRBand rbDetail, with the DataSet of the TQuickRep | TppDetailBand, with the DataPipeline of the report |
| rbtDetailData | TfrxDetailData, TfrxSubdetailData | TQRSubDetail | — |
| rbtGroupHeader | TfrxGroupHeader (Condition, KeepTogether, StartNewPage, ReprintOnNewPage). The TfrxHeader of the first master band becomes a group with the expression 1 around the data. | TQRGroup (Expression, ForceNewPage, ReprintOnNewPage) | TppGroupHeaderBand of a TppGroup that breaks on a data field, or on the field of a TppDBText |
| rbtGroupFooter | TfrxGroupFooter, and the TfrxFooter of the first master band | The TQRBand rbGroupFooter named by the FooterBand of a TQRGroup | TppGroupFooterBand |
| rbtChild | TfrxChild, and the TfrxHeader of a detail band (a child of its master) | TQRChildBand, and the HeaderBand of a TQRSubDetail | — |

Band properties: height, stretch (CanGrow), start new page, keep together, print on the first and the last page, the FastReport OutlineText (a bookmark) and a hidden band (VisibleExpression False). FastReport bands keep the order of their Top position, so groups nest from outer to inner as the engine needs. A TppSubReport becomes a subreport item and its TppChildReport a new page.

Not imported (riiObject): TfrxOverlay, TfrxNullBand, the TfrxFooter of a detail band, groups around a second FastReport master band, the pages and bands of a TfrxDialogPage, the QuickReport rbOverlay band, the FooterBand of a TQRSubDetail, TppPageStyle and a second ReportBuilder band of the same type.

### Items

| sgcReports item | FastReport | QuickReport | ReportBuilder |
| --- | --- | --- | --- |
| rikText | TfrxMemoView, TfrxSysMemoView, TfrxDMPMemoView | TQRLabel, TQRDBText, TQRExpr, TQRSysData, TQRMemo, TQRExprMemo | TppLabel, TppDBText, TppMemo, TppDBMemo, TppSystemVariable, TppDBCalc |
| rikRichText | TfrxMemoView with AllowHTMLTags | — | — |
| rikImage | TfrxPictureView | TQRImage, TQRDBImage | TppImage, TppDBImage |
| rikLine | TfrxLineView, TfrxShapeView skDiagonal1 and skDiagonal2 | TQRShape qrsHorLine and qrsVertLine | TppLine |
| rikShape | TfrxShapeView skRectangle, skRoundRectangle and skEllipse | TQRShape qrsRectangle, qrsRoundRect and qrsCircle | TppShape stRectangle, stSquare, stRoundRect, stRoundSquare, stEllipse and stCircle |
| rikBarcode | TfrxBarCodeView (Code 128, Code 39, EAN-13, EAN-8, UPC-A, Interleaved 2 of 5, Codabar, EAN-128) and TfrxBarcode2DView (QR Code, Data Matrix, PDF417) | — | TppBarCode and TppDBBarCode (Code 128, Code 39, EAN-13, EAN-8, UPC-A, Interleaved 2 of 5, Codabar) |
| rikCheckBox | TfrxCheckBoxView | TQRCheckBox, TQRDBCheckBox | TppCheckBox, TppDBCheckBox |
| rikSubreport | TfrxSubreport | — | TppSubReport |

- A data field with no text becomes `[Source.Field]`, with the field name in double quotes when it is not an identifier. A literal [ is written [[.
- Text items keep word wrap, horizontal and vertical alignment, rotation by 0, 90, 180 or 270 degrees, stretch (CanGrow), padding, hyperlinks and the display format. A FastReport numeric format such as %2.2f becomes a FormatFloat mask such as 0.00.
- Embedded PNG, JPEG, GIF and BMP pictures are imported. A database image keeps its field in Image.DataField and is not rendered (riiProperty).
- The highlights of a FastReport text become highlights with a translated condition and a style of their own.
- The children of a TppRegion are moved into the band (riiProperty for the frame and fill of the region).

Not imported (riiObject): TfrxRichView, TfrxChartView, TfrxCrossView, TfrxDBCrossView, TfrxOLEView, TfrxGradientView, TfrxTableObject, TfrxMapView, TfrxCellularText, TfrxDigitalSignatureView, TQRRichText, TQRDBRichText, TppRichText, TppDBRichText, TppCrossTab, TppTeeChart, TppDPTeeChart, TppVariable (its value comes from RAP code), triangles and diamonds, the QuickReport qrsTopAndBottom and qrsRightAndLeft shapes, other barcode types and any other class.

### Expressions

The text of FastReport and QuickReport items is split into literal text and `[expressions]`, with the FastReport ExpressionDelimiters, nested brackets and quotes respected. Each expression is translated to the sgcReports syntax and checked by the expression parser. When the parser refuses it, or a token has no equivalent, the original text stays as literal text with a riiExpression issue. ReportBuilder has no expression text outside RAP code; its group breaks, DBCalc items and check boxes give their own expressions.

- `<Source."Field">` and `Source."Field"` become `Source."Field"`, with DataSourceMap applied. QuickReport fields are `Table.Field`.
- `<Var>` becomes `Var`. A variable name that is not an identifier is not translated.
- Page and Page# become Page, TotalPages and TotalPages# become TotalPages, Line and Line# become Line, Date and Time stay, Now becomes Now().
- The operators + - * / div mod = <> < > <= >= and or not, strings and numbers are kept. xor, shl, shr, #nn character literals and set literals have no equivalent.

| FastReport | sgcReports |
| --- | --- |
| IIF, Trim, TrimLeft, TrimRight, Length, Copy, Pos, FormatFloat, FormatDateTime, Round, Trunc, Int, Abs, Sqrt, Power, EncodeDate | The same name |
| UpperCase, AnsiUpperCase / LowerCase, AnsiLowerCase | Upper / Lower |
| NameCase | Proper |
| IntToStr, FloatToStr, CurrToStr, VarToStr | Str |
| DateToStr(x) / TimeToStr(x) / DateTimeToStr(x) | FormatDateTime('ddddd', x) / FormatDateTime('tt', x) / FormatDateTime('c', x) |
| StrToInt, StrToFloat, StrToCurr / StrToDate, StrToDateTime | ToNumber / ToDate |
| Frac(x) | (x - Int(x)) |
| Max(a, b) / Min(a, b) | MaxOf / MinOf |
| IncMonth | AddMonths |
| YearOf, MonthOf, DayOf, HourOf, MinuteOf, SecondOf | Year, Month, Day, Hour, Minute, Second |
| SUM, AVG, MIN, MAX / COUNT(band) | Sum, Avg, Min, Max / Count(). The band argument is dropped: the printing band gives the scope. A flags argument other than 0 gives riiExpression. |

| QuickReport | sgcReports |
| --- | --- |
| SUM, COUNT, MAX, MIN, AVERAGE | Sum, Count(), Max, Min, Avg |
| IF | IIF |
| STR, UPPER, LOWER, COPY, INT, SQRT, DATE, TIME | The same function |
| PRETTY | Proper |
| FRAC(x) | (x - Int(x)) |
| FORMATNUMERIC(f, x) | FormatFloat(f, x) |
| PAGENUMBER / REPORTTITLE | Page / the report title as a string |

### System values and calculations

| Source | sgcReports text |
| --- | --- |
| TQRSysData qrsDate, qrsTime, qrsDateTime | [Date], [Time], [Now()] |
| TQRSysData qrsPageNumber, qrsDetailNo | [Page], [Line] |
| TQRSysData qrsDetailCount | [Count()], in a group footer or the summary |
| TQRSysData qrsReportTitle | The ReportTitle of the TQuickRep as literal text. The Text property is the prefix. |
| TppSystemVariable vtPageNo, vtPageNoDesc | [Page], Page [Page] |
| TppSystemVariable vtPageCount, vtPageSet, vtPageSetDesc | [TotalPages], [Page] of [TotalPages], Page [Page] of [TotalPages] |
| TppSystemVariable vtDate, vtTime, vtDateTime, vtPrintDateTime | [Date], [Time], [Now()], [Now()] |
| TppSystemVariable vtDocumentName | The report title as literal text |
| TppDBCalc dcSum, dcCount, dcAverage, dcMinimum, dcMaximum | Sum, Count(), Avg, Min, Max of Pipeline.Field |

### Data, variables and scripts

- Bands and items use the FastReport DataSetName, the QuickReport DataSet component name or the ReportBuilder DataPipelineName, then DataSourceMap. Each name goes to DataSourceNames with one riiDataSource issue. Master detail links are set at run time (MasterSource, MasterFields) and are named in that issue.
- FastReport variables and the ReportBuilder TppParameterList go to Variables, with a riiDataSource issue each. FastReport data pages, ReportBuilder data modules and their SQL (in SourceText) give riiDataSource too.
- The FastReport ScriptText, every event handler named in the file and ReportBuilder RAP code give riiScript.
- An inherited FastReport report (ParentReport) gives riiObject: import the parent report first, see Report inheritance.

### Limits

- Only FastReport VCL .fr3, QuickReport forms and ReportBuilder templates are read.
- Before Delphi 2009, characters outside the ANSI code page are lost.
- The same file always gives the same JSON, byte for byte, and the same issues in the same order.

### Example

Imports the QuickReport form `qr_list.dfm` of the ReportImport demo, renames its data set, lists the issues and saves the definition.

```pascal
oReport := TsgcReport.Create(nil);
oImporter := TsgcReportImporter.Create;
try
  // QuickReport data set = sgcReports data source
  oImporter.DataSourceMap.Values['tblCustomers'] := 'Customers';
  oImporter.ImportFromFile(oReport, 'qr_list.dfm');
  WriteLn(Format('%d pages, %d bands, %d items, %d styles, %d issues',
    [oImporter.ImportResult.PageCount, oImporter.ImportResult.BandCount,
    oImporter.ImportResult.ItemCount, oImporter.ImportResult.StyleCount,
    oImporter.ImportResult.Issues.Count]));
  for i := 0 to oImporter.ImportResult.Issues.Count - 1 do
  begin
    oIssue := oImporter.ImportResult.Issues[i];
    WriteLn(GetEnumName(TypeInfo(TsgcReportImportIssueKind),
      Ord(oIssue.Kind)), ' ', oIssue.Path, ' ', oIssue.PropertyName, ': ',
      oIssue.Reason);
  end;
  sgcReportSaveToJSONFile(oReport, 'qr_list.json');
finally
  oImporter.Free;
  oReport.Free;
end;
```

oReport is a TsgcReport, oImporter a TsgcReportImporter, oIssue a TsgcReportImportIssue and i an Integer (units SysUtils, TypInfo, sgcReports_Model, sgcReports_Definition and sgcReports_Import).

Output:

```
1 pages, 5 bands, 11 items, 3 styles, 3 issues
riiScript QuickRep1 BeforePrint: Event handler not converted
riiDataSource QuickRep1/DetailBand1 : Add a data source with SourceName Customers
riiObject QuickRep1/PageFooterBand1/QRRichText1 : Object type not supported
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Format: TsgcReportImportFormat` | [TsgcReportImportFormat](./TsgcReportImportFormat.md) | The format of the file. rifAuto detects it. Another value skips the detection, but the file must still hold a report of that format. |
| `DataSourceMap: TStrings` | `TStrings` | Renames data sources, one `OldName=NewName` entry per FastReport data set, QuickReport data set component or ReportBuilder pipeline. The new name is written to DataSourceName and to every field reference. Assigning the property copies the entries. In .NET the keys are not case sensitive. |
| `ReportName: string` | `string` | The component name of the TQuickRep or TppReport to import when the file holds more than one. Empty: the first one in the file. A name that does not exist raises "Report <name> not found". It is not used for FastReport files. |
| `ImportResult: TsgcReportImportResult (read-only)` | [TsgcReportImportResult](./TsgcReportImportResult.md) | Read only. What the last import found: counts, issues, data source names and variables. Every import clears it first. |

## Methods

```pascal
procedure ImportFromStream(aReport: TsgcReport; aStream: TStream);
procedure ImportFromFile(aReport: TsgcReport; const aFileName: string);
function ImportToJSON(const aFileName: string): string;
```

| Methods | Description |
| --- | --- |
| `ImportFromStream` | The same, reading the stream from its current position. |
| `ImportFromFile` | Imports the file into aReport and replaces its content. The import is atomic: the file is read into a private report, which is assigned to aReport only when the whole file was converted. After an exception aReport is unchanged and ImportResult holds what was collected until then. |
| `ImportToJSON` | Imports the file and returns the JSON definition of the report, indented (`sgcReportSaveToJSON`). ImportResult is filled as by ImportFromFile. |

## Method details

### ImportFromStream

The same, reading the stream from its current position.

```pascal
procedure ImportFromStream(aReport: TsgcReport; aStream: TStream);
```

```cpp
void __fastcall ImportFromStream(TsgcReport * aReport, TStream * aStream);
```

### ImportFromFile

Imports the file into aReport and replaces its content. The import is atomic: the file is read into a private report, which is assigned to aReport only when the whole file was converted. After an exception aReport is unchanged and ImportResult holds what was collected until then.

```pascal
procedure ImportFromFile(aReport: TsgcReport; const aFileName: string);
```

```cpp
void __fastcall ImportFromFile(TsgcReport * aReport, const UnicodeString aFileName);
```

### ImportToJSON

Imports the file and returns the JSON definition of the report, indented (`sgcReportSaveToJSON`). ImportResult is filled as by ImportFromFile.

```pascal
function ImportToJSON(const aFileName: string): string;
```

```cpp
UnicodeString __fastcall ImportToJSON(const UnicodeString aFileName);
```

**Returns:** string

