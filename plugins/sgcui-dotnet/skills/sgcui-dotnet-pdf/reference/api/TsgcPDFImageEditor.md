# TsgcPDFImageEditor

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF.WinForms
host: WinForms
delphi: TsgcPDFImageEditor (unit sgcPDF_ImageEditor_VCL)

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**TsgcPDFImageEditor** (unit sgcPDF_ImageEditor_VCL) is a VCL image viewer and editor. It shows a photo or a scanned page with zoom and pan, and lets the user rotate, flip and crop it and draw annotations on it: freehand pen, lines, arrows, rectangles, ellipses, text notes and highlights. Every edit can be undone. The result is saved as a PNG, JPEG or BMP image, or exported to a PDF page with the original image and the annotations as vector graphics.

The loaded image is never changed. The crop, the flips, the rotation and the annotations are edits kept by the framework neutral **TsgcPDFImageEditorModel** (unit sgcPDF_ImageEditor), which is shared by the VCL, FireMonkey and .NET controls. They are applied when the result is saved, and they can be saved as JSON and loaded again later to go on editing.

The control paints with GDI and works from Delphi 7. It loads BMP and JPEG, GIF from Delphi 2007 and PNG from Delphi 2009, detected by their signature. It is installed by the VCL packages, on the **sgcPDF** palette page, and it is part of every sgcPDF edition, like the barcode control. The FireMonkey twin is TsgcPDFImageEditorFMX.

In .NET, **TsgcPDFImageEditor** is a Windows Forms control of the **esegece.sgcPDF.WinForms** package. It derives from System.Windows.Forms.Control, is double buffered and selectable, and has the same properties, methods and events. Colours are System.Drawing.Color values (FillColor Color.Empty or a transparent colour is no fill), TextFont is a System.Drawing.Font, BorderStyle is System.Windows.Forms.BorderStyle (FixedSingle by default), the inline text editor is a multiline TextBox, Image is a System.Drawing.Bitmap, LoadFromImage copies any Image, SaveToStream takes a TsgcPDFImageFormat (ifPNG, ifJPEG or ifBMP), ApplyCrop returns True when a crop was applied, and CanUndo and CanRedo are methods. The WPF and Avalonia controls are TsgcWpfPDFImageEditor and TsgcAvaloniaPDFImageEditor.

### Tools

The **Tool** property sets what the left mouse button does. The middle button, or a drag with the space bar held down, pans with any tool.

| Tool | Description |
| --- | --- |
| itSelect (default) | Click an annotation to select it, Shift+click adds it to the selection. Drag to move the selection, drag one of the 8 handles to resize a box, or one of the 2 end points of a line or an arrow. A double click on a text note edits its text. |
| itPan | Dragging scrolls the image. |
| itCrop | Drag a crop rectangle over the image, then move it or resize it with its handles. The area outside the rectangle is dimmed. Enter or ApplyCrop crops the image, Esc or CancelCrop discards the rectangle. |
| itPen | Freehand drawing in PenColor and PenWidth. |
| itLine, itArrow | A straight line, or an arrow with a filled head at the end point. |
| itRectangle, itEllipse | A box or an ellipse in PenColor, filled with FillColor unless it is clNone. |
| itText | Click to open an inline editor and type a note in the face and size of TextFont and the colour PenColor. Ctrl+Enter or leaving the editor commits the text, Esc cancels it. Clicking an existing note edits it. |
| itHighlight | A freehand marker: PenColor at 40% opacity and 4 times PenWidth. |

When ReadOnly is True the control is a viewer: zoom and pan work, the edits do not.

### Zoom and Pan

**ZoomMode** is izmFitPage (default: the whole image fits the control), izmFitWidth (the width fits), izmActualSize (one image pixel per screen pixel) or izmNone (the zoom of the Zoom property). The fit modes are computed again when the control is resized or the image is rotated or cropped. **Zoom** is the scale factor, 1 is the actual size, from 0.05 to 32. Setting Zoom, ZoomIn and ZoomOut (a factor of 1.25 at the centre) and Ctrl+wheel (at the mouse) switch ZoomMode to izmNone. An image smaller than the view is centred, a larger one scrolls with the scroll bars, the wheel (Shift+wheel scrolls horizontally), the itPan tool, the middle button or Space+drag.

