# TsgcGridCellFormat

kind: record
unit: sgcGrid_CellFormat

## Overview

The format of one cell in Excel mode, a record in the unit sgcGrid_CellFormat (a struct in .NET). TsgcGridData stores the formats in a table, TsgcGridCellFormats, and every cell keeps the id of its format, so equal formats are stored once. See Cell Formatting.

Registered edition only (SGC_GRID_ADVANCED). The whole unit is empty in the Community edition.

### Fields

| Field | Type | Description |
| --- | --- | --- |
| Bold, Italic, Underline, StrikeOut | Boolean | The font styles of the cell. |
| FontSize | Double | The font size in logical pixels. 0 uses the font size of the grid. |
| FontColor | TsgcUIColor | The text colour, ARGB. 0 keeps the colour of the grid. |
| FillColor | TsgcUIColor | The background colour, ARGB. 0 for no fill. |
| Alignment | TsgcGridAlignment | gaLeft, gaCenter or gaRight. gaAuto uses the alignment of the column. |
| VerticalAlignment | TsgcGridVerticalAlignment | gvaTop, gvaCenter or gvaBottom. gvaAuto centres the text. |
| WordWrap | Boolean | True wraps the text inside the row. False uses the WordWrap of the column. |
| NumberFormat | string | A FormatFloat or FormatDateTime picture, the syntax of DisplayFormat. A % outside quotes multiplies by 100. Empty uses the DisplayFormat of the column. |
| Borders | TsgcGridCellBorders | The sides with a border, a set of gcbLeft, gcbTop, gcbRight and gcbBottom (a flags enum in .NET). |
| BorderStyle | TsgcGridCellBorderStyle | gcbsThin, gcbsMedium, gcbsThick, gcbsDashed, gcbsDotted or gcbsDouble. |
| BorderColor | TsgcUIColor | The border colour, ARGB. 0 uses the text colour of the theme. |
| QuotePrefix | Boolean | True stores the cell as forced text, the value typed after a leading apostrophe: a value starting with `=` is not a formula. Saved and loaded as `quotePrefix` in XLSX files. It is not a format part, so sgcGridCellFormatMerge keeps the flag of aBase. Clearing the formats of a cell keeps the flag when its text would type back as a value (it starts with `=`, or is a number, a percentage or TRUE/FALSE). |

### Format parts

TsgcGridCellFormatPart names the parts FormatSelection and sgcGridCellFormatMerge copy: gcfBold, gcfItalic, gcfUnderline, gcfStrikeOut, gcfFontSize, gcfFontColor, gcfFillColor, gcfAlignment, gcfVerticalAlignment, gcfWordWrap, gcfNumberFormat and gcfBorders (Borders, BorderStyle and BorderColor). TsgcGridCellFormatParts is a set of them, a flags enum in .NET.

### Functions

| Function | Returns | Description |
| --- | --- | --- |
| sgcGridCellFormatEmpty | TsgcGridCellFormat | A format with every part off: no styles, FontSize 0, colours 0, gaAuto, gvaAuto, no WordWrap, no NumberFormat, no borders and gcbsThin. Start every format from it. |
| sgcGridCellFormatIsEmpty(aFormat) | Boolean | True when every field equals the empty format. |
| sgcGridCellFormatMerge(aBase, aFormat, aParts) | TsgcGridCellFormat | aBase with the parts aParts taken from aFormat. |
| sgcGridFormatCellValue(aValue, aDataType, aNumberFormat, aSettings) | string | The text of a value with a NumberFormat, as the grid shows it. Null gives an empty text, and text, booleans and error texts pass unchanged. |

In .NET the functions are static methods of the class sgcGrid_CellFormat, for example sgcGrid_CellFormat.sgcGridCellFormatEmpty().

### TsgcGridCellFormats

The table of formats of a TsgcGridData, its CellFormats property. Id 0 is no format. The table only grows, so an id stays valid for the life of the data (TsgcGridData.Clear empties it).

| Member | Description |
| --- | --- |
| Add(aFormat) | Returns the id of an equal format already in the table, 0 for an empty format, else adds it and returns the new id. |
| Count | The number of formats. The valid ids are 0 to Count. |
| Items[aId] | Default property (an indexer in .NET). The format of an id, the empty format for 0 and for an unknown id. |
| Clear | Drops every format. |

### Example

```pascal
uses
  sgcGrid_Columns, sgcGrid_Data, sgcGrid_CellFormat;

procedure HighlightHeaderRow(aData: TsgcGridData);
var
  vFormat: TsgcGridCellFormat;
  i: Integer;
begin
  vFormat := sgcGridCellFormatEmpty;
  vFormat.Bold := True;
  vFormat.Alignment := gaCenter;
  vFormat.Borders := [gcbBottom];
  vFormat.BorderStyle := gcbsDouble;
  for i := 0 to aData.Columns.Count - 1 do
    aData.SetCellFormat(0, i, vFormat);
  // every cell of the row shares one id of aData.CellFormats
end;
```

No public or published members.
