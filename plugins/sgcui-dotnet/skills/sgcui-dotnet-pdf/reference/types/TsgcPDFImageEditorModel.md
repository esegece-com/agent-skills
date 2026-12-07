# TsgcPDFImageEditorModel

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF

## Properties

| Property | Type |
| --- | --- |
| `TsgcPDFImageAnnotations Annotations { get; }` | [TsgcPDFImageAnnotations](TsgcPDFImageAnnotations.md) |
| `bool CanRedo { get; }` | `bool` |
| `bool CanUndo { get; }` | `bool` |
| `double ContentHeight { get; }` | `double` |
| `double ContentWidth { get; }` | `double` |
| `bool CropActive { get; }` | `bool` |
| `uint CropFrameColor { get; set; }` | `uint` |
| `TsgcPDFImageRect CropPending { get; set; }` | [TsgcPDFImageRect](TsgcPDFImageRect.md) |
| `TsgcPDFImageRect CropRect { get; set; }` | [TsgcPDFImageRect](TsgcPDFImageRect.md) |
| `uint CropShadeColor { get; set; }` | `uint` |
| `bool Dragging { get; }` | `bool` |
| `bool Editing { get; }` | `bool` |
| `TsgcPDFImageAnnotation EditingAnnotation { get; }` | [TsgcPDFImageAnnotation](TsgcPDFImageAnnotation.md) |
| `uint FillColor { get; set; }` | `uint` |
| `bool FlipHorizontal { get; set; }` | `bool` |
| `bool FlipVertical { get; set; }` | `bool` |
| `string FontName { get; set; }` | `string` |
| `double FontSize { get; set; }` | `double` |
| `uint HandleFillColor { get; set; }` | `uint` |
| `double HandleSize { get; set; }` | `double` |
| `bool HasCrop { get; }` | `bool` |
| `double HitTolerance { get; set; }` | `double` |
| `int ImageHeight { get; }` | `int` |
| `int ImageWidth { get; }` | `int` |
| `bool Modified { get; set; }` | `bool` |
| `TsgcPDFImageAnnotationEvent OnAnnotationAdded { get; set; }` | [TsgcPDFImageAnnotationEvent](TsgcPDFImageAnnotationEvent.md) |
| `TNotifyEvent OnChange { get; set; }` | [TNotifyEvent](TNotifyEvent.md) |
| `TsgcPDFImageEditTextEvent OnEditText { get; set; }` | [TsgcPDFImageEditTextEvent](TsgcPDFImageEditTextEvent.md) |
| `TNotifyEvent OnInvalidate { get; set; }` | [TNotifyEvent](TNotifyEvent.md) |
| `TNotifyEvent OnSelectionChange { get; set; }` | [TNotifyEvent](TNotifyEvent.md) |
| `TNotifyEvent OnToolChange { get; set; }` | [TNotifyEvent](TNotifyEvent.md) |
| `TNotifyEvent OnViewChange { get; set; }` | [TNotifyEvent](TNotifyEvent.md) |
| `TNotifyEvent OnZoomChange { get; set; }` | [TNotifyEvent](TNotifyEvent.md) |
| `int OutputHeight { get; }` | `int` |
| `int OutputWidth { get; }` | `int` |
| `uint PenColor { get; set; }` | `uint` |
| `double PenWidth { get; set; }` | `double` |
| `bool ReadOnly { get; set; }` | `bool` |
| `int Rotation { get; set; }` | `int` |
| `double ScrollMaxX { get; }` | `double` |
| `double ScrollMaxY { get; }` | `double` |
| `double ScrollX { get; set; }` | `double` |
| `double ScrollY { get; set; }` | `double` |
| `TsgcPDFImageAnnotation SelectedAnnotation { get; }` | [TsgcPDFImageAnnotation](TsgcPDFImageAnnotation.md) |
| `int SelectedCount { get; }` | `int` |
| `uint SelectionFrameColor { get; set; }` | `uint` |
| `bool SpacePan { get; set; }` | `bool` |
| `TsgcPDFImageTool Tool { get; set; }` | [TsgcPDFImageTool](TsgcPDFImageTool.md) |
| `int UndoLimit { get; set; }` | `int` |
| `double ViewHeight { get; set; }` | `double` |
| `double ViewOffsetX { get; }` | `double` |
| `double ViewOffsetY { get; }` | `double` |
| `double ViewWidth { get; set; }` | `double` |
| `double Zoom { get; set; }` | `double` |
| `TsgcPDFImageZoomMode ZoomMode { get; set; }` | [TsgcPDFImageZoomMode](TsgcPDFImageZoomMode.md) |

## Methods

