# TsgcAvaloniaReportDesigner

namespace: esegece.sgcReports
assembly: esegece.sgcReports.Avalonia
host: Avalonia
delphi: TsgcVCLReportDesigner, TsgcFMXReportDesigner (unit sgcReports_Designer_VCL)

Add `using esegece.sgcReports;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="using:esegece.sgcReports"

<sgc:TsgcAvaloniaReportDesigner x:Name="AvaloniaReportDesigner1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Properties

| Property | Type |
| --- | --- |
| `string ClipboardText { get; set; }` | `string` |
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
| `TsgcAvaloniaReportPreview Preview { get; }` | `TsgcAvaloniaReportPreview` |
| `bool PreviewActive { get; }` | `bool` |
| `string PreviewError { get; }` | `string` |
| `TsgcReportDesignRenderer Renderer { get; }` | [TsgcReportDesignRenderer](../types/TsgcReportDesignRenderer.md) |
| `TsgcReport Report { get; set; }` | `TsgcReport` |
| `TsgcReportDesignRulerModel Ruler { get; }` | [TsgcReportDesignRulerModel](../types/TsgcReportDesignRulerModel.md) |
| `bool Saved { get; set; }` | `bool` |
| `TsgcAvaloniaReportDesignSurface Surface { get; }` | `TsgcAvaloniaReportDesignSurface` |
| `TreeView ToolboxTree { get; }` | `TreeView` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddDataSource(TsgcReportDataSource aSource)` | `void` |
| `bool CommitProperty(string aPath, string aValue)` | `bool` |
| `void Dispose()` | `void` |
| `void DoCommand(int aCommand)` | `void` |
| `TsgcReportItem DropPayload(string aPayload, double aX, double aY)` | [TsgcReportItem](../types/TsgcReportItem.md) |
| `Control FindEditor(string aPath)` | `Control` |
| `void LoadFromFile(string aFileName)` | `void` |
| `void NewReport()` | `void` |
| `Task<bool> OpenWithDialog()` | `Task<bool>` |
| `bool Redo()` | `bool` |
| `void RefreshDataSources()` | `void` |
| `void RefreshPanels()` | `void` |
| `void RemoveDataSource(TsgcReportDataSource aSource)` | `void` |
| `void SaveToFile(string aFileName)` | `void` |
| `Task<bool> SaveWithDialog()` | `Task<bool>` |
| `void ShowDesign()` | `void` |
| `void ShowPreview()` | `void` |
| `bool Undo()` | `bool` |
| `void ZoomIn()` | `void` |
| `void ZoomOut()` | `void` |

