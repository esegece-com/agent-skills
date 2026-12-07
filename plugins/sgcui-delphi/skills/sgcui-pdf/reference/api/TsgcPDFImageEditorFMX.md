# TsgcPDFImageEditorFMX

unit: sgcPDF_ImageEditor_FMX

Add `sgcPDF_ImageEditor_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**TsgcPDFImageEditorFMX** (unit sgcPDF_ImageEditor_FMX) is the FireMonkey version of TsgcPDFImageEditor, an image viewer and editor with zoom and pan, rotate, flip and crop, annotations (pen, line, arrow, rectangle, ellipse, text and highlight), undo and redo, and output to PNG, JPEG, BMP and PDF. It hosts the same TsgcPDFImageEditorModel, so the tools, the commands, the keyboard shortcuts, the PDF export and the edits JSON are the ones described in TsgcPDFImageEditor, and an edits file saved by one control loads in the other.

It loads every format of the FireMonkey bitmap codecs (PNG, JPEG, BMP and GIF on every platform) and paints with the FireMonkey canvas, with true alpha blending. Where the platform has the interactive gestures, a pinch zooms and a one finger pan scrolls. It needs Delphi XE5 or newer (on older compilers the unit is empty) and is installed by the FMX packages, on the **sgcPDF** palette page.

### Differences from the VCL Control

- PenColor, FillColor and BackgroundColor are TAlphaColor values. A TAlphaColor is already $AARRGGBB, the colour format of the annotations, so it can be assigned to an annotation as it is.
- The face and size of new texts are in **TextSettings.Font** (TextFont is the same font under the VCL name). The size is in logical units like any other FireMonkey font.
- One logical unit is one view pixel, so Zoom 1 shows one image pixel per logical unit.
- **ShowBorder** draws a one unit frame around the view, the BorderStyle of the VCL control.
- SaveToStream takes a TsgcPDFImageSaveFormatFMX: ifxPNG, ifxJPEG or ifxBMP. GetResultBitmap returns an FMX TBitmap that keeps the transparency of the image, and the caller frees it.
- Assign copies an FMX TBitmap, and Image is the loaded TBitmap.

### Public Members

The public properties (Model, Image, Modified, TextFont), the methods (LoadFromFile, LoadFromStream, Assign, Clear, RotateLeft, RotateRight, FlipH, FlipV, ResetEdits, DeleteSelected, SelectAll, ApplyCrop, CancelCrop, ZoomIn, ZoomOut, Undo, Redo, CanUndo, CanRedo, GetResultBitmap, SaveToStream, SaveToFile, ExportToPDF, SaveEditsToFile and LoadEditsFromFile) and the events (OnChange, OnZoomChange, OnToolChange, OnSelectionChange and OnAnnotationAdded) are the ones of TsgcPDFImageEditor.

### Example

```pascal
procedure TMainForm.CreateEditor;
begin
  FEditor := TsgcPDFImageEditorFMX.Create(Self);
  FEditor.Parent := Self;
  FEditor.Align := TAlignLayout.Client;
  FEditor.ZoomMode := izmFitPage;
  FEditor.PenColor := TAlphaColorRec.Red;
  FEditor.PenWidth := 4;
  // logical units, like any other FireMonkey font
  FEditor.TextSettings.Font.Family := 'Arial';
  FEditor.TextSettings.Font.Size := 20;
  FEditor.Tool := itArrow;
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
  oArrow := oModel.Annotations.Add(iakArrow);
  // TAlphaColor is already $AARRGGBB
  oArrow.Color := TAlphaColorRec.Red;
  oArrow.Width := 5;
  oArrow.AddPoint(120, 420);
  oArrow.AddPoint(360, 240);
  oNote := oModel.Annotations.Add(iakText);
  oNote.Color := TAlphaColorRec.Blue;
  oNote.FontName := 'Arial';
  oNote.FontSize := 18;
  oNote.Text := 'Scratch on the door';
  oNote.Rect := sgcPDFImageRect(60, 440, 360, 480);
  oModel.Changed;
end;

