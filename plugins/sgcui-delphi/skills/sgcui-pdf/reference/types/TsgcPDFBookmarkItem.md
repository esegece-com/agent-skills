# TsgcPDFBookmarkItem

kind: class
unit: sgcPDF_Bookmarks

## Properties

| Delphi | Type |
| --- | --- |
| `Title: TsgcPDFWideString` | `TsgcPDFWideString` |
| `PageIndex: Integer` | `Integer` |
| `Top: Double` | `Double` |
| `Left: Double` | `Double` |
| `Zoom: Double` | `Double` |
| `ColorR: Double` | `Double` |
| `ColorG: Double` | `Double` |
| `ColorB: Double` | `Double` |
| `Bold: Boolean` | `Boolean` |
| `Italic: Boolean` | `Boolean` |
| `Open: Boolean` | `Boolean` |
| `Parent: TsgcPDFBookmarkItem (read-only)` | [TsgcPDFBookmarkItem](./TsgcPDFBookmarkItem.md) |

## Methods

```pascal
function AddChild(const ATitle: TsgcPDFWideString; APageIndex: Integer) : TsgcPDFBookmarkItem;
function GetChild(AIndex: Integer): TsgcPDFBookmarkItem;
function ChildCount: Integer;
function TotalCount: Integer;
```

