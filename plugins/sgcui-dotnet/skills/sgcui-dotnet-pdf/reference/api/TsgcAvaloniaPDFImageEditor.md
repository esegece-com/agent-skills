# TsgcAvaloniaPDFImageEditor

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF.Avalonia
host: Avalonia
delphi: TsgcPDFImageEditorFMX (unit sgcPDF_ImageEditor_FMX)

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**TsgcAvaloniaPDFImageEditor** is an Avalonia image viewer and editor (namespace esegece.sgcPDF) in the **esegece.sgcPDF.Avalonia** NuGet package, for Windows, Linux and macOS. It is the counterpart of the Windows Forms TsgcPDFImageEditor and hosts the same TsgcPDFImageEditorModel, so the tools, zoom and pan, rotate, flip and crop, the annotations, undo and redo, the keyboard shortcuts, the PDF export and the edits JSON are the ones described in TsgcPDFImageEditor.

The view coordinates of the model are device independent pixels. LoadFromFile and LoadFromStream read PNG, JPEG, BMP and GIF (the first frame) with the Skia decoders of Avalonia. PNG and BMP are saved with the sgcPDF encoders, JPEG with the Skia encoder of the Avalonia rendering backend.

### Differences from the WinForms Control

- Tool, ZoomMode, Zoom, PenColor, PenWidth, FillColor, TextFontFamily, TextFontSize, ReadOnly, ShowCheckerboard, Background and UseUITheme are styled properties (field `XxxProperty`). Tool, ZoomMode and Zoom bind two way by default.
- Colours are Avalonia.Media.Color values. A transparent FillColor (the default) is no fill.
- The font of new texts is TextFontFamily (default Arial) and TextFontSize in points (default 14).
- The colour around the image is Background, an IBrush, as in TsgcAvaloniaPDFViewer. The scroll bars are two ScrollBar children.
- Image is an Avalonia.Media.Imaging.Bitmap, LoadFromImage copies one, and GetResultBitmap returns one.
- The inline editor of the text tool is a TextBox child of the control, so it takes the focus and the theme of the window. EditingText tells whether it is open.

The methods (LoadFromFile, LoadFromStream, LoadFromImage, Clear, RotateLeft, RotateRight, FlipH, FlipV, ResetEdits, DeleteSelected, SelectAll, ApplyCrop, CancelCrop, ZoomIn, ZoomOut, Undo, Redo, CanUndo, CanRedo, GetResultBitmap, SaveToStream, SaveToFile, ExportToPDF, SaveEditsToFile, LoadEditsFromFile), Model, Modified and the event properties (OnChange, OnZoomChange, OnToolChange, OnSelectionChange, OnAnnotationAdded) are the ones of the WinForms control, so the C# code of TsgcPDFImageEditor applies with the Avalonia colour and font types.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaPDFImageEditor x:Name="AvaloniaPDFImageEditor1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `BackgroundProperty` | `IBrush` | `TsgcAvaloniaPDFImageEditor` |
| `FillColorProperty` | `Color` | `TsgcAvaloniaPDFImageEditor` |
| `PenColorProperty` | `Color` | `TsgcAvaloniaPDFImageEditor` |
| `PenWidthProperty` | `int` | `TsgcAvaloniaPDFImageEditor` |
| `ReadOnlyProperty` | `bool` | `TsgcAvaloniaPDFImageEditor` |
| `ShowCheckerboardProperty` | `bool` | `TsgcAvaloniaPDFImageEditor` |
| `TextFontFamilyProperty` | `FontFamily` | `TsgcAvaloniaPDFImageEditor` |
| `TextFontSizeProperty` | `double` | `TsgcAvaloniaPDFImageEditor` |
| `ToolProperty` | `TsgcPDFImageTool` | `TsgcAvaloniaPDFImageEditor` |
| `UseUIThemeProperty` | `bool` | `TsgcAvaloniaPDFImageEditor` |
| `ZoomModeProperty` | `TsgcPDFImageZoomMode` | `TsgcAvaloniaPDFImageEditor` |
| `ZoomProperty` | `double` | `TsgcAvaloniaPDFImageEditor` |

