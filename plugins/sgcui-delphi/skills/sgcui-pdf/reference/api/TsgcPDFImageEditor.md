# TsgcPDFImageEditor

unit: sgcPDF_ImageEditor_VCL

Add `sgcPDF_ImageEditor_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**TsgcPDFImageEditor** (unit sgcPDF_ImageEditor_VCL) is a VCL image viewer and editor. It shows a photo or a scanned page with zoom and pan, and lets the user rotate, flip and crop it and draw annotations on it: freehand pen, lines, arrows, rectangles, ellipses, text notes and highlights. Every edit can be undone. The result is saved as a PNG, JPEG or BMP image, or exported to a PDF page with the original image and the annotations as vector graphics.

The loaded image is never changed. The crop, the flips, the rotation and the annotations are edits kept by the framework neutral **TsgcPDFImageEditorModel** (unit sgcPDF_ImageEditor), which is shared by the VCL, FireMonkey and .NET controls. They are applied when the result is saved, and they can be saved as JSON and loaded again later to go on editing.

The control paints with GDI and works from Delphi 7. It loads BMP and JPEG, GIF from Delphi 2007 and PNG from Delphi 2009, detected by their signature. It is installed by the VCL packages, on the **sgcPDF** palette page, and it is part of every sgcPDF edition, like the barcode control. The FireMonkey twin is TsgcPDFImageEditorFMX.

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

```pascal
procedure TMainForm.CreateEditor;
begin
  FEditor := TsgcPDFImageEditor.Create(Self);
  FEditor.Parent := Self;
  FEditor.Align := alClient;
  FEditor.ZoomMode := izmFitPage;
  FEditor.PenColor := clRed;
  FEditor.PenWidth := 4;
  FEditor.TextFont.Name := 'Arial';
  FEditor.TextFont.Size := 16;
  FEditor.OnChange := OnEditorChange;
  FEditor.OnAnnotationAdded := OnAnnotationAdded;
  // the user draws arrows with the mouse
  FEditor.Tool := itArrow;
end;

procedure TMainForm.OnEditorChange(Sender: TObject);
begin
  Caption := 'Photo *';
end;

procedure TMainForm.OnAnnotationAdded(Sender: TObject;
  aAnnotation: TsgcPDFImageAnnotation);
begin
  // back to the select tool after every new annotation
  FEditor.Tool := itSelect;
end;

procedure TMainForm.AnnotatePhoto(const aFileName: string);
var
  oModel: TsgcPDFImageEditorModel;
  oArrow, oNote: TsgcPDFImageAnnotation;
begin
  FEditor.LoadFromFile(aFileName);
  oModel := FEditor.Model;
  oModel.SaveUndoState;
  // crop: source pixels, the annotations below use output pixels
  oModel.CropRect := sgcPDFImageRect(40, 30, 840, 630);
  // an arrow from the start point to the tip
  oArrow := oModel.Annotations.Add(iakArrow);
  oArrow.Color := $FFFF0000;
  oArrow.Width := 5;
  oArrow.AddPoint(120, 420);
  oArrow.AddPoint(360, 240);
  // a text note: Rect is the text box, FontSize in points
  oNote := oModel.Annotations.Add(iakText);
  oNote.Color := $FF0000FF;
  oNote.FontName := 'Arial';
  oNote.FontSize := 18;
  oNote.Text := 'Scratch on the door';
  oNote.Rect := sgcPDFImageRect(60, 440, 360, 480);
  oModel.Changed;
end;

procedure TMainForm.SaveResults(const aFileName: string);
begin
  // PNG from the extension, the image and the annotations flattened
  FEditor.SaveToFile(ChangeFileExt(aFileName, '.png'));
  // the image placed unchanged, the annotations as vector paths and text
  FEditor.ExportToPDF(ChangeFileExt(aFileName, '.pdf'));
  // the edits as JSON, to edit them again later
  FEditor.SaveEditsToFile(ChangeFileExt(aFileName, '.json'));
end;
```

```cpp
void __fastcall TMainForm::CreateEditor()
{
  FEditor = new TsgcPDFImageEditor(this);
  FEditor->Parent = this;
  FEditor->Align = alClient;
  FEditor->ZoomMode = izmFitPage;
  FEditor->PenColor = clRed;
  FEditor->PenWidth = 4;
  FEditor->TextFont->Name = "Arial";
  FEditor->TextFont->Size = 16;
  FEditor->OnChange = OnEditorChange;
  FEditor->OnAnnotationAdded = OnAnnotationAdded;
  // the user draws arrows with the mouse
  FEditor->Tool = itArrow;
}

