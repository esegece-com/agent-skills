# TsgcReportSVGExport

namespace: esegece.sgcReports
assembly: esegece.sgcReports
host: none (model, shared by every host)
delphi: TsgcReportSVGExport (unit sgcReports_Export_SVG)

Add `using esegece.sgcReports;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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

```csharp
TsgcReportPreparedPages oPages = sgcEngine.Prepare();
using (var oSVG = new TsgcReportSVGExport())
{
  oSVG.Title = "Orders";
  // one vector SVG per page: orders_page1.svg, orders_page2.svg, ...
  oSVG.SaveToFiles(oPages, "orders_page%d.svg");
  Console.WriteLine(oSVG.PageCount(oPages) + " pages written");
  // the first page as a string, for example for a web response
  string vSVG = oSVG.GetSVG(oPages, 0);
  // the first page without background, to a stream
  oSVG.BackgroundColor = sgcReports_Types.sgcReportColorNone;
  using (var oStream = new FileStream("page1.svg", FileMode.Create))
    oSVG.SaveToStream(oPages, 0, oStream);
}
```

In .NET the class is TsgcReportSVGExport (namespace esegece.sgcReports), part of every edition. BackgroundColor is a `uint`, Warnings a TsgcStringList, and the errors are raised as EsgcReportSVGExport.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `uint BackgroundColor { get; set; }` | `uint` | Fill of the page. sgcReportColorNone writes no background, so the page is transparent. |
| `TsgcReportFontManager FontManager { get; set; }` | [TsgcReportFontManager](../types/TsgcReportFontManager.md) | Not published (public), not owned. Gives the font metrics of items without an explicit face, as in the PDF export. |
| `int ImageDPI { get; set; }` | `int` | Pixels per inch of the PNG pictures of custom items whose renderer gives no SVG. |
| `Component Owner { get; }` | `Component` | |
| `int PageFrom { get; set; }` | `int` | 1-based page range for SaveToFiles and PageCount; 0 means the first / last page. |
| `int PageTo { get; set; }` | `int` | 1-based page range for SaveToFiles and PageCount; 0 means the first / last page. |
| `string Title { get; set; }` | `string` | The title element of every document; an empty Title writes none. |
| `TsgcStringList Warnings { get; }` | [TsgcStringList](../types/TsgcStringList.md) | Public, read-only. Messages of the last export, for example pictures that cannot be read. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `string GetSVG(TsgcReportPreparedPages aPages, int aPageIndex)` | `string` | The page aPageIndex (0-based, PageFrom / PageTo ignored) as an SVG document. |
| `int PageCount(TsgcReportPreparedPages aPages)` | `int` | Number of pages SaveToFiles would write, PageFrom / PageTo applied. |
| `void SaveToFiles(TsgcReportPreparedPages aPages, string aFileNamePattern)` | `void` | Writes one SVG file per page of the range; aFileNamePattern contains %d, replaced by the 1-based page number. |
| `void SaveToStream(TsgcReportPreparedPages aPages, int aPageIndex, Stream aStream)` | `void` | Writes one page (0-based, PageFrom / PageTo ignored) as UTF-8. |

