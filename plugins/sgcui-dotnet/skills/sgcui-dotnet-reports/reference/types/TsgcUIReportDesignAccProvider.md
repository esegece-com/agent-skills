# TsgcUIReportDesignAccProvider

namespace: esegece.sgcReports
assembly: esegece.sgcReports

## Properties

| Property | Type |
| --- | --- |
| `TsgcReportDesignController Controller { get; set; }` | [TsgcReportDesignController](TsgcReportDesignController.md) |
| `TsgcUIAccElement Focused { get; }` | [TsgcUIAccElement](TsgcUIAccElement.md) |
| `IsgcUIAccHost Host { get; }` | [IsgcUIAccHost](IsgcUIAccHost.md) |
| `TsgcUIAccElement Root { get; }` | [TsgcUIAccElement](TsgcUIAccElement.md) |
| `int Serial { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void DetachHost()` | `void` |
| `TsgcUIAccElement Element(TsgcUIAccKey aKey)` | [TsgcUIAccElement](TsgcUIAccElement.md) |
| `bool FocusedKey(out TsgcUIAccKey aKey)` | `bool` |
| `TsgcUIAccElement HitTest(TsgcUIAccPoint aPoint)` | [TsgcUIAccElement](TsgcUIAccElement.md) |
| `void Invalidate()` | `void` |
| `TsgcUIAccKey KeyOfBand(TsgcReportBand aBand)` | [TsgcUIAccKey](TsgcUIAccKey.md) |
| `TsgcUIAccKey KeyOfItem(TsgcReportItem aItem)` | [TsgcUIAccKey](TsgcUIAccKey.md) |
| `void Unregister()` | `void` |

