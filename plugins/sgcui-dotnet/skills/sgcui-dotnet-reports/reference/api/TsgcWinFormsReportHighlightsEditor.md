# TsgcWinFormsReportHighlightsEditor

namespace: esegece.sgcReports
assembly: esegece.sgcReports.WinForms
host: WinForms

Add `using esegece.sgcReports;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `Button AddButton { get; }` | `Button` |
| `Button ConditionButton { get; }` | `Button` |
| `TextBox ConditionEdit { get; }` | `TextBox` |
| `Button DeleteButton { get; }` | `Button` |
| `Button DownButton { get; }` | `Button` |
| `int ItemIndex { get; set; }` | `int` |
| `ListView List { get; }` | `ListView` |
| `Label Status { get; }` | `Label` |
| `ComboBox StyleCombo { get; }` | `ComboBox` |
| `Button UpButton { get; }` | `Button` |

## Methods

| Method | Returns |
| --- | --- |
| `bool Check()` | `bool` |
| `bool CloseQuery(bool aOk)` | `bool` |
| `void LoadHighlights(List<string> aConditions, List<string> aStyleNames, List<string> aStyles)` | `void` |
| `void SaveHighlights(List<string> aConditions, List<string> aStyleNames)` | `void` |

