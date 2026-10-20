# TsgcReportDesignController

namespace: esegece.sgcReports
assembly: esegece.sgcReports

## Properties

| Property | Type |
| --- | --- |
| `string ActiveBandName { get; set; }` | `string` |
| `TsgcReportDesignDocument Document { get; }` | [TsgcReportDesignDocument](TsgcReportDesignDocument.md) |
| `TsgcReportDesignDragKind DragKind { get; }` | [TsgcReportDesignDragKind](TsgcReportDesignDragKind.md) |
| `bool Dragging { get; }` | `bool` |
| `IsgcReportDesignHost Host { get; set; }` | [IsgcReportDesignHost](IsgcReportDesignHost.md) |
| `TsgcReportBand LastKeyBand { get; }` | [TsgcReportBand](TsgcReportBand.md) |
| `TsgcReportDesignKeyCommand LastKeyCommand { get; }` | [TsgcReportDesignKeyCommand](TsgcReportDesignKeyCommand.md) |
| `double MinItemSize { get; set; }` | `double` |
| `TsgcReportDesignItemEvent OnEditItem { get; set; }` | [TsgcReportDesignItemEvent](TsgcReportDesignItemEvent.md) |
| `TsgcReportDesignGetTextEvent OnGetClipboardText { get; set; }` | [TsgcReportDesignGetTextEvent](TsgcReportDesignGetTextEvent.md) |
| `TsgcReportDesignSetTextEvent OnSetClipboardText { get; set; }` | [TsgcReportDesignSetTextEvent](TsgcReportDesignSetTextEvent.md) |
| `TsgcReportDesignRenderer Renderer { get; }` | [TsgcReportDesignRenderer](TsgcReportDesignRenderer.md) |
| `TsgcUIRect RubberBandRect { get; }` | [TsgcUIRect](TsgcUIRect.md) |
| `TsgcReportDesignRulerModel Ruler { get; }` | [TsgcReportDesignRulerModel](TsgcReportDesignRulerModel.md) |
| `bool SnapToBand { get; set; }` | `bool` |
| `bool SnapToGrid { get; set; }` | `bool` |
| `bool SnapToGuides { get; set; }` | `bool` |
| `bool SnapToItems { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void CancelDrag()` | `void` |
| `void Close()` | `void` |
| `void CopySelection()` | `void` |
| `void CutSelection()` | `void` |
| `void DblClick(double aX, double aY)` | `void` |
| `void DragLeave()` | `void` |
| `bool DragOver(TsgcReportBand aBand, double aX, double aY)` | `bool` |
| `TsgcReportItem DropField(string aSourceName, string aFieldName, TsgcReportBand aBand, double aX, double aY)` | [TsgcReportItem](TsgcReportItem.md) |
| `TsgcReportItem DropKind(TsgcReportItemKind aKind, TsgcReportBand aBand, double aX, double aY, string aPayload)` | [TsgcReportItem](TsgcReportItem.md) |
| `TsgcReportItem DropPayload(string aPayload, TsgcReportBand aBand, double aX, double aY)` | [TsgcReportItem](TsgcReportItem.md) |
| `bool KeyDown(TsgcReportDesignKey aKey, TsgcReportDesignShiftState aShift, bool aRightToLeft)` | `bool` |
| `void MouseDown(double aX, double aY, TsgcReportDesignMouseButton aButton, TsgcReportDesignShiftState aShift)` | `void` |
| `void MouseMove(double aX, double aY, TsgcReportDesignShiftState aShift)` | `void` |
| `void MouseUp(double aX, double aY, TsgcReportDesignMouseButton aButton, TsgcReportDesignShiftState aShift)` | `void` |
| `bool MouseWheel(double aX, double aY, int aDelta, TsgcReportDesignShiftState aShift)` | `bool` |
| `void PaintOverlay(TsgcUICanvas aCanvas)` | `void` |
| `bool Paste()` | `bool` |
| `void SelectAll()` | `void` |

