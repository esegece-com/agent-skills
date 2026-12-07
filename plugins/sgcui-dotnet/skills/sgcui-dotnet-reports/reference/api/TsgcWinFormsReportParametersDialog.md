# TsgcWinFormsReportParametersDialog

namespace: esegece.sgcReports
assembly: esegece.sgcReports.WinForms
host: WinForms

Add `using esegece.sgcReports;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `Button CancelButton { get; }` | `Button` |
| `Button OKButton { get; }` | `Button` |
| `Label Status { get; }` | `Label` |

## Methods

| Method | Returns |
| --- | --- |
| `bool Check()` | `bool` |
| `int EditorCount()` | `int` |
| `Control Editors(int aIndex)` | `Control` |
| `void LoadParameters(TsgcReportEngine aEngine)` | `void` |
| `void SaveParameters(TsgcReportEngine aEngine)` | `void` |