void __fastcall TMainForm::OnEditorChange(TObject *Sender)
{
  Caption = "Photo *";
}

void __fastcall TMainForm::OnAnnotationAdded(TObject *Sender,
  TsgcPDFImageAnnotation *aAnnotation)
{
  // back to the select tool after every new annotation
  FEditor->Tool = itSelect;
}

void __fastcall TMainForm::AnnotatePhoto(const String aFileName)
{
  FEditor->LoadFromFile(aFileName);
  TsgcPDFImageEditorModel *oModel = FEditor->Model;
  oModel->SaveUndoState();
  // crop: source pixels, the annotations below use output pixels
  oModel->CropRect = sgcPDFImageRect(40, 30, 840, 630);
  // an arrow from the start point to the tip
  TsgcPDFImageAnnotation *oArrow = oModel->Annotations->Add(iakArrow);
  oArrow->Color = 0xFFFF0000;
  oArrow->Width = 5;
  oArrow->AddPoint(120, 420);
  oArrow->AddPoint(360, 240);
  // a text note: Rect is the text box, FontSize in points
  TsgcPDFImageAnnotation *oNote = oModel->Annotations->Add(iakText);
  oNote->Color = 0xFF0000FF;
  oNote->FontName = "Arial";
  oNote->FontSize = 18;
  oNote->Text = "Scratch on the door";
  oNote->Rect = sgcPDFImageRect(60, 440, 360, 480);
  oModel->Changed();
}

