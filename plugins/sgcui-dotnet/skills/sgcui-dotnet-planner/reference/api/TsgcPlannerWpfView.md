# TsgcPlannerWpfView

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner.Wpf
host: Wpf

Add `using esegece.sgcPlanner;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcPlannerWpfView x:Name="PlannerWpfView1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Dependency properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `DependenciesSourceProperty` | `IEnumerable` | `TsgcPlannerWpfView` |
| `ItemsSourceProperty` | `IEnumerable` | `TsgcPlannerWpfView` |
| `ItemsWriteBackProperty` | `bool` | `TsgcPlannerWpfView` |
| `ResourcesSourceProperty` | `IEnumerable` | `TsgcPlannerWpfView` |
| `SelectedItemProperty` | `object` | `TsgcPlannerWpfView` |

## Properties

| Property | Type |
| --- | --- |
| `TsgcUIAIProvider AIProvider { get; set; }` | [TsgcUIAIProvider](../types/TsgcUIAIProvider.md) |
| `bool ClockRunning { get; }` | `bool` |
| `TsgcPlannerViewColors Colors { get; set; }` | [TsgcPlannerViewColors](../types/TsgcPlannerViewColors.md) |
| `TsgcPlannerCursor CursorKind { get; }` | [TsgcPlannerCursor](../types/TsgcPlannerCursor.md) |
| `TsgcPlannerData Data { get; set; }` | `TsgcPlannerData` |
| `IEnumerable DependenciesSource { get; set; }` | `IEnumerable` |
| `TsgcPlannerSourceDependencyFields DependencyFields { get; set; }` | [TsgcPlannerSourceDependencyFields](../types/TsgcPlannerSourceDependencyFields.md) |
| `TsgcPlannerDragOptions DragOptions { get; set; }` | [TsgcPlannerDragOptions](../types/TsgcPlannerDragOptions.md) |
| `TextBox Editor { get; }` | `TextBox` |
| `uint FrameCount { get; }` | `uint` |
| `bool InplaceEdit { get; set; }` | `bool` |
| `TsgcPlannerSourceItemFields ItemFields { get; set; }` | [TsgcPlannerSourceItemFields](../types/TsgcPlannerSourceItemFields.md) |
| `TsgcPlannerSource_Items ItemsBinding { get; }` | [TsgcPlannerSource_Items](../types/TsgcPlannerSource_Items.md) |
| `IEnumerable ItemsSource { get; set; }` | `IEnumerable` |
| `bool ItemsWriteBack { get; set; }` | `bool` |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcPlannerItemBeginEditEvent OnBeginEdit { get; set; }` | [TsgcPlannerItemBeginEditEvent](../types/TsgcPlannerItemBeginEditEvent.md) |
| `TsgcPlannerItemEndEditEvent OnEndEdit { get; set; }` | [TsgcPlannerItemEndEditEvent](../types/TsgcPlannerItemEndEditEvent.md) |
| `TsgcPlannerItemEvent OnItemClick { get; set; }` | [TsgcPlannerItemEvent](../types/TsgcPlannerItemEvent.md) |
| `TsgcPlannerItemEvent OnItemDblClick { get; set; }` | [TsgcPlannerItemEvent](../types/TsgcPlannerItemEvent.md) |
| `TsgcPlannerItemAcceptEvent OnItemDelete { get; set; }` | [TsgcPlannerItemAcceptEvent](../types/TsgcPlannerItemAcceptEvent.md) |
| `TsgcUINotifyEvent OnSelectionChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcUIPageSettings PrintSettings { get; set; }` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) |
| `bool ReadOnly { get; set; }` | `bool` |
| `TsgcPlannerSourceResourceFields ResourceFields { get; set; }` | [TsgcPlannerSourceResourceFields](../types/TsgcPlannerSourceResourceFields.md) |
| `IEnumerable ResourcesSource { get; set; }` | `IEnumerable` |
| `object SelectedItem { get; set; }` | `object` |
| `bool SmartPasteBusy { get; }` | `bool` |
| `bool SmartPasteCanUndo { get; }` | `bool` |
| `string SmartPasteLastError { get; }` | `string` |
| `bool SmartPasteShortcut { get; set; }` | `bool` |
| `bool SyncSelection { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `TsgcPlannerView View { get; }` | [TsgcPlannerView](../types/TsgcPlannerView.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnSmartPaste` | [TsgcPlannerSmartPasteEvent](../types/TsgcPlannerSmartPasteEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIPageSource CreatePrintSource()` | [TsgcUIPageSource](../types/TsgcUIPageSource.md) |
| `void Dispose()` | `void` |
| `void ExportToPDF(string aFileName)` | `void` |
| `void ExportToPDF(Stream aStream)` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `TsgcPlannerItem ItemAt(double aX, double aY)` | [TsgcPlannerItem](../types/TsgcPlannerItem.md) |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `void Print(bool aShowDialog)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void SaveToPNG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToPNG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` |
| `bool ScrollToItem(string aId)` | `bool` |
| `bool ShowPrintPreview()` | `bool` |
| `bool SmartPaste(string aText, TsgcPlannerSmartPasteTarget aTarget)` | `bool` |
| `Task<bool> SmartPasteAsync(string aText, TsgcPlannerSmartPasteTarget aTarget, CancellationToken aToken)` | `Task<bool>` |
| `void SmartPasteUndo()` | `void` |
| `void UpdateScrollBars()` | `void` |