### Rotate, Flip and Crop

RotateLeft and RotateRight turn the image by 90 degrees, FlipH and FlipV mirror it as it is seen on the screen. The annotations turn and mirror with the image. To crop, use the itCrop tool and ApplyCrop, or set **Model.CropRect** in code, in pixels of the loaded image (an empty rectangle is the whole image). ApplyCrop keeps the annotations at their place on the image. ResetEdits removes the crop, the flips, the rotation and the annotations.

### Annotations

New annotations take PenColor, PenWidth, FillColor and TextFont. The selected annotations are deleted with Delete or DeleteSelected and moved with the arrow keys. In code, **Model.Annotations** is the list of annotations in paint order, the last one on top: Add(aKind) adds one, Delete, Clear, BringToFront and SendToBack change the list, and Model.SetSelectionColor, SetSelectionWidth and SetSelectionFillColor change the selected ones with undo.

Each **TsgcPDFImageAnnotation** has a Kind (iakPen, iakLine, iakArrow, iakRectangle, iakEllipse, iakText or iakHighlight), a Color and a FillColor as $AARRGGBB (an alpha of 0 in FillColor is no fill, sgcPDFImageColorToARGB converts a TColor), a stroke Width in pixels, and its geometry in pixels of the edited image: pen, line, arrow and highlight use Points (AddPoint, ClearPoints), rectangle, ellipse and text use Rect. A text note also has Text (lines separated by line breaks), FontName and FontSize in points.

### Undo and Redo

Every edit made with the mouse, the keyboard or a command is undoable: Undo, Redo, CanUndo and CanRedo, or Ctrl+Z and Ctrl+Y. Model.UndoLimit keeps the last 100 states by default, and Model.ClearUndo empties the history. When you change Model.Annotations or Model.CropRect in code, call **Model.SaveUndoState** before the change and **Model.Changed** after it, so the change is undoable, repainted and reported by OnChange. Modified tells whether the image was edited.

### Keyboard and Mouse

| Input | Action |
| --- | --- |
| Ctrl+wheel | Zooms in or out at the mouse. |
| Wheel, Shift+wheel | Scrolls vertically, or horizontally. |
| Middle button drag, Space+drag | Pans with any tool. |
| + and - | ZoomIn and ZoomOut. |
| 0 | Fits the page (izmFitPage). |
| 1 | Actual size (izmActualSize). |
| Arrow keys | Move the selected annotations by 1 pixel, 10 pixels with Shift. Without a selection they scroll the image. |
| Delete | Deletes the selected annotations. |
| Ctrl+A | Selects all the annotations. |
| Ctrl+Z | Undo. |
| Ctrl+Y, Ctrl+Shift+Z | Redo. |
| Enter | Applies the crop of the itCrop tool. |
| Esc | Cancels the drag in progress, the text being edited or the crop rectangle. |
| Ctrl+Enter (text editor) | Commits the text note. Leaving the editor commits it too, Esc cancels it. |

### Example

The example creates the editor, loads a photo, crops it, adds an arrow and a text note in code, and saves a PNG, a PDF and the edits.

In .NET, Model.Annotations.Add is undoable by itself and fires OnAnnotationAdded, so create the annotation with Model.NewAnnotation (it takes PenColor, PenWidth, FillColor, FontName and FontSize of the model), set it up and then add it. Setting Model.CropRect is undoable too.

