# TsgcReportImageExport

namespace: esegece.sgcReports
assembly: esegece.sgcReports
host: none (model, shared by every host)
delphi: TsgcReportImageExport (unit sgcReports_Export_Image)

Add `using esegece.sgcReports;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcReports_Export_Image

Exports one PNG image per page, at a chosen DPI, through the sgcPDF raster renderer, on every platform. `TComponent` based.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `uint BackgroundColor { get; set; }` | `uint` | Fill color before rendering; sgcReportColorNone means white. |
| `int DPI { get; set; }` | `int` | Pixels per inch of the images. |
| `TsgcReportFontManager FontManager { get; set; }` | [TsgcReportFontManager](../types/TsgcReportFontManager.md) | Not published (public). Resolves faces for items without an explicit face. |
| `Component Owner { get; }` | `Component` | |
| `int PageFrom { get; set; }` | `int` | 1-based page range for SaveToFiles; 0 means the first / last page. |
| `int PageTo { get; set; }` | `int` | 1-based page range for SaveToFiles; 0 means the first / last page. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void ClearCache()` | `void` | Discards the cached PDF used internally to rasterize; the next export regenerates it. |
| `int PageCount(TsgcReportPreparedPages aPages)` | `int` | Number of pages SaveToFiles would write, PageFrom / PageTo applied. |
| `void SaveToFiles(TsgcReportPreparedPages aPages, string aFileNamePattern)` | `void` | Writes one PNG file per page of the range; aFileNamePattern contains %d, replaced by the 1-based page number. |
| `void SaveToStream(TsgcReportPreparedPages aPages, int aPageIndex, Stream aStream)` | `void` | Writes one page (0-based, PageFrom / PageTo ignored) as PNG. |

