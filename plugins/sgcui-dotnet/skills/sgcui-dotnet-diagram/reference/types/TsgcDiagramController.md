# TsgcDiagramController

namespace: esegece.sgcDiagram
assembly: esegece.sgcDiagram

## Overview

TsgcDiagramController (unit sgcDiagram_Controller) is the framework neutral editing engine of the views: it turns pointer, keyboard, wheel and drag and drop input into changes of the document, keeps the zoom and scroll position, and paints through a TsgcDiagramPainter. Each view creates one and exposes it as its Controller property. Positions are in device pixels; the controller works in world units inside.

## Properties

| Property | Type |
| --- | --- |
| `bool AlignToPrimary { get; set; }` | `bool` |
| `TsgcDiagramRect BandRect { get; }` | [TsgcDiagramRect](TsgcDiagramRect.md) |
| `TsgcDiagramNode ConnectTarget { get; }` | [TsgcDiagramNode](TsgcDiagramNode.md) |
| `TsgcDiagramCursor Cursor { get; }` | [TsgcDiagramCursor](TsgcDiagramCursor.md) |
| `TsgcDiagramDocument Document { get; set; }` | [TsgcDiagramDocument](TsgcDiagramDocument.md) |
| `IList<TsgcDiagramItem> DragConnectors { get; }` | `IList<TsgcDiagramItem>` |
| `double DragRouteBudget { get; }` | `double` |
| `int DragRouteSkips { get; }` | `int` |
| `TsgcDiagramNode DropContainer { get; }` | [TsgcDiagramNode](TsgcDiagramNode.md) |
| `TsgcDiagramNode EditingNode { get; }` | [TsgcDiagramNode](TsgcDiagramNode.md) |
| `TsgcDiagramRect GhostRect { get; }` | [TsgcDiagramRect](TsgcDiagramRect.md) |
| `IsgcDiagramHost Host { get; set; }` | [IsgcDiagramHost](IsgcDiagramHost.md) |
| `TsgcDiagramItem HoverItem { get; }` | [TsgcDiagramItem](TsgcDiagramItem.md) |
| `double MaxZoom { get; set; }` | `double` |
| `double MinZoom { get; set; }` | `double` |
| `double OffsetX { get; set; }` | `double` |
| `double OffsetY { get; set; }` | `double` |
| `TsgcDiagramItemEvent OnConnected { get; set; }` | [TsgcDiagramItemEvent](TsgcDiagramItemEvent.md) |
| `TsgcDiagramConnectingEvent OnConnecting { get; set; }` | [TsgcDiagramConnectingEvent](TsgcDiagramConnectingEvent.md) |
| `TsgcDiagramItemEvent OnHover { get; set; }` | [TsgcDiagramItemEvent](TsgcDiagramItemEvent.md) |
| `TsgcDiagramItemEvent OnItemClick { get; set; }` | [TsgcDiagramItemEvent](TsgcDiagramItemEvent.md) |
| `TsgcDiagramItemEvent OnItemDblClick { get; set; }` | [TsgcDiagramItemEvent](TsgcDiagramItemEvent.md) |
| `TsgcDiagramNodeEvent OnTextEdited { get; set; }` | [TsgcDiagramNodeEvent](TsgcDiagramNodeEvent.md) |
| `TsgcDiagramTextEditingEvent OnTextEditing { get; set; }` | [TsgcDiagramTextEditingEvent](TsgcDiagramTextEditingEvent.md) |
| `TsgcUINotifyEvent OnZoomChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcDiagramPainter Painter { get; }` | [TsgcDiagramPainter](TsgcDiagramPainter.md) |
| `bool PlainDetail { get; set; }` | `bool` |
| `int PlainDetailTextSize { get; set; }` | `int` |
| `bool ReadOnly { get; set; }` | `bool` |
| `double ShapeHeight { get; set; }` | `double` |
| `string ShapeStencilId { get; set; }` | `string` |
| `TsgcDiagramShape ShapeTool { get; set; }` | [TsgcDiagramShape](TsgcDiagramShape.md) |
| `double ShapeWidth { get; set; }` | `double` |
| `bool ShowGrid { get; set; }` | `bool` |
| `TsgcDiagramShowPorts ShowPorts { get; set; }` | [TsgcDiagramShowPorts](TsgcDiagramShowPorts.md) |
| `bool SnapToGrid { get; set; }` | `bool` |
| `bool SnapToGuides { get; set; }` | `bool` |
| `TsgcDiagramState State { get; }` | [TsgcDiagramState](TsgcDiagramState.md) |
| `TsgcDiagramTool Tool { get; set; }` | [TsgcDiagramTool](TsgcDiagramTool.md) |
| `TsgcDiagramViewCache ViewCache { get; }` | [TsgcDiagramViewCache](TsgcDiagramViewCache.md) |
| `double Zoom { get; set; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcDiagramNode AddLane(TsgcDiagramNode aPool, int aIndex)` | [TsgcDiagramNode](TsgcDiagramNode.md) |
| `void AlignSelection(TsgcDiagramAlign aAlign)` | `void` |
| `void ApplyLineStyle(string aName)` | `void` |
| `void BringForward()` | `void` |
| `void BringToFront()` | `void` |
| `void Cancel()` | `void` |
| `void CenterOn(TsgcDiagramPoint aPoint)` | `void` |
| `void CopyToClipboard()` | `void` |
| `void CutToClipboard()` | `void` |
| `void DeleteSelection()` | `void` |
| `TsgcDiagramPoint DiagramToScreen(TsgcDiagramPoint aPoint)` | [TsgcDiagramPoint](TsgcDiagramPoint.md) |
| `void Dispose()` | `void` |
| `void DistributeSelection(bool aHorizontal, bool aBySpacing)` | `void` |
| `void DocumentChanged(TsgcDiagramChanges aChanges, TsgcDiagramRect aDirty, bool aAll)` | `void` |
| `bool DragDrop(double aX, double aY)` | `bool` |
| `bool DragEnter(string aPayload, double aX, double aY)` | `bool` |
| `void DragLeave()` | `void` |
| `void DragOver(double aX, double aY)` | `void` |
| `void Duplicate()` | `void` |
| `bool EditText(TsgcDiagramNode aNode)` | `bool` |
| `void EndTextEdit(bool aCommit)` | `void` |
| `void FlipHorizontal()` | `void` |
| `void FlipVertical()` | `void` |
| `void GroupSelection()` | `void` |
| `int GuideCount()` | `int` |
| `TsgcDiagramGuide Guides(int aIndex)` | [TsgcDiagramGuide](TsgcDiagramGuide.md) |
| `TsgcDiagramHitInfo HitTest(double aX, double aY)` | [TsgcDiagramHitInfo](TsgcDiagramHitInfo.md) |
| `bool KeyDown(int aKey, TsgcDiagramShiftState aShift)` | `bool` |
| `bool KeyPress(char aChar)` | `bool` |
| `bool KeyUp(int aKey, TsgcDiagramShiftState aShift)` | `bool` |
| `void MakeSameSize(bool aWidth, bool aHeight)` | `void` |
| `void MouseDown(TsgcDiagramShiftState aShift, double aX, double aY)` | `void` |
| `void MouseLeave()` | `void` |
| `void MouseMove(TsgcDiagramShiftState aShift, double aX, double aY)` | `void` |
| `void MouseUp(TsgcDiagramShiftState aShift, double aX, double aY)` | `void` |
| `bool MouseWheel(TsgcDiagramShiftState aShift, int aDelta, double aX, double aY)` | `bool` |
| `void Nudge(double aDX, double aDY)` | `void` |
| `void PaintContent(TsgcUICanvas aCanvas)` | `void` |
| `void PaintContent(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void PaintOverlay(TsgcUICanvas aCanvas)` | `void` |
| `void PaintOverlay(TsgcUICanvas aCanvas, double aScale)` | `void` |
| `void PasteFromClipboard()` | `void` |
| `void Redo()` | `void` |
| `bool RemoveLane(TsgcDiagramNode aLane, bool aMoveChildren)` | `bool` |
| `TsgcDiagramPoint ScreenToDiagram(TsgcDiagramPoint aPoint)` | [TsgcDiagramPoint](TsgcDiagramPoint.md) |
| `void ScrollBy(double aDX, double aDY)` | `void` |
| `void SelectAll()` | `void` |
| `void SendBackward()` | `void` |
| `void SendToBack()` | `void` |
| `void Timer()` | `void` |
| `void Undo()` | `void` |
| `void UngroupSelection()` | `void` |
| `TsgcDiagramViewport Viewport()` | [TsgcDiagramViewport](TsgcDiagramViewport.md) |
| `void ZoomAt(double aZoom, double aX, double aY, bool aInteractive)` | `void` |
| `void ZoomToFit()` | `void` |
| `void ZoomToSelection()` | `void` |

