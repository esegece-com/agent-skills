# TsgcPDFBookmarks

kind: class
unit: sgcPDF_Bookmarks

## Properties

| Delphi | Type |
| --- | --- |
| `Items[AIndex: Integer]: TsgcPDFBookmarkItem (read-only)` | [TsgcPDFBookmarkItem](./TsgcPDFBookmarkItem.md) |
| `OutlinesObjectNumber: Integer (read-only)` | `Integer` |

## Methods

```pascal
function Add(const ATitle: TsgcPDFWideString; APageIndex: Integer) : TsgcPDFBookmarkItem;
function GetItem(AIndex: Integer): TsgcPDFBookmarkItem;
function Count: Integer;
function TotalCount: Integer;
procedure Clear;
procedure LoadFromParser(AParser: TsgcPDFParser; ACatalog: TsgcPDFDictionary);
function CreatePDFObjects(AWriter: TObject; const APageRefs: array of Integer): TsgcPDFDictionary;
```