## Properties

| Property | Type |
| --- | --- |
| `IBrush Background { get; set; }` | `IBrush` |
| `bool EditingText { get; }` | `bool` |
| `Color FillColor { get; set; }` | `Color` |
| `Bitmap Image { get; }` | `Bitmap` |
| `TsgcPDFImageEditorModel Model { get; }` | [TsgcPDFImageEditorModel](../types/TsgcPDFImageEditorModel.md) |
| `bool Modified { get; }` | `bool` |
| `TsgcPDFImageAnnotationEvent OnAnnotationAdded { get; set; }` | [TsgcPDFImageAnnotationEvent](../types/TsgcPDFImageAnnotationEvent.md) |
| `TNotifyEvent OnChange { get; set; }` | [TNotifyEvent](../types/TNotifyEvent.md) |
| `TNotifyEvent OnSelectionChange { get; set; }` | [TNotifyEvent](../types/TNotifyEvent.md) |
| `TNotifyEvent OnToolChange { get; set; }` | [TNotifyEvent](../types/TNotifyEvent.md) |
| `TNotifyEvent OnZoomChange { get; set; }` | [TNotifyEvent](../types/TNotifyEvent.md) |
| `Color PenColor { get; set; }` | `Color` |
| `int PenWidth { get; set; }` | `int` |
| `bool ReadOnly { get; set; }` | `bool` |
| `bool ShowCheckerboard { get; set; }` | `bool` |
| `TextBox TextEditor { get; }` | `TextBox` |
| `FontFamily TextFontFamily { get; set; }` | `FontFamily` |
| `double TextFontSize { get; set; }` | `double` |
| `TsgcPDFImageTool Tool { get; set; }` | [TsgcPDFImageTool](../types/TsgcPDFImageTool.md) |
| `bool UseUITheme { get; set; }` | `bool` |
| `double Zoom { get; set; }` | `double` |
| `TsgcPDFImageZoomMode ZoomMode { get; set; }` | [TsgcPDFImageZoomMode](../types/TsgcPDFImageZoomMode.md) |

## Methods

| Method | Returns |
| --- | --- |
| `bool ApplyCrop()` | `bool` |
| `bool CanRedo()` | `bool` |
| `bool CanUndo()` | `bool` |
| `void CancelCrop()` | `void` |
| `void CancelTextEdit()` | `void` |
| `void Clear()` | `void` |
| `void CommitTextEdit()` | `void` |
| `void DeleteSelected()` | `void` |
| `TsgcPDFPage ExportToPDF(TsgcPDFDocument ADocument)` | [TsgcPDFPage](../types/TsgcPDFPage.md) |
| `void ExportToPDF(string AFileName)` | `void` |
| `void FlipH()` | `void` |
| `void FlipV()` | `void` |
| `Bitmap GetResultBitmap()` | `Bitmap` |
| `void LoadEditsFromFile(string AFileName)` | `void` |
| `void LoadFromFile(string AFileName)` | `void` |
| `void LoadFromImage(Bitmap AImage)` | `void` |
| `void LoadFromStream(Stream AStream)` | `void` |
| `void Redo()` | `void` |
| `void Render(DrawingContext context)` | `void` |
| `void ResetEdits()` | `void` |
| `void RotateLeft()` | `void` |
| `void RotateRight()` | `void` |
| `void SaveEditsToFile(string AFileName)` | `void` |
| `void SaveToFile(string AFileName)` | `void` |
| `void SaveToStream(Stream AStream, TsgcPDFImageFormat AFormat)` | `void` |
| `void SelectAll()` | `void` |
| `void Undo()` | `void` |
| `void ZoomIn()` | `void` |
| `void ZoomOut()` | `void` |

