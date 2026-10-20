# TsgcWinFormsReportDesigner

namespace: esegece.sgcReports
assembly: esegece.sgcReports.WinForms
host: WinForms
delphi: TsgcVCLReportDesigner, TsgcFMXReportDesigner (unit sgcReports_Designer_VCL)

Add `using esegece.sgcReports;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcReportDesignController Controller { get; }` | [TsgcReportDesignController](../types/TsgcReportDesignController.md) |
| `TreeView DataTree { get; }` | `TreeView` |
| `TsgcReportDesignDocument Document { get; }` | [TsgcReportDesignDocument](../types/TsgcReportDesignDocument.md) |
| `TsgcReportEngine Engine { get; set; }` | `TsgcReportEngine` |
| `string FileName { get; set; }` | `string` |
| `TsgcReportDesignInspector Inspector { get; }` | [TsgcReportDesignInspector](../types/TsgcReportDesignInspector.md) |
| `bool Modified { get; set; }` | `bool` |
| `TsgcReportDesignOutline Outline { get; }` | [TsgcReportDesignOutline](../types/TsgcReportDesignOutline.md) |
| `TreeView OutlineTree { get; }` | `TreeView` |
| `TsgcReportDesignPalette Palette { get; }` | [TsgcReportDesignPalette](../types/TsgcReportDesignPalette.md) |
| `TsgcReportPreviewVCL Preview { get; }` | `TsgcReportPreviewVCL` |
| `bool PreviewActive { get; }` | `bool` |
| `TsgcReportDesignRenderer Renderer { get; }` | [TsgcReportDesignRenderer](../types/TsgcReportDesignRenderer.md) |
| `TsgcReport Report { get; set; }` | `TsgcReport` |
| `TsgcReportDesignRulerModel Ruler { get; }` | [TsgcReportDesignRulerModel](../types/TsgcReportDesignRulerModel.md) |
| `bool Saved { get; set; }` | `bool` |
| `TsgcWinFormsReportDesignSurface Surface { get; }` | `TsgcWinFormsReportDesignSurface` |
| `TreeView ToolboxTree { get; }` | `TreeView` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddDataSource(TsgcReportDataSource aSource)` | `void` |
| `void DoCommand(int aCommand)` | `void` |
| `TsgcReportItem DropPayload(string aPayload, double aX, double aY)` | [TsgcReportItem](../types/TsgcReportItem.md) |
| `Control FindEditor(string aPath)` | `Control` |
| `void LoadFromFile(string aFileName)` | `void` |
| `void NewReport()` | `void` |
| `bool Redo()` | `bool` |
| `void RefreshDataSources()` | `void` |
| `void RefreshPanels()` | `void` |
| `void RemoveDataSource(TsgcReportDataSource aSource)` | `void` |
| `void SaveToFile(string aFileName)` | `void` |
| `void ShowDesign()` | `void` |
| `void ShowPreview()` | `void` |
| `bool Undo()` | `bool` |
| `void ZoomIn()` | `void` |
| `void ZoomOut()` | `void` |