| Method | Returns |
| --- | --- |
| `bool ApplyCrop()` | `bool` |
| `void BringToFront()` | `void` |
| `void CancelAction()` | `void` |
| `void CancelCrop()` | `void` |
| `void CancelText()` | `void` |
| `void ClampScroll()` | `void` |
| `void ClearSelection()` | `void` |
| `void ClearUndo()` | `void` |
| `void CommitText(string AText)` | `void` |
| `TsgcPDFImageHandle CropHandleAtView(double AViewX, double AViewY)` | [TsgcPDFImageHandle](TsgcPDFImageHandle.md) |
| `void DblClick(double AViewX, double AViewY)` | `void` |
| `void DeleteSelected()` | `void` |
| `TsgcPDFPage ExportToPDF(TsgcPDFDocument ADocument, byte[] AImageData)` | [TsgcPDFPage](TsgcPDFPage.md) |
| `TsgcPDFPage ExportToPDF(TsgcPDFDocument ADocument, byte[] AImageData, double APageWidth, double APageHeight)` | [TsgcPDFPage](TsgcPDFPage.md) |
| `TsgcPDFPage ExportToPDF(TsgcPDFDocument ADocument, byte[] AImageData, double APageWidth, double APageHeight, double AMargin)` | [TsgcPDFPage](TsgcPDFPage.md) |
| `void FlipH()` | `void` |
| `void FlipV()` | `void` |
| `TsgcPDFImageDrawList GetDrawList()` | [TsgcPDFImageDrawList](TsgcPDFImageDrawList.md) |
| `TsgcPDFMatrix GetImageToViewMatrix()` | [TsgcPDFMatrix](TsgcPDFMatrix.md) |
| `TsgcPDFMatrix GetOutputToViewMatrix()` | [TsgcPDFMatrix](TsgcPDFMatrix.md) |
| `TsgcPDFMatrix GetSourceToOutputMatrix()` | [TsgcPDFMatrix](TsgcPDFMatrix.md) |
| `TsgcPDFImageHandle HandleAtView(double AViewX, double AViewY)` | [TsgcPDFImageHandle](TsgcPDFImageHandle.md) |
| `int HitTestView(double AViewX, double AViewY)` | `int` |
| `TsgcPDFImagePoint ImageToView(double AX, double AY)` | [TsgcPDFImagePoint](TsgcPDFImagePoint.md) |
| `void LoadEditsFromJSON(Stream AStream)` | `void` |
| `void LoadEditsFromString(string AJSON)` | `void` |
| `void ModifyAnnotation(int AIndex, TsgcPDFImageAnnotation AValue)` | `void` |
| `void MouseDown(double AViewX, double AViewY, TsgcPDFImageShiftState AShift)` | `void` |
| `void MouseMove(double AViewX, double AViewY, TsgcPDFImageShiftState AShift)` | `void` |
| `void MouseUp(double AViewX, double AViewY, TsgcPDFImageShiftState AShift)` | `void` |
| `TsgcPDFImageAnnotation NewAnnotation(TsgcPDFImageAnnotationKind AKind)` | [TsgcPDFImageAnnotation](TsgcPDFImageAnnotation.md) |
| `void NudgeSelection(double ADX, double ADY)` | `void` |
| `TsgcPDFImagePoint OutputToSource(double AX, double AY)` | [TsgcPDFImagePoint](TsgcPDFImagePoint.md) |
| `TsgcPDFImagePoint OutputToView(double AX, double AY)` | [TsgcPDFImagePoint](TsgcPDFImagePoint.md) |
| `void Redo()` | `void` |
| `void ResetEdits()` | `void` |
| `void RotateLeft()` | `void` |
| `void RotateRight()` | `void` |
| `void SaveEditsToJSON(Stream AStream)` | `void` |
| `string SaveEditsToString()` | `string` |
| `void ScrollBy(double ADX, double ADY)` | `void` |
| `void Select(int AIndex, bool AAdd)` | `void` |
| `void SelectAll()` | `void` |
| `void SendToBack()` | `void` |
| `void SetImageSize(int AWidth, int AHeight, bool AResetEdits)` | `void` |
| `void SetSelectionColor(uint AColor)` | `void` |
| `void SetSelectionFillColor(uint AColor)` | `void` |
| `void SetSelectionFont(string AFontName, double AFontSize)` | `void` |
| `void SetSelectionWidth(double AWidth)` | `void` |
| `void SetViewSize(double AWidth, double AHeight)` | `void` |
| `TsgcPDFImagePoint SourceToOutput(double AX, double AY)` | [TsgcPDFImagePoint](TsgcPDFImagePoint.md) |
| `void Undo()` | `void` |
| `TsgcPDFImagePoint ViewToImage(double AX, double AY)` | [TsgcPDFImagePoint](TsgcPDFImagePoint.md) |
| `TsgcPDFImagePoint ViewToOutput(double AX, double AY)` | [TsgcPDFImagePoint](TsgcPDFImagePoint.md) |
| `void ZoomAt(double AFactor, double AViewX, double AViewY)` | `void` |
| `void ZoomIn()` | `void` |
| `void ZoomOut()` | `void` |