procedure TMainForm.SaveResults(const aFileName: string);
begin
  FEditor.SaveToFile(ChangeFileExt(aFileName, '.png'));
  FEditor.ExportToPDF(ChangeFileExt(aFileName, '.pdf'));
  FEditor.SaveEditsToFile(ChangeFileExt(aFileName, '.json'));
end;
```

```cpp
void __fastcall TMainForm::CreateEditor()
{
  FEditor = new TsgcPDFImageEditorFMX(this);
  FEditor->Parent = this;
  FEditor->Align = TAlignLayout::Client;
  FEditor->ZoomMode = izmFitPage;
  FEditor->PenColor = TAlphaColorRec::Red;
  FEditor->PenWidth = 4;
  // logical units, like any other FireMonkey font
  FEditor->TextSettings->Font->Family = "Arial";
  FEditor->TextSettings->Font->Size = 20;
  FEditor->Tool = itArrow;
}

void __fastcall TMainForm::AnnotatePhoto(const String aFileName)
{
  FEditor->LoadFromFile(aFileName);
  TsgcPDFImageEditorModel *oModel = FEditor->Model;
  oModel->SaveUndoState();
  // crop: source pixels, the annotations below use output pixels
  oModel->CropRect = sgcPDFImageRect(40, 30, 840, 630);
  TsgcPDFImageAnnotation *oArrow = oModel->Annotations->Add(iakArrow);
  // TAlphaColor is already $AARRGGBB
  oArrow->Color = TAlphaColorRec::Red;
  oArrow->Width = 5;
  oArrow->AddPoint(120, 420);
  oArrow->AddPoint(360, 240);
  TsgcPDFImageAnnotation *oNote = oModel->Annotations->Add(iakText);
  oNote->Color = TAlphaColorRec::Blue;
  oNote->FontName = "Arial";
  oNote->FontSize = 18;
  oNote->Text = "Scratch on the door";
  oNote->Rect = sgcPDFImageRect(60, 440, 360, 480);
  oModel->Changed();
  FEditor->SaveToFile(ChangeFileExt(aFileName, ".edited.png"));
  FEditor->ExportToPDF(ChangeFileExt(aFileName, ".pdf"));
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Model: TsgcPDFImageEditorModel (read-only)` | [TsgcPDFImageEditorModel](../types/TsgcPDFImageEditorModel.md) | `__property TsgcPDFImageEditorModel * Model /* read-only */;` | The edits of the control: CropRect, Rotation, FlipHorizontal, FlipVertical, OutputWidth and OutputHeight (the size of the edited image), Annotations, UndoLimit, and the methods used in this topic. |
| `Image: TBitmap (read-only)` | `TBitmap` | `__property TBitmap * Image /* read-only */;` | The loaded image, never changed by the edits. Read only. |
| `Modified: Boolean (read-only)` | `Boolean` | `__property bool Modified /* read-only */;` | An edit changed the image or the annotations. |
| `TextFont: TFont` | `TFont` | `__property TFont * TextFont;` | The name and size of new texts. The text is drawn in PenColor. |
| `Tool: TsgcPDFImageTool` | [TsgcPDFImageTool](../types/TsgcPDFImageTool.md) | `__property TsgcPDFImageTool Tool;` | itSelect (default), itPan, itCrop, itPen, itLine, itArrow, itRectangle, itEllipse, itText or itHighlight. See Tools. |
| `ZoomMode: TsgcPDFImageZoomMode` | [TsgcPDFImageZoomMode](../types/TsgcPDFImageZoomMode.md) | `__property TsgcPDFImageZoomMode ZoomMode;` | izmNone, izmFitPage (default), izmFitWidth or izmActualSize. |
| `Zoom: Double` | `Double` | `__property double Zoom;` | The scale factor, 1 is the actual size, 0.05 to 32. Setting it switches ZoomMode to izmNone. |
| `PenColor: TAlphaColor` | `TAlphaColor` | `__property TAlphaColor PenColor;` | The colour of new annotations and texts. Default TAlphaColorRec.Red. |
| `PenWidth: Integer` | `Integer` | `__property int PenWidth;` | The stroke width of new annotations in image pixels. Default 3. |
| `FillColor: TAlphaColor` | `TAlphaColor` | `__property TAlphaColor FillColor;` | The fill of new rectangles and ellipses, TAlphaColorRec.Null (default) for none. |
| `TextSettings: TsgcPDFImageEditorTextSettingsFMX` | [TsgcPDFImageEditorTextSettingsFMX](../types/TsgcPDFImageEditorTextSettingsFMX.md) | `__property TsgcPDFImageEditorTextSettingsFMX * TextSettings;` | Font holds the family and size of new texts, drawn in PenColor. |
| `ReadOnly: Boolean` | `Boolean` | `__property bool ReadOnly;` | A viewer: zoom and pan only. Default False. |
| `ShowCheckerboard: Boolean` | `Boolean` | `__property bool ShowCheckerboard;` | Paints a checkerboard under the transparent parts of the image. Default True. |
| `BackgroundColor: TAlphaColor` | `TAlphaColor` | `__property TAlphaColor BackgroundColor;` | The colour around the image. Default $FFF0F0F0. |
| `ShowBorder: Boolean` | `Boolean` | `__property bool ShowBorder;` | A one unit frame around the view. Default True. |
| `UseUITheme: Boolean` | `Boolean` | `__property bool UseUITheme;` | Takes the background and accent colours from the registered sgcUI theme. Default False. |
| `Align` |  | `__property Align;` | Standard FireMonkey properties. CanFocus is True by default, so the control takes the keyboard. |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` | Standard FireMonkey properties. CanFocus is True by default, so the control takes the keyboard. |
| `CanFocus` |  | `__property CanFocus;` | Standard FireMonkey properties. CanFocus is True by default, so the control takes the keyboard. |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` | Standard FireMonkey properties. CanFocus is True by default, so the control takes the keyboard. |
| `Height` |  | `__property Height;` | Standard FireMonkey properties. CanFocus is True by default, so the control takes the keyboard. |
| `HitTest` |  | `__property HitTest;` | Standard FireMonkey properties. CanFocus is True by default, so the control takes the keyboard. |
| `Margins` |  | `__property Margins;` | Standard FireMonkey properties. CanFocus is True by default, so the control takes the keyboard. |
| `Opacity` |  | `__property Opacity;` | Standard FireMonkey properties. CanFocus is True by default, so the control takes the keyboard. |
| `Position` |  | `__property Position;` | Standard FireMonkey properties. CanFocus is True by default, so the control takes the keyboard. |
| `Size` |  | `__property Size;` | Standard FireMonkey properties. CanFocus is True by default, so the control takes the keyboard. |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` | Standard FireMonkey properties. CanFocus is True by default, so the control takes the keyboard. |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` | Standard FireMonkey properties. CanFocus is True by default, so the control takes the keyboard. |
| `Width` |  | `__property Width;` | Standard FireMonkey properties. CanFocus is True by default, so the control takes the keyboard. |
| `Hint: string` | `string` | `__property UnicodeString Hint;` | Standard FireMonkey properties. CanFocus is True by default, so the control takes the keyboard. |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` | Standard FireMonkey properties. CanFocus is True by default, so the control takes the keyboard. |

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
procedure CMGesture(var EventInfo: TGestureEventInfo);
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
procedure SaveToStream(aStream: TStream; aFormat: TsgcPDFImageSaveFormatFMX);
procedure SaveToFile(const aFileName: string);
procedure ExportToPDF(const aFileName: string);
function ExportToPDF(aDocument: TsgcPDFDocument): TsgcPDFPage;
procedure SaveEditsToFile(const aFileName: string);
procedure LoadEditsFromFile(const aFileName: string);
```

C++Builder

```cpp
void __fastcall CMGesture(TGestureEventInfo &EventInfo);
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
void __fastcall SaveToStream(TStream * aStream, TsgcPDFImageSaveFormatFMX aFormat);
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
procedure SaveToStream(aStream: TStream; aFormat: TsgcPDFImageSaveFormatFMX);
```

```cpp
void __fastcall SaveToStream(TStream * aStream, TsgcPDFImageSaveFormatFMX aFormat);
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