void __fastcall TMainForm::SaveResults(const String aFileName)
{
  // PNG from the extension, the image and the annotations flattened
  FEditor->SaveToFile(ChangeFileExt(aFileName, ".png"));
  // the image placed unchanged, the annotations as vector paths and text
  FEditor->ExportToPDF(ChangeFileExt(aFileName, ".pdf"));
  // the edits as JSON, to edit them again later
  FEditor->SaveEditsToFile(ChangeFileExt(aFileName, ".json"));
}
```

### Export to PDF

ExportToPDF adds a page with the edited image and the annotations. The image is embedded as it was loaded (JPEG, PNG or BMP data, any other image as PNG) and placed with the crop, the flips and the rotation through the image matrix and a clip, so it is never resampled and keeps its full quality. The annotations are drawn as vector paths and text, so they stay sharp at any zoom. The page has the size of the edited image in points at 96 dpi.

To place the image on a page of another size, call `Model.ExportToPDF(aDocument, aImageData, aPageWidth, aPageHeight, aMargin)` with the bytes of the image file: the image is fitted and centred inside the margin (36 points by default).

### The Edits as JSON

SaveEditsToFile writes the transform and the annotations, not the image, so a photo can be edited again later with the same annotations. Model.SaveEditsToString, LoadEditsFromString, SaveEditsToJSON and LoadEditsFromJSON do the same with a string or a stream. Loading invalid JSON raises an exception. The crop is in pixels of the loaded image (null when there is no crop), the annotations in pixels of the edited image, the colours are "#AARRGGBB" and points is a flat list of x, y pairs:

```json
{"version":1,"imageWidth":900,"imageHeight":700,"rotation":0,
 "flipHorizontal":false,"flipVertical":false,"crop":[40,30,840,630],
 "annotations":[
  {"kind":"arrow","color":"#FFFF0000","width":5,"fill":"#00000000",
   "points":[120,420,360,240]},
  {"kind":"text","color":"#FF0000FF","width":3,"fill":"#00000000",
   "rect":[60,440,360,480],"text":"Scratch on the door","font":"Arial","size":18}]}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Model: TsgcPDFImageEditorModel (read-only)` | [TsgcPDFImageEditorModel](../types/TsgcPDFImageEditorModel.md) | `__property TsgcPDFImageEditorModel * Model /* read-only */;` | The edits of the control: CropRect, Rotation, FlipHorizontal, FlipVertical, OutputWidth and OutputHeight (the size of the edited image), Annotations, UndoLimit, and the methods used in this topic. |
| `Image: TGraphic (read-only)` | `TGraphic` | `__property TGraphic * Image /* read-only */;` | The loaded image, never changed by the edits. Read only. |
| `Modified: Boolean (read-only)` | `Boolean` | `__property bool Modified /* read-only */;` | An edit changed the image or the annotations. |
| `Tool: TsgcPDFImageTool` | [TsgcPDFImageTool](../types/TsgcPDFImageTool.md) | `__property TsgcPDFImageTool Tool;` | The tool of the left mouse button, see Tools. Default itSelect. |
| `ZoomMode: TsgcPDFImageZoomMode` | [TsgcPDFImageZoomMode](../types/TsgcPDFImageZoomMode.md) | `__property TsgcPDFImageZoomMode ZoomMode;` | izmNone, izmFitPage (default), izmFitWidth or izmActualSize. |
| `Zoom: Double` | `Double` | `__property double Zoom;` | The scale factor, 1 is the actual size, 0.05 to 32. Setting it switches ZoomMode to izmNone. |
| `PenColor: TColor` | `TColor` | `__property TColor PenColor;` | The colour of new annotations and texts. Default clRed. |
| `PenWidth: Integer` | `Integer` | `__property int PenWidth;` | The stroke width of new annotations in image pixels. Default 3. |
| `FillColor: TColor` | `TColor` | `__property TColor FillColor;` | The fill of new rectangles and ellipses, clNone (default) for none. |
| `TextFont: TFont` | `TFont` | `__property TFont * TextFont;` | The name and size of new texts. The text is drawn in PenColor. |
| `ReadOnly: Boolean` | `Boolean` | `__property bool ReadOnly;` | A viewer: zoom and pan only. Default False. |
| `ShowCheckerboard: Boolean` | `Boolean` | `__property bool ShowCheckerboard;` | Paints a checkerboard under the transparent parts of the image. Default True. |
| `BackgroundColor: TColor` | `TColor` | `__property TColor BackgroundColor;` | The colour around the image. Default clBtnFace. |
| `BorderStyle: TBorderStyle` | `TBorderStyle` | `__property TBorderStyle BorderStyle;` | bsSingle (default) or bsNone. |
| `UseUITheme: Boolean` | `Boolean` | `__property bool UseUITheme;` | Takes the background and accent colours from the registered sgcUI theme. Default False. |
| `Align` |  | `__property Align;` | Standard VCL properties. TabStop is True by default, so the control takes the keyboard. |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` | Standard VCL properties. TabStop is True by default, so the control takes the keyboard. |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` | Standard VCL properties. TabStop is True by default, so the control takes the keyboard. |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` | Standard VCL properties. TabStop is True by default, so the control takes the keyboard. |
| `Hint: string` | `string` | `__property UnicodeString Hint;` | Standard VCL properties. TabStop is True by default, so the control takes the keyboard. |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `PopupMenu` |  | `__property PopupMenu;` | Standard VCL properties. TabStop is True by default, so the control takes the keyboard. |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` | Standard VCL properties. TabStop is True by default, so the control takes the keyboard. |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` | Standard VCL properties. TabStop is True by default, so the control takes the keyboard. |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` | Standard VCL properties. TabStop is True by default, so the control takes the keyboard. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` | Standard VCL events. |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` | Standard VCL events. |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` | Standard VCL events. |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` | Standard VCL events. |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` | Standard VCL events. |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` | Standard VCL events. |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` | Standard VCL events. |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` | Standard VCL events. |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` | Standard VCL events. |
| `OnChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnChange;` | An edit changed the image or the annotations. |
| `OnZoomChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnZoomChange;` | Zoom changed, by the user, by code or by a fit mode. |
| `OnToolChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnToolChange;` | Tool changed. |
| `OnSelectionChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnSelectionChange;` | The selected annotations changed. |
| `OnAnnotationAdded: TsgcPDFImageAnnotationEvent` | [TsgcPDFImageAnnotationEvent](../types/TsgcPDFImageAnnotationEvent.md) | `__property TsgcPDFImageAnnotationEvent OnAnnotationAdded;` | The user finished drawing a new annotation, passed in aAnnotation. Set Tool to itSelect here to draw one annotation at a time. |

## Methods

Delphi

```pascal
procedure SetBounds(ALeft, ATop, AWidth, AHeight: Integer);
procedure Assign(Source: TPersistent);
procedure LoadFromFile(const aFileName: string);
procedure LoadFromStream(aStream: TStream);
procedure Clear;
procedure RotateLeft;
procedure RotateRight;
procedure FlipH;
procedure FlipV;
procedure ResetEdits;
procedure DeleteSelected;
procedure SelectAll;
procedure ApplyCrop;
procedure CancelCrop;
procedure ZoomIn;
procedure ZoomOut;
procedure Undo;
procedure Redo;
function CanUndo: Boolean;
function CanRedo: Boolean;
function GetResultBitmap: TBitmap;
procedure SaveToStream(aStream: TStream; aFormat: TsgcPDFImageSaveFormat);
procedure SaveToFile(const aFileName: string);
procedure ExportToPDF(const aFileName: string);
function ExportToPDF(aDocument: TsgcPDFDocument): TsgcPDFPage;
procedure SaveEditsToFile(const aFileName: string);
procedure LoadEditsFromFile(const aFileName: string);
```

