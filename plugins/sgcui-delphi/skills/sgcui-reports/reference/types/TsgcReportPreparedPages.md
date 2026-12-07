# TsgcReportPreparedPages

kind: class
unit: sgcReports_Layout

## Properties

| Delphi | Type |
| --- | --- |
| `Revision: Integer (read-only)` | `Integer` |
| `Count: Integer (read-only)` | `Integer` |
| `Pages[aIndex: Integer]: TsgcReportPreparedPage (read-only)` | [TsgcReportPreparedPage](./TsgcReportPreparedPage.md) |
| `BookmarkCount: Integer (read-only)` | `Integer` |
| `Bookmarks[aIndex: Integer]: TsgcReportPreparedBookmark (read-only)` | [TsgcReportPreparedBookmark](./TsgcReportPreparedBookmark.md) |
| `AnchorCount: Integer (read-only)` | `Integer` |
| `Anchors[aIndex: Integer]: TsgcReportPreparedAnchor (read-only)` | [TsgcReportPreparedAnchor](./TsgcReportPreparedAnchor.md) |

## Methods

```pascal
function Add(aWidth, aHeight: Double): TsgcReportPreparedPage;
procedure Clear;
function DumpToText: string;
function AddBookmark(const aTitle: string; aParent: TsgcReportPreparedBookmark): TsgcReportPreparedBookmark;
function AddAnchor(const aName: string): TsgcReportPreparedAnchor;
function FindAnchor(const aName: string): TsgcReportPreparedAnchor;
```

