# TsgcReportImageExport

unit: sgcReports_Export_Image

Add `sgcReports_Export_Image` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `FontManager: TsgcReportFontManager` | [TsgcReportFontManager](../types/TsgcReportFontManager.md) | `__property TsgcReportFontManager * FontManager;` |
| `DPI: Integer` | `Integer` | `__property int DPI;` |
| `PageFrom: Integer` | `Integer` | `__property int PageFrom;` |
| `PageTo: Integer` | `Integer` | `__property int PageTo;` |
| `BackgroundColor: TsgcReportColor` | `TsgcReportColor` | `__property TsgcReportColor BackgroundColor;` |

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