C++Builder

```cpp
void __fastcall SetBounds(int ALeft, int ATop, int AWidth, int AHeight);
void __fastcall Assign(TPersistent * Source);
void __fastcall LoadFromFile(const UnicodeString aFileName);
void __fastcall LoadFromStream(TStream * aStream);
void __fastcall Clear();
void __fastcall RotateLeft();
void __fastcall RotateRight();
void __fastcall FlipH();
void __fastcall FlipV();
void __fastcall ResetEdits();
void __fastcall DeleteSelected();
void __fastcall SelectAll();
void __fastcall ApplyCrop();
void __fastcall CancelCrop();
void __fastcall ZoomIn();
void __fastcall ZoomOut();
void __fastcall Undo();
void __fastcall Redo();
bool __fastcall CanUndo();
bool __fastcall CanRedo();
TBitmap * __fastcall GetResultBitmap();
void __fastcall SaveToStream(TStream * aStream, TsgcPDFImageSaveFormat aFormat);
void __fastcall SaveToFile(const UnicodeString aFileName);
void __fastcall ExportToPDF(const UnicodeString aFileName);
TsgcPDFPage * __fastcall ExportToPDF(TsgcPDFDocument * aDocument);
void __fastcall SaveEditsToFile(const UnicodeString aFileName);
void __fastcall LoadEditsFromFile(const UnicodeString aFileName);
```

| Methods | Description |
| --- | --- |
| `Assign` | Copies a TGraphic or a TPicture. |
| `LoadFromFile` | Loads a BMP, JPEG, GIF or PNG image and clears the edits and the undo history. |
| `LoadFromStream` | Loads a BMP, JPEG, GIF or PNG image and clears the edits and the undo history. |
| `Clear` | Removes the image and the edits. |
| `RotateLeft` | Rotates by 90 degrees or mirrors the image, with the annotations. |
| `RotateRight` | Rotates by 90 degrees or mirrors the image, with the annotations. |
| `FlipH` | Rotates by 90 degrees or mirrors the image, with the annotations. |
| `FlipV` | Rotates by 90 degrees or mirrors the image, with the annotations. |
| `ResetEdits` | Removes the crop, the flips, the rotation and the annotations (undoable). |
| `DeleteSelected` | Deletes or selects annotations. |
| `SelectAll` | Deletes or selects annotations. |
| `ApplyCrop` | Applies or discards the rectangle of the itCrop tool. |
| `CancelCrop` | Applies or discards the rectangle of the itCrop tool. |
| `ZoomIn` | Multiplies or divides the zoom by 1.25 at the centre of the view. |
| `ZoomOut` | Multiplies or divides the zoom by 1.25 at the centre of the view. |
| `Undo` | The undo history. |
| `Redo` | The undo history. |
| `CanUndo` | The undo history. |
| `CanRedo` | The undo history. |
| `GetResultBitmap` | A new bitmap with the edited image and the annotations at the output size. The caller frees it. |
| `SaveToStream` | Saves the edited image as isfPNG, isfJPEG or isfBMP. PNG keeps the transparency of the image, JPEG and BMP are painted on white. |
| `SaveToFile` | Saves the edited image. The format follows the extension: .jpg or .jpeg is JPEG (quality 90), .bmp is BMP, any other extension is PNG. |
| `ExportToPDF` | Saves a PDF file with one page, or adds a page to a document and returns it. See Export to PDF. |
| `SaveEditsToFile` | Saves or loads the edits as JSON. See The Edits as JSON. |
| `LoadEditsFromFile` | Saves or loads the edits as JSON. See The Edits as JSON. |

## Method details

### Assign

Copies a TGraphic or a TPicture.

```pascal
procedure Assign(Source: TPersistent);
```

```cpp
void __fastcall Assign(TPersistent * Source);
```

### LoadFromFile

Loads a BMP, JPEG, GIF or PNG image and clears the edits and the undo history.

```pascal
procedure LoadFromFile(const aFileName: string);
```

```cpp
void __fastcall LoadFromFile(const UnicodeString aFileName);
```

### LoadFromStream

Loads a BMP, JPEG, GIF or PNG image and clears the edits and the undo history.

```pascal
procedure LoadFromStream(aStream: TStream);
```

