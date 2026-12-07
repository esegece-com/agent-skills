# TsgcWpfPDFImageEditor

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF.Wpf
host: Wpf
delphi: TsgcPDFImageEditorFMX (unit sgcPDF_ImageEditor_FMX)

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**TsgcWpfPDFImageEditor** is a WPF image viewer and editor (namespace esegece.sgcPDF) in the **esegece.sgcPDF.Wpf** NuGet package. It is the twin of the Windows Forms TsgcPDFImageEditor and hosts the same TsgcPDFImageEditorModel, so the tools, zoom and pan, rotate, flip and crop, the annotations, undo and redo, the keyboard shortcuts, the PDF export and the edits JSON are the ones described in TsgcPDFImageEditor.

The view units of the model are the device pixels of the control at the monitor DPI, so izmActualSize shows one image pixel per screen pixel. The source bitmap is never changed: the edits are applied by SaveToFile, SaveToStream, GetResultBitmap and ExportToPDF.

### Differences from the WinForms Control

- Tool, ZoomMode, Zoom, PenColor, PenWidth, FillColor, TextFontFamily, TextFontSize, ReadOnly, ShowCheckerboard, BackgroundColor and UseUITheme are dependency properties (field `XxxProperty`), so they can be bound and styled.
- Colours are System.Windows.Media.Color values. FillColor with an alpha of 0 (Colors.Transparent, the default) is no fill.
- The font of new texts is TextFontFamily (default Arial) and TextFontSize in points (default 14). The text is drawn in PenColor.
- Image is a frozen BitmapSource, LoadFromImage copies any BitmapSource, and GetResultBitmap returns a BitmapSource.
- OnChange, OnZoomChange, OnToolChange, OnSelectionChange and OnAnnotationAdded are .NET events: subscribe with `+=`.
- The inline editor of the text tool is a TextBox child of the control: Ctrl+Enter or leaving it commits, Esc cancels. TextEditing tells whether it is open.

### Example

```csharp
private TsgcWpfPDFImageEditor FEditor;

public void CreateEditor()
{
  FEditor = new TsgcWpfPDFImageEditor();
  FEditor.ZoomMode = TsgcPDFImageZoomMode.izmFitPage;
  FEditor.PenColor = Colors.Red;
  FEditor.PenWidth = 4;
  FEditor.TextFontFamily = new FontFamily("Arial");
  FEditor.TextFontSize = 16;
  FEditor.OnAnnotationAdded += OnAnnotationAdded;
  FEditor.Tool = TsgcPDFImageTool.itArrow;
  Content = FEditor;
}

void OnAnnotationAdded(object Sender, TsgcPDFImageAnnotation AAnnotation)
{
  FEditor.Tool = TsgcPDFImageTool.itSelect;
}

public void SavePhoto(string AFileName)
{
  if (FEditor.Modified)
  {
    FEditor.SaveToFile(Path.ChangeExtension(AFileName, ".jpg"));
    FEditor.ExportToPDF(Path.ChangeExtension(AFileName, ".pdf"));
  }
}
```

