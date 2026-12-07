# TsgcAvaloniaDiagramView

namespace: esegece.sgcDiagram
assembly: esegece.sgcDiagram.Avalonia
host: Avalonia
delphi: TsgcVCLDiagramView, TsgcFMXDiagramView (unit sgcDiagram_VCL)

Add `using esegece.sgcDiagram;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

TsgcVCLDiagramView (unit sgcDiagram_VCL) is the VCL control that shows and edits a diagram. It owns a TsgcDiagramDocument, published as Diagram, and a TsgcDiagramController that handles the mouse, the keyboard and drag and drop.

### Notes

- The view has no scroll bars. The wheel scrolls, Shift and the wheel scroll horizontally, Ctrl and the wheel zoom around the pointer, and the middle button, Space or the dgtPan tool pan, see Editing and Keyboard.
- The text editor is an in place memo: Enter or leaving the memo commits, Esc cancels and Shift+Enter adds a line.
- A drop of a TsgcVCLDiagramPalette item creates the node, or the fragment, at the drop point.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaDiagramView x:Name="AvaloniaDiagramView1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `LinkFromMemberProperty` | `string` | `TsgcAvaloniaDiagramView` |
| `LinkKeyMemberProperty` | `string` | `TsgcAvaloniaDiagramView` |
| `LinkLabelMemberProperty` | `string` | `TsgcAvaloniaDiagramView` |
| `LinkToMemberProperty` | `string` | `TsgcAvaloniaDiagramView` |
| `LinksSourceProperty` | `IEnumerable` | `TsgcAvaloniaDiagramView` |
| `NodeHeightMemberProperty` | `string` | `TsgcAvaloniaDiagramView` |
| `NodeKeyMemberProperty` | `string` | `TsgcAvaloniaDiagramView` |
| `NodeLabelMemberProperty` | `string` | `TsgcAvaloniaDiagramView` |
| `NodeParentMemberProperty` | `string` | `TsgcAvaloniaDiagramView` |
| `NodeWidthMemberProperty` | `string` | `TsgcAvaloniaDiagramView` |
| `NodeXMemberProperty` | `string` | `TsgcAvaloniaDiagramView` |
| `NodeYMemberProperty` | `string` | `TsgcAvaloniaDiagramView` |
| `NodesSourceProperty` | `IEnumerable` | `TsgcAvaloniaDiagramView` |

## Properties

| Property | Type |
| --- | --- |
| `TsgcDiagramController Controller { get; }` | [TsgcDiagramController](../types/TsgcDiagramController.md) |
| `TsgcDiagramDataBinding DataBinding { get; }` | `TsgcDiagramDataBinding` |
| `TsgcDiagramDocument Diagram { get; set; }` | [TsgcDiagramDocument](../types/TsgcDiagramDocument.md) |
| `string DiagramJSON { get; set; }` | `string` |
| `string FontFile { get; set; }` | `string` |
| `uint FrameCount { get; }` | `uint` |
| `string LinkFromMember { get; set; }` | `string` |
| `string LinkKeyMember { get; set; }` | `string` |
| `string LinkLabelMember { get; set; }` | `string` |
| `string LinkToMember { get; set; }` | `string` |
| `IEnumerable LinksSource { get; set; }` | `IEnumerable` |
| `int MaxFPS { get; set; }` | `int` |
| `double MaxZoom { get; set; }` | `double` |
| `double MinZoom { get; set; }` | `double` |
| `TsgcDiagramMindMap MindMap { get; }` | [TsgcDiagramMindMap](../types/TsgcDiagramMindMap.md) |
| `bool MindMapMode { get; set; }` | `bool` |
| `string NodeHeightMember { get; set; }` | `string` |
| `string NodeKeyMember { get; set; }` | `string` |
| `string NodeLabelMember { get; set; }` | `string` |
| `string NodeParentMember { get; set; }` | `string` |
| `string NodeWidthMember { get; set; }` | `string` |
| `string NodeXMember { get; set; }` | `string` |
| `string NodeYMember { get; set; }` | `string` |
| `IEnumerable NodesSource { get; set; }` | `IEnumerable` |
| `TsgcDiagramChangeEvent OnChange { get; set; }` | [TsgcDiagramChangeEvent](../types/TsgcDiagramChangeEvent.md) |
| `TsgcDiagramItemEvent OnConnected { get; set; }` | [TsgcDiagramItemEvent](../types/TsgcDiagramItemEvent.md) |
| `TsgcDiagramConnectingEvent OnConnecting { get; set; }` | [TsgcDiagramConnectingEvent](../types/TsgcDiagramConnectingEvent.md) |
| `TsgcDiagramDrawNodeEvent OnDrawNode { get; set; }` | [TsgcDiagramDrawNodeEvent](../types/TsgcDiagramDrawNodeEvent.md) |
| `TsgcDiagramItemEvent OnHover { get; set; }` | [TsgcDiagramItemEvent](../types/TsgcDiagramItemEvent.md) |
| `TsgcDiagramItemEvent OnItemClick { get; set; }` | [TsgcDiagramItemEvent](../types/TsgcDiagramItemEvent.md) |
| `TsgcDiagramItemEvent OnItemDblClick { get; set; }` | [TsgcDiagramItemEvent](../types/TsgcDiagramItemEvent.md) |
| `TsgcUINotifyEvent OnSelectionChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcDiagramNodeEvent OnTextEdited { get; set; }` | [TsgcDiagramNodeEvent](../types/TsgcDiagramNodeEvent.md) |
| `TsgcDiagramTextEditingEvent OnTextEditing { get; set; }` | [TsgcDiagramTextEditingEvent](../types/TsgcDiagramTextEditingEvent.md) |
| `TsgcUINotifyEvent OnZoomChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `bool PlainDetail { get; set; }` | `bool` |
| `int PlainDetailTextSize { get; set; }` | `int` |
| `TsgcUIPageSettings PrintSettings { get; set; }` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) |
| `bool ReadOnly { get; set; }` | `bool` |
| `TsgcDiagramRulerModel Ruler { get; }` | [TsgcDiagramRulerModel](../types/TsgcDiagramRulerModel.md) |
| `TsgcDiagramRulerUnits RulerUnits { get; set; }` | [TsgcDiagramRulerUnits](../types/TsgcDiagramRulerUnits.md) |
| `TsgcDiagramShape ShapeTool { get; set; }` | [TsgcDiagramShape](../types/TsgcDiagramShape.md) |
| `bool ShowGrid { get; set; }` | `bool` |
| `TsgcDiagramShowPorts ShowPorts { get; set; }` | [TsgcDiagramShowPorts](../types/TsgcDiagramShowPorts.md) |
| `bool ShowRulers { get; set; }` | `bool` |
| `bool SnapToGrid { get; set; }` | `bool` |
| `bool SnapToGuides { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `TsgcDiagramTool Tool { get; set; }` | [TsgcDiagramTool](../types/TsgcDiagramTool.md) |
| `double Zoom { get; set; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcDiagramNode AddPool(double aX, double aY, int aLanes, bool aVertical)` | [TsgcDiagramNode](../types/TsgcDiagramNode.md) |
| `bool AnnounceCommand(TsgcDiagramAccCommand aCommand, int aCount)` | `bool` |
| `void CenterOn(TsgcDiagramPoint aPoint)` | `void` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `void CopyToClipboard()` | `void` |
| `TsgcUIPageSource CreatePrintSource()` | [TsgcUIPageSource](../types/TsgcUIPageSource.md) |
| `void CutToClipboard()` | `void` |
| `void DeleteSelection()` | `void` |
| `void DiagramChanged(TsgcDiagramChanges aChanges, TsgcDiagramRect aDirty, bool aAll)` | `void` |
| `TsgcDiagramPoint DiagramToScreen(TsgcDiagramPoint aPoint)` | [TsgcDiagramPoint](../types/TsgcDiagramPoint.md) |
| `void Dispose()` | `void` |
| `bool EditText(TsgcDiagramNode aNode)` | `bool` |
| `void ExportToPDF(string aFileName)` | `void` |
| `void ExportToPDF(Stream aStream)` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `TsgcDiagramDocument GetDiagramDocument()` | [TsgcDiagramDocument](../types/TsgcDiagramDocument.md) |
| `bool HitTest(Point point)` | `bool` |
| `TsgcDiagramImportResult ImportFromFile(string aFileName, TsgcDiagramImportFormat aFormat)` | [TsgcDiagramImportResult](../types/TsgcDiagramImportResult.md) |
| `TsgcDiagramImportResult ImportFromFile(string aFileName, TsgcDiagramImportFormat aFormat, TsgcDiagramImportOptions aOptions)` | [TsgcDiagramImportResult](../types/TsgcDiagramImportResult.md) |
| `TsgcDiagramImportResult ImportFromStream(Stream aStream, TsgcDiagramImportFormat aFormat)` | [TsgcDiagramImportResult](../types/TsgcDiagramImportResult.md) |
| `TsgcDiagramImportResult ImportFromStream(Stream aStream, TsgcDiagramImportFormat aFormat, TsgcDiagramImportOptions aOptions)` | [TsgcDiagramImportResult](../types/TsgcDiagramImportResult.md) |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `void PasteFromClipboard()` | `void` |
| `void Print(bool aShowDialog)` | `void` |
| `void Redo()` | `void` |
| `void Render(DrawingContext context)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void SaveToPNG(Stream aStream, double aScale)` | `void` |
| `void SaveToPNG(string aFileName, double aScale)` | `void` |
| `void SaveToSVG(Stream aStream, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, double aScale)` | `void` |
| `TsgcDiagramPoint ScreenToDiagram(TsgcDiagramPoint aPoint)` | [TsgcDiagramPoint](../types/TsgcDiagramPoint.md) |
| `bool ShowPrintPreview()` | `bool` |
| `void Undo()` | `void` |
| `void ZoomToFit()` | `void` |
| `void ZoomToSelection()` | `void` |

