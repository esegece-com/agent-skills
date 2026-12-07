# TsgcReportImageExport

unit: sgcReports_Export_Image

Add `sgcReports_Export_Image` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcReports_Export_Image

Exports one PNG image per page, at a chosen DPI, through the sgcPDF raster renderer, on every platform. `TComponent` based.

### Example

```pascal
imgExport.DPI := 150;
imgExport.SaveToFiles(oPages, 'sales_%d.png');
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `FontManager: TsgcReportFontManager` | [TsgcReportFontManager](../types/TsgcReportFontManager.md) | `__property TsgcReportFontManager * FontManager;` | Not published (public). Resolves faces for items without an explicit face. |
| `DPI: Integer` | `Integer` | `__property int DPI;` | Pixels per inch of the images. |
| `PageFrom: Integer` | `Integer` | `__property int PageFrom;` | 1-based page range for SaveToFiles; 0 means the first / last page. |
| `PageTo: Integer` | `Integer` | `__property int PageTo;` | 1-based page range for SaveToFiles; 0 means the first / last page. |
| `BackgroundColor: TsgcReportColor` | `TsgcReportColor` | `__property TsgcReportColor BackgroundColor;` | Fill color before rendering; sgcReportColorNone means white. |

## Methods

Delphi

```pascal
procedure ClearCache;
function PageCount(aPages: TsgcReportPreparedPages): Integer;
procedure SaveToStream(aPages: TsgcReportPreparedPages; aPageIndex: Integer; aStream: TStream);
procedure SaveToFiles(aPages: TsgcReportPreparedPages; const aFileNamePattern: string);
```

C++Builder

```cpp
void __fastcall ClearCache();
int __fastcall PageCount(TsgcReportPreparedPages * aPages);
void __fastcall SaveToStream(TsgcReportPreparedPages * aPages, int aPageIndex, TStream * aStream);
void __fastcall SaveToFiles(TsgcReportPreparedPages * aPages, const UnicodeString aFileNamePattern);
```

| Methods | Description |
| --- | --- |
| `ClearCache` | Discards the cached PDF used internally to rasterize; the next export regenerates it. |
| `PageCount` | Number of pages SaveToFiles would write, PageFrom / PageTo applied. |
| `SaveToStream` | Writes one page (0-based, PageFrom / PageTo ignored) as PNG. |
| `SaveToFiles` | Writes one PNG file per page of the range; aFileNamePattern contains %d, replaced by the 1-based page number. |

## Method details

### ClearCache

Discards the cached PDF used internally to rasterize; the next export regenerates it.

```pascal
procedure ClearCache;
```

```cpp
void __fastcall ClearCache();
```

### PageCount

Number of pages SaveToFiles would write, PageFrom / PageTo applied.

```pascal
function PageCount(aPages: TsgcReportPreparedPages): Integer;
```

```cpp
int __fastcall PageCount(TsgcReportPreparedPages * aPages);
```

**Returns:** Integer

### SaveToStream

Writes one page (0-based, PageFrom / PageTo ignored) as PNG.

```pascal
procedure SaveToStream(aPages: TsgcReportPreparedPages; aPageIndex: Integer; aStream: TStream);
```

```cpp
void __fastcall SaveToStream(TsgcReportPreparedPages * aPages, int aPageIndex, TStream * aStream);
```

### SaveToFiles

Writes one PNG file per page of the range; aFileNamePattern contains %d, replaced by the 1-based page number.

```pascal
procedure SaveToFiles(aPages: TsgcReportPreparedPages; const aFileNamePattern: string);
```

```cpp
void __fastcall SaveToFiles(TsgcReportPreparedPages * aPages, const UnicodeString aFileNamePattern);
```