Annotations and crops are added in code through Model exactly as in the C# example of TsgcPDFImageEditor.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcWpfPDFImageEditor x:Name="WpfPDFImageEditor1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Dependency properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `BackgroundColorProperty` | `Color` | `TsgcWpfPDFImageEditor` |
| `FillColorProperty` | `Color` | `TsgcWpfPDFImageEditor` |
| `PenColorProperty` | `Color` | `TsgcWpfPDFImageEditor` |
| `PenWidthProperty` | `int` | `TsgcWpfPDFImageEditor` |
| `ReadOnlyProperty` | `bool` | `TsgcWpfPDFImageEditor` |
| `ShowCheckerboardProperty` | `bool` | `TsgcWpfPDFImageEditor` |
| `TextFontFamilyProperty` | `FontFamily` | `TsgcWpfPDFImageEditor` |
| `TextFontSizeProperty` | `double` | `TsgcWpfPDFImageEditor` |
| `ToolProperty` | `TsgcPDFImageTool` | `TsgcWpfPDFImageEditor` |
| `UseUIThemeProperty` | `bool` | `TsgcWpfPDFImageEditor` |
| `ZoomModeProperty` | `TsgcPDFImageZoomMode` | `TsgcWpfPDFImageEditor` |
| `ZoomProperty` | `double` | `TsgcWpfPDFImageEditor` |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `Color BackgroundColor { get; set; }` | `Color` | The colour around the image. Default clBtnFace. |
| `Color FillColor { get; set; }` | `Color` | The fill of new rectangles and ellipses, clNone (default) for none. |
| `BitmapSource Image { get; }` | `BitmapSource` | The loaded image, never changed by the edits. Read only. |
| `TsgcPDFImageEditorModel Model { get; }` | [TsgcPDFImageEditorModel](../types/TsgcPDFImageEditorModel.md) | The edits of the control: CropRect, Rotation, FlipHorizontal, FlipVertical, OutputWidth and OutputHeight (the size of the edited image), Annotations, UndoLimit, and the methods used in this topic. |
| `bool Modified { get; }` | `bool` | An edit changed the image or the annotations. |
| `Color PenColor { get; set; }` | `Color` | The colour of new annotations and texts. Default clRed. |
| `int PenWidth { get; set; }` | `int` | The stroke width of new annotations in image pixels. Default 3. |
| `bool ReadOnly { get; set; }` | `bool` | A viewer: zoom and pan only. Default False. |
| `bool ShowCheckerboard { get; set; }` | `bool` | Paints a checkerboard under the transparent parts of the image. Default True. |
| `bool TextEditing { get; }` | `bool` | |
| `TextBox TextEditor { get; }` | `TextBox` | |
| `FontFamily TextFontFamily { get; set; }` | `FontFamily` | |
| `double TextFontSize { get; set; }` | `double` | |
| `TsgcPDFImageTool Tool { get; set; }` | [TsgcPDFImageTool](../types/TsgcPDFImageTool.md) | The tool of the left mouse button, see Tools. Default itSelect. |
| `bool UseUITheme { get; set; }` | `bool` | Takes the background and accent colours from the registered sgcUI theme. Default False. |
| `double Zoom { get; set; }` | `double` | The scale factor, 1 is the actual size, 0.05 to 32. Setting it switches ZoomMode to izmNone. |
| `TsgcPDFImageZoomMode ZoomMode { get; set; }` | [TsgcPDFImageZoomMode](../types/TsgcPDFImageZoomMode.md) | izmNone, izmFitPage (default), izmFitWidth or izmActualSize. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnAnnotationAdded` | [TsgcPDFImageAnnotationEvent](../types/TsgcPDFImageAnnotationEvent.md) | The user finished drawing a new annotation, passed in aAnnotation. Set Tool to itSelect here to draw one annotation at a time. |
| `OnChange` | [TNotifyEvent](../types/TNotifyEvent.md) | An edit changed the image or the annotations. |
| `OnSelectionChange` | [TNotifyEvent](../types/TNotifyEvent.md) | The selected annotations changed. |
| `OnToolChange` | [TNotifyEvent](../types/TNotifyEvent.md) | Tool changed. |
| `OnZoomChange` | [TNotifyEvent](../types/TNotifyEvent.md) | Zoom changed, by the user, by code or by a fit mode. |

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
| `BitmapSource GetResultBitmap()` | `BitmapSource` | A new bitmap with the edited image and the annotations at the output size. The caller frees it. |
| `void LoadEditsFromFile(string AFileName)` | `void` | Saves or loads the edits as JSON. See The Edits as JSON. |
| `void LoadFromFile(string AFileName)` | `void` | Loads a BMP, JPEG, GIF or PNG image and clears the edits and the undo history. |
| `void LoadFromImage(BitmapSource AImage)` | `void` | |
| `void LoadFromStream(Stream AStream)` | `void` | Loads a BMP, JPEG, GIF or PNG image and clears the edits and the undo history. |
| `void Redo()` | `void` | The undo history. |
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

