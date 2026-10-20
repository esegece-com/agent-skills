# TsgcReportDesignGuides

namespace: esegece.sgcReports
assembly: esegece.sgcReports

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcReportDesignGuide this[int aIndex] { get; }` | `TsgcReportDesignGuide` |

## Methods

| Method | Returns |
| --- | --- |
| `int Add(bool aVertical, double aPosition, string aBandName)` | `int` |
| `void Clear()` | `void` |
| `void Delete(int aIndex)` | `void` |
| `int Find(bool aVertical, string aBandName, double aPosition, double aTolerance)` | `int` |
| `TsgcReportDesignGuide Items(int aIndex)` | `TsgcReportDesignGuide` |
| `void SetPosition(int aIndex, double aPosition)` | `void` |

