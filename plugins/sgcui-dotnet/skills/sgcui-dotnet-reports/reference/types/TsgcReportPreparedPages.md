# TsgcReportPreparedPages

namespace: esegece.sgcReports
assembly: esegece.sgcReports

## Properties

| Property | Type |
| --- | --- |
| `int AnchorCount { get; }` | `int` |
| `ReadOnlyCollection<TsgcReportPreparedAnchor> Anchors { get; }` | `ReadOnlyCollection<TsgcReportPreparedAnchor>` |
| `int BookmarkCount { get; }` | `int` |
| `ReadOnlyCollection<TsgcReportPreparedBookmark> Bookmarks { get; }` | `ReadOnlyCollection<TsgcReportPreparedBookmark>` |
| `int Count { get; }` | `int` |
| `TsgcReportPreparedPage this[int aIndex] { get; }` | [TsgcReportPreparedPage](TsgcReportPreparedPage.md) |
| `int Revision { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcReportPreparedPage Add(double aWidth, double aHeight)` | [TsgcReportPreparedPage](TsgcReportPreparedPage.md) |
| `TsgcReportPreparedAnchor AddAnchor(string aName)` | [TsgcReportPreparedAnchor](TsgcReportPreparedAnchor.md) |
| `TsgcReportPreparedBookmark AddBookmark(string aTitle, TsgcReportPreparedBookmark aParent)` | [TsgcReportPreparedBookmark](TsgcReportPreparedBookmark.md) |
| `void Clear()` | `void` |
| `string DumpToText()` | `string` |
| `TsgcReportPreparedAnchor FindAnchor(string aName)` | [TsgcReportPreparedAnchor](TsgcReportPreparedAnchor.md) |