```cpp
void __fastcall LoadFromStream(TStream * aStream);
```

### Clear

Removes the image and the edits.

```pascal
procedure Clear;
```

```cpp
void __fastcall Clear();
```

### RotateLeft

Rotates by 90 degrees or mirrors the image, with the annotations.

```pascal
procedure RotateLeft;
```

```cpp
void __fastcall RotateLeft();
```

### RotateRight

Rotates by 90 degrees or mirrors the image, with the annotations.

```pascal
procedure RotateRight;
```

```cpp
void __fastcall RotateRight();
```

### FlipH

Rotates by 90 degrees or mirrors the image, with the annotations.

```pascal
procedure FlipH;
```

```cpp
void __fastcall FlipH();
```

### FlipV

Rotates by 90 degrees or mirrors the image, with the annotations.

```pascal
procedure FlipV;
```

```cpp
void __fastcall FlipV();
```

### ResetEdits

Removes the crop, the flips, the rotation and the annotations (undoable).

```pascal
procedure ResetEdits;
```

```cpp
void __fastcall ResetEdits();
```

### DeleteSelected

Deletes or selects annotations.

```pascal
procedure DeleteSelected;
```

```cpp
void __fastcall DeleteSelected();
```

### SelectAll

Deletes or selects annotations.

```pascal
procedure SelectAll;
```

```cpp
void __fastcall SelectAll();
```

### ApplyCrop

Applies or discards the rectangle of the itCrop tool.

```pascal
procedure ApplyCrop;
```

```cpp
void __fastcall ApplyCrop();
```

### CancelCrop

Applies or discards the rectangle of the itCrop tool.

```pascal
procedure CancelCrop;
```

```cpp
void __fastcall CancelCrop();
```

### ZoomIn

Multiplies or divides the zoom by 1.25 at the centre of the view.

```pascal
procedure ZoomIn;
```

```cpp
void __fastcall ZoomIn();
```

### ZoomOut

Multiplies or divides the zoom by 1.25 at the centre of the view.

```pascal
procedure ZoomOut;
```

```cpp
void __fastcall ZoomOut();
```

### Undo

The undo history.

```pascal
procedure Undo;
```

```cpp
void __fastcall Undo();
```

### Redo

The undo history.

```pascal
procedure Redo;
```

```cpp
void __fastcall Redo();
```

### CanUndo

The undo history.

```pascal
function CanUndo: Boolean;
```

```cpp
bool __fastcall CanUndo();
```

### CanRedo

The undo history.

```pascal
function CanRedo: Boolean;
```

```cpp
bool __fastcall CanRedo();
```

### GetResultBitmap

A new bitmap with the edited image and the annotations at the output size. The caller frees it.

```pascal
function GetResultBitmap: TBitmap;
```

```cpp
TBitmap * __fastcall GetResultBitmap();
```

### SaveToStream

Saves the edited image as isfPNG, isfJPEG or isfBMP. PNG keeps the transparency of the image, JPEG and BMP are painted on white.

```pascal
procedure SaveToStream(aStream: TStream; aFormat: TsgcPDFImageSaveFormat);
```

```cpp
void __fastcall SaveToStream(TStream * aStream, TsgcPDFImageSaveFormat aFormat);
```

### SaveToFile

Saves the edited image. The format follows the extension: .jpg or .jpeg is JPEG (quality 90), .bmp is BMP, any other extension is PNG.

```pascal
procedure SaveToFile(const aFileName: string);
```

```cpp
void __fastcall SaveToFile(const UnicodeString aFileName);
```

### ExportToPDF

Saves a PDF file with one page, or adds a page to a document and returns it. See Export to PDF.

```pascal
procedure ExportToPDF(const aFileName: string);
function ExportToPDF(aDocument: TsgcPDFDocument): TsgcPDFPage;
```

```cpp
void __fastcall ExportToPDF(const UnicodeString aFileName);
TsgcPDFPage * __fastcall ExportToPDF(TsgcPDFDocument * aDocument);
```

### SaveEditsToFile

Saves or loads the edits as JSON. See The Edits as JSON.

```pascal
procedure SaveEditsToFile(const aFileName: string);
```

```cpp
void __fastcall SaveEditsToFile(const UnicodeString aFileName);
```

### LoadEditsFromFile

Saves or loads the edits as JSON. See The Edits as JSON.

```pascal
procedure LoadEditsFromFile(const aFileName: string);
```

```cpp
void __fastcall LoadEditsFromFile(const UnicodeString aFileName);
```