```csharp
private TsgcPDFImageEditor FEditor;

public void CreateEditor()
{
  FEditor = new TsgcPDFImageEditor();
  FEditor.Parent = this;
  FEditor.Dock = DockStyle.Fill;
  FEditor.ZoomMode = TsgcPDFImageZoomMode.izmFitPage;
  FEditor.PenColor = Color.Red;
  FEditor.PenWidth = 4;
  FEditor.TextFont = new Font("Arial", 16F);
  FEditor.OnChange = OnEditorChange;
  FEditor.OnAnnotationAdded = OnAnnotationAdded;
  // the user draws arrows with the mouse
  FEditor.Tool = TsgcPDFImageTool.itArrow;
}

void OnEditorChange(object Sender)
{
  Text = "Photo *";
}

void OnAnnotationAdded(object Sender, TsgcPDFImageAnnotation AAnnotation)
{
  // back to the select tool after every new annotation
  FEditor.Tool = TsgcPDFImageTool.itSelect;
}

public void AnnotatePhoto(string AFileName)
{
  FEditor.LoadFromFile(AFileName);
  TsgcPDFImageEditorModel oModel = FEditor.Model;
  // crop: source pixels, undoable; the annotations below use output pixels
  oModel.CropRect = new TsgcPDFImageRect(40, 30, 840, 630);
  // an arrow from the start point to the tip
  TsgcPDFImageAnnotation oArrow = oModel.NewAnnotation(TsgcPDFImageAnnotationKind.iakArrow);
  oArrow.Color = 0xFFFF0000;
  oArrow.Width = 5;
  oArrow.AddPoint(120, 420);
  oArrow.AddPoint(360, 240);
  oModel.Annotations.Add(oArrow);
  // a text note: Rect is the text box, FontSize in points
  TsgcPDFImageAnnotation oNote = oModel.NewAnnotation(TsgcPDFImageAnnotationKind.iakText);
  oNote.Color = 0xFF0000FF;
  oNote.FontName = "Arial";
  oNote.FontSize = 18;
  oNote.Text = "Scratch on the door";
  oNote.Rect = new TsgcPDFImageRect(60, 440, 360, 480);
  oModel.Annotations.Add(oNote);
}

public void SaveResults(string AFileName)
{
  // PNG from the extension, the image and the annotations flattened
  FEditor.SaveToFile(Path.ChangeExtension(AFileName, ".png"));
  // the image placed unchanged, the annotations as vector paths and text
  FEditor.ExportToPDF(Path.ChangeExtension(AFileName, ".pdf"));
  // the edits as JSON, to edit them again later
  FEditor.SaveEditsToFile(Path.ChangeExtension(AFileName, ".json"));
}
```

### Export to PDF

ExportToPDF adds a page with the edited image and the annotations. The image is embedded as it was loaded (JPEG, PNG or BMP data, any other image as PNG) and placed with the crop, the flips and the rotation through the image matrix and a clip, so it is never resampled and keeps its full quality. The annotations are drawn as vector paths and text, so they stay sharp at any zoom. The page has the size of the edited image in points at 96 dpi.

To place the image on a page of another size, call `Model.ExportToPDF(aDocument, aImageData, aPageWidth, aPageHeight, aMargin)` with the bytes of the image file: the image is fitted and centred inside the margin (36 points by default).

### The Edits as JSON

SaveEditsToFile writes the transform and the annotations, not the image, so a photo can be edited again later with the same annotations. Model.SaveEditsToString, LoadEditsFromString, SaveEditsToJSON and LoadEditsFromJSON do the same with a string or a stream. Loading invalid JSON raises an exception. The crop is in pixels of the loaded image (null when there is no crop), the annotations in pixels of the edited image, the colours are "#AARRGGBB" and points is a flat list of x, y pairs:

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `Color BackgroundColor { get; set; }` | `Color` | The colour around the image. Default clBtnFace. |
| `BorderStyle BorderStyle { get; set; }` | `BorderStyle` | bsSingle (default) or bsNone. |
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
| `Font TextFont { get; set; }` | `Font` | The name and size of new texts. The text is drawn in PenColor. |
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
| `void LoadFromImage(Image AImage)` | `void` | |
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

