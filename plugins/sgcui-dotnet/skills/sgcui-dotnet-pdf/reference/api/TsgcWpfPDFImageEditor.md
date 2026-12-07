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

| Property | Type |
| --- | --- |
| `Color BackgroundColor { get; set; }` | `Color` |
| `Color FillColor { get; set; }` | `Color` |
| `BitmapSource Image { get; }` | `BitmapSource` |
| `TsgcPDFImageEditorModel Model { get; }` | [TsgcPDFImageEditorModel](../types/TsgcPDFImageEditorModel.md) |
| `bool Modified { get; }` | `bool` |
| `Color PenColor { get; set; }` | `Color` |
| `int PenWidth { get; set; }` | `int` |
| `bool ReadOnly { get; set; }` | `bool` |
| `bool ShowCheckerboard { get; set; }` | `bool` |
| `bool TextEditing { get; }` | `bool` |
| `TextBox TextEditor { get; }` | `TextBox` |
| `FontFamily TextFontFamily { get; set; }` | `FontFamily` |
| `double TextFontSize { get; set; }` | `double` |
| `TsgcPDFImageTool Tool { get; set; }` | [TsgcPDFImageTool](../types/TsgcPDFImageTool.md) |
| `bool UseUITheme { get; set; }` | `bool` |
| `double Zoom { get; set; }` | `double` |
| `TsgcPDFImageZoomMode ZoomMode { get; set; }` | [TsgcPDFImageZoomMode](../types/TsgcPDFImageZoomMode.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnAnnotationAdded` | [TsgcPDFImageAnnotationEvent](../types/TsgcPDFImageAnnotationEvent.md) |
| `OnChange` | [TNotifyEvent](../types/TNotifyEvent.md) |
| `OnSelectionChange` | [TNotifyEvent](../types/TNotifyEvent.md) |
| `OnToolChange` | [TNotifyEvent](../types/TNotifyEvent.md) |
| `OnZoomChange` | [TNotifyEvent](../types/TNotifyEvent.md) |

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
| `BitmapSource GetResultBitmap()` | `BitmapSource` |
| `void LoadEditsFromFile(string AFileName)` | `void` |
| `void LoadFromFile(string AFileName)` | `void` |
| `void LoadFromImage(BitmapSource AImage)` | `void` |
| `void LoadFromStream(Stream AStream)` | `void` |
| `void Redo()` | `void` |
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

