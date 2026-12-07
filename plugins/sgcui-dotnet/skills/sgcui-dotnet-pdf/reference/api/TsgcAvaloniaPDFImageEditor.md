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

| Property | Type | Description |
| --- | --- | --- |
| `IBrush Background { get; set; }` | `IBrush` | |
| `bool EditingText { get; }` | `bool` | |
| `Color FillColor { get; set; }` | `Color` | The fill of new rectangles and ellipses, clNone (default) for none. |
| `Bitmap Image { get; }` | `Bitmap` | The loaded image, never changed by the edits. Read only. |
| `TsgcPDFImageEditorModel Model { get; }` | [TsgcPDFImageEditorModel](../types/TsgcPDFImageEditorModel.md) | The edits of the control: CropRect, Rotation, FlipHorizontal, FlipVertical, OutputWidth and OutputHeight (the size of the edited image), Annotations, UndoLimit, and the methods used in this topic. |
| `bool Modified { get; }` | `bool` | An edit changed the image or the annotations. |
| `TsgcPDFImageAnnotationEvent OnAnnotationAdded { get; set; }` | [TsgcPDFImageAnnotationEvent](../types/TsgcPDFImageAnnotationEvent.md) | The user finished drawing a new annotation, passed in aAnnotation. Set Tool to itSelect here to draw one annotation at a time. |
| `TNotifyEvent OnChange { get; set; }` | [TNotifyEvent](../types/TNotifyEvent.md) | An edit changed the image or the annotations. |
| `TNotifyEvent OnSelectionChange { get; set; }` | [TNotifyEvent](../types/TNotifyEvent.md) | The selected annotations changed. |
| `TNotifyEvent OnToolChange { get; set; }` | [TNotifyEvent](../types/TNotifyEvent.md) | Tool changed. |
| `TNotifyEvent OnZoomChange { get; set; }` | [TNotifyEvent](../types/TNotifyEvent.md) | Zoom changed, by the user, by code or by a fit mode. |
| `Color PenColor { get; set; }` | `Color` | The colour of new annotations and texts. Default clRed. |
| `int PenWidth { get; set; }` | `int` | The stroke width of new annotations in image pixels. Default 3. |
| `bool ReadOnly { get; set; }` | `bool` | A viewer: zoom and pan only. Default False. |
| `bool ShowCheckerboard { get; set; }` | `bool` | Paints a checkerboard under the transparent parts of the image. Default True. |
| `TextBox TextEditor { get; }` | `TextBox` | |
| `FontFamily TextFontFamily { get; set; }` | `FontFamily` | |
| `double TextFontSize { get; set; }` | `double` | |
| `TsgcPDFImageTool Tool { get; set; }` | [TsgcPDFImageTool](../types/TsgcPDFImageTool.md) | The tool of the left mouse button, see Tools. Default itSelect. |
| `bool UseUITheme { get; set; }` | `bool` | Takes the background and accent colours from the registered sgcUI theme. Default False. |
| `double Zoom { get; set; }` | `double` | The scale factor, 1 is the actual size, 0.05 to 32. Setting it switches ZoomMode to izmNone. |
| `TsgcPDFImageZoomMode ZoomMode { get; set; }` | [TsgcPDFImageZoomMode](../types/TsgcPDFImageZoomMode.md) | izmNone, izmFitPage (default), izmFitWidth or izmActualSize. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `bool ApplyCrop()` | `bool` | Applies or discards the rectangle of the itCrop tool. |
| `bool CanRedo()` | `bool` | The undo history. |
| `bool CanUndo()` | `bool` | The undo history. |
| `void CancelCrop()` | `void` | Applies or discards the rectangle of the itCrop tool. |
| `void CancelTextEdit()` | `void` | |
| `void Clear()` | `void` | Removes the image and the edits. |
| `void CommitTextEdit()` | `void` | |
| `void DeleteSelected()` | `void` | Deletes or selects annotations. |
| `TsgcPDFPage ExportToPDF(TsgcPDFDocument ADocument)` | [TsgcPDFPage](../types/TsgcPDFPage.md) | Saves a PDF file with one page, or adds a page to a document and returns it. See Export to PDF. |
| `void ExportToPDF(string AFileName)` | `void` | Saves a PDF file with one page, or adds a page to a document and returns it. See Export to PDF. |
| `void FlipH()` | `void` | Rotates by 90 degrees or mirrors the image, with the annotations. |
| `void FlipV()` | `void` | Rotates by 90 degrees or mirrors the image, with the annotations. |
| `Bitmap GetResultBitmap()` | `Bitmap` | A new bitmap with the edited image and the annotations at the output size. The caller frees it. |
| `void LoadEditsFromFile(string AFileName)` | `void` | Saves or loads the edits as JSON. See The Edits as JSON. |
| `void LoadFromFile(string AFileName)` | `void` | Loads a BMP, JPEG, GIF or PNG image and clears the edits and the undo history. |
| `void LoadFromImage(Bitmap AImage)` | `void` | |
| `void LoadFromStream(Stream AStream)` | `void` | Loads a BMP, JPEG, GIF or PNG image and clears the edits and the undo history. |
| `void Redo()` | `void` | The undo history. |
| `void Render(DrawingContext context)` | `void` | |
| `void ResetEdits()` | `void` | Removes the crop, the flips, the rotation and the annotations (undoable). |
| `void RotateLeft()` | `void` | Rotates by 90 degrees or mirrors the image, with the annotations. |
| `void RotateRight()` | `void` | Rotates by 90 degrees or mirrors the image, with the annotations. |
| `void SaveEditsToFile(string AFileName)` | `void` | Saves or loads the edits as JSON. See The Edits as JSON. |
| `void SaveToFile(string AFileName)` | `void` | Saves the edited image. The format follows the extension: .jpg or .jpeg is JPEG (quality 90), .bmp is BMP, any other extension is PNG. |
| `void SaveToStream(Stream AStream, TsgcPDFImageFormat AFormat)` | `void` | Saves the edited image as isfPNG, isfJPEG or isfBMP. PNG keeps the transparency of the image, JPEG and BMP are painted on white. |
| `void SelectAll()` | `void` | Deletes or selects annotations. |
| `void Undo()` | `void` | The undo history. |
| `void ZoomIn()` | `void` | Multiplies or divides the zoom by 1.25 at the centre of the view. |
| `void ZoomOut()` | `void` | Multiplies or divides the zoom by 1.25 at the centre of the view. |

