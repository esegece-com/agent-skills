# TsgcReportSVGExport

unit: sgcReports_Export_SVG

Add `sgcReports_Export_SVG` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcReports_Export_SVG. **Edition:** every edition, Community included.

Exports one SVG 1.1 document per page, on every platform. The user unit is the point: width and height are the page size in points and the viewBox is the page, so the page scales without loss in a browser or a vector editor. Text stays text, so it can be selected and searched, shapes and lines are vectors and pictures are embedded as data URIs. `TComponent` based, with the page methods of TsgcReportImageExport.

### What is written

| Object | In the SVG |
| --- | --- |
| Text | One text element per line, placed as the PDF export places it. The alignment is kept by the text anchor, so a substituted font stays aligned, and justified lines are spread to the width of the box. The font family is followed by a generic family (sans-serif, serif or monospace); size, weight, style, decoration and colour are kept, right to left lines are marked right to left, and every text is clipped to its box. A rotated text keeps its rotation. The back colour and the frame of the box are drawn behind it. |
| Rich text | The runs at their prepared positions, with their back colours and hyperlinks. |
| Lines and shapes | Line, rect, rounded rect and ellipse elements with their stroke, fill and opacity. |
| Images | PNG, JPEG, GIF and BMP pictures as data URIs, stretched or kept in proportion as the item says. SVG pictures are embedded as SVG data URIs in an image element, never inline. |
| Barcodes | The bars as rectangles, plus the human readable text. |
| Check boxes | Vector shapes, as in the HTML export. |
| Custom items | The SVG of the renderer nested in the page, or a PNG picture at ImageDPI when the renderer gives no SVG. |
| Watermarks | Written first, behind the page content, and not clipped. |

Only text is rotated, as in the PDF export. Frames are drawn for text, rich text, check boxes and custom items. An external hyperlink wraps the object in a link. Fonts are referenced by family name and are not embedded.

### Not supported

Internal `#Name` links, anchors and the report outline (every page is a file of its own), embedded fonts, accessibility tags and several pages in one file.

### Example

```pascal
oPages := sgcEngine.Prepare;
try
  oSVG := TsgcReportSVGExport.Create(nil);
  try
    oSVG.Title := 'Orders';
    // one vector SVG per page: orders_page1.svg, orders_page2.svg, ...
    oSVG.SaveToFiles(oPages, 'orders_page%d.svg');
    WriteLn(oSVG.PageCount(oPages), ' pages written');
    // the first page as a string, for example for a web response
    vSVG := oSVG.GetSVG(oPages, 0);
    // the first page without background, to a stream
    oSVG.BackgroundColor := sgcReportColorNone;
    oStream := TFileStream.Create('page1.svg', fmCreate);
    try
      oSVG.SaveToStream(oPages, 0, oStream);
    finally
      oStream.Free;
    end;
  finally
    oSVG.Free;
  end;
finally
  oPages.Free;
end;
```

```cpp
TsgcReportPreparedPages *oPages = sgcEngine->Prepare();
try
{
  TsgcReportSVGExport *oSVG = new TsgcReportSVGExport(NULL);
  try
  {
    oSVG->Title = "Orders";
    // one vector SVG per page: orders_page1.svg, orders_page2.svg, ...
    oSVG->SaveToFiles(oPages, "orders_page%d.svg");
    int vCount = oSVG->PageCount(oPages);
    // the first page as a string, for example for a web response
    String vSVG = oSVG->GetSVG(oPages, 0);
  }
  __finally
  {
    delete oSVG;
  }
}
__finally
{
  delete oPages;
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `FontManager: TsgcReportFontManager` | [TsgcReportFontManager](../types/TsgcReportFontManager.md) | `__property TsgcReportFontManager * FontManager;` | Not published (public), not owned. Gives the font metrics of items without an explicit face, as in the PDF export. |
| `Warnings: TStrings (read-only)` | `TStrings` | `__property TStrings * Warnings /* read-only */;` | Public, read-only. Messages of the last export, for example pictures that cannot be read. |
| `PageFrom: Integer` | `Integer` | `__property int PageFrom;` | 1-based page range for SaveToFiles and PageCount; 0 means the first / last page. |
| `PageTo: Integer` | `Integer` | `__property int PageTo;` | 1-based page range for SaveToFiles and PageCount; 0 means the first / last page. |
| `BackgroundColor: TsgcReportColor` | `TsgcReportColor` | `__property TsgcReportColor BackgroundColor;` | Fill of the page. sgcReportColorNone writes no background, so the page is transparent. |
| `ImageDPI: Integer` | `Integer` | `__property int ImageDPI;` | Pixels per inch of the PNG pictures of custom items whose renderer gives no SVG. |
| `Title: string` | `string` | `__property UnicodeString Title;` | The title element of every document; an empty Title writes none. |

## Methods

Delphi

```pascal
function PageCount(aPages: TsgcReportPreparedPages): Integer;
function GetSVG(aPages: TsgcReportPreparedPages; aPageIndex: Integer): string;
procedure SaveToStream(aPages: TsgcReportPreparedPages; aPageIndex: Integer; aStream: TStream);
procedure SaveToFiles(aPages: TsgcReportPreparedPages; const aFileNamePattern: string);
```

C++Builder

```cpp
int __fastcall PageCount(TsgcReportPreparedPages * aPages);
UnicodeString __fastcall GetSVG(TsgcReportPreparedPages * aPages, int aPageIndex);
void __fastcall SaveToStream(TsgcReportPreparedPages * aPages, int aPageIndex, TStream * aStream);
void __fastcall SaveToFiles(TsgcReportPreparedPages * aPages, const UnicodeString aFileNamePattern);
```

| Methods | Description |
| --- | --- |
| `PageCount` | Number of pages SaveToFiles would write, PageFrom / PageTo applied. |
| `GetSVG` | The page aPageIndex (0-based, PageFrom / PageTo ignored) as an SVG document. |
| `SaveToStream` | Writes one page (0-based, PageFrom / PageTo ignored) as UTF-8. |
| `SaveToFiles` | Writes one SVG file per page of the range; aFileNamePattern contains %d, replaced by the 1-based page number. |

## Method details

### PageCount

Number of pages SaveToFiles would write, PageFrom / PageTo applied.

```pascal
function PageCount(aPages: TsgcReportPreparedPages): Integer;
```

```cpp
int __fastcall PageCount(TsgcReportPreparedPages * aPages);
```

**Returns:** Integer

### GetSVG

The page aPageIndex (0-based, PageFrom / PageTo ignored) as an SVG document.

```pascal
function GetSVG(aPages: TsgcReportPreparedPages; aPageIndex: Integer): string;
```

```cpp
UnicodeString __fastcall GetSVG(TsgcReportPreparedPages * aPages, int aPageIndex);
```

**Returns:** string

### SaveToStream

Writes one page (0-based, PageFrom / PageTo ignored) as UTF-8.

```pascal
procedure SaveToStream(aPages: TsgcReportPreparedPages; aPageIndex: Integer; aStream: TStream);
```

```cpp
void __fastcall SaveToStream(TsgcReportPreparedPages * aPages, int aPageIndex, TStream * aStream);
```

### SaveToFiles

Writes one SVG file per page of the range; aFileNamePattern contains %d, replaced by the 1-based page number.

```pascal
procedure SaveToFiles(aPages: TsgcReportPreparedPages; const aFileNamePattern: string);
```

```cpp
void __fastcall SaveToFiles(TsgcReportPreparedPages * aPages, const UnicodeString aFileNamePattern);
```

