# TsgcPDFCommentsViewFMX

unit: sgcPDF_ViewerFMX

Add `sgcPDF_ViewerFMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**TsgcPDFCommentsViewFMX** (unit sgcPDF_ViewerFMX) is the FireMonkey version of TsgcPDFCommentsView. It is a TTreeView that lists the comments of the document of a TsgcPDFViewerFMX. Every annotation is listed except form fields, links and popups. It needs Delphi XE5 or newer and is installed by the FMX packages, on the **sgcPDF** palette page.

| Member | Description |
| --- | --- |
| Viewer: TsgcPDFViewerFMX | The viewer to follow. The list is rebuilt when the viewer loads or closes a document and when its annotations change. |
| GroupByPage: Boolean | Lists the comments under one item per page, with the text Page N (count). When False, the comments form one flat list in page order. Default True. |
| ShowReplies: Boolean | Shows the replies of a comment as its child items. When False, only the top level comments are listed. Default True. |
| RebuildComments | Reloads the list from the document of the viewer. The list already follows the viewer, and after changing Document.Annotations in code the AnnotationsChanged method of the viewer rebuilds it too. |
| SelectedAnnotation: TsgcPDFAnnotation | Read only. The annotation of the selected item, nil when no item or a page item is selected. |

Each item reads `Author, date: contents`. The contents are shown on one line, and long texts are shortened. When the contents are empty, the type of the annotation is shown instead, such as Highlight. An annotation without author shows (no author), and the date is left out when the annotation has none.

- Selecting an item scrolls the viewer to the annotation with GotoAnnotation. While AnnotationEditing of the viewer is True, the annotation is also selected in the viewer.
- A double click opens the popup of the annotation.
- The Delete key deletes the selected annotation and its replies while AnnotationEditing of the viewer is True. OnAnnotationDelete of the viewer can refuse it.
- When the user selects an annotation in the viewer, its item is selected in the list.

The other properties and events, such as Align, Width and OnChange, are those of the FMX TTreeView. The items are created from the document and are not stored in the form.

### Example: Comments Panel

```pascal
procedure TMainForm.CreateCommentsPanel;
begin
  FComments := TsgcPDFCommentsViewFMX.Create(Self);
  FComments.Parent := Self;
  FComments.Align := TAlignLayout.Right;
  FComments.Width := 280;
  FComments.GroupByPage := True;
  FComments.ShowReplies := True;
  FComments.OnChange := OnCommentChangeEvent;
  // from now on the list follows the document, the annotations and the
  // selection of the viewer
  FComments.Viewer := FViewer;
  // a selected comment is also selected in the viewer, Delete removes it
  FViewer.AnnotationEditing := True;
end;

procedure TMainForm.OnCommentChangeEvent(Sender: TObject);
var
  oAnnot: TsgcPDFAnnotation;
begin
  // nil for a page group item
  oAnnot := FComments.SelectedAnnotation;
  if oAnnot <> nil then
    Caption := Format('%s, page %d', [oAnnot.Author, oAnnot.PageIndex + 1]);
end;
```

```cpp
void __fastcall TMainForm::CreateCommentsPanel()
{
  FComments = new TsgcPDFCommentsViewFMX(this);
  FComments->Parent = this;
  FComments->Align = TAlignLayout::Right;
  FComments->Width = 280;
  FComments->GroupByPage = true;
  FComments->ShowReplies = true;
  FComments->OnChange = OnCommentChangeEvent;
  // from now on the list follows the document, the annotations and the
  // selection of the viewer
  FComments->Viewer = FViewer;
  // a selected comment is also selected in the viewer, Delete removes it
  FViewer->AnnotationEditing = true;
}

void __fastcall TMainForm::OnCommentChangeEvent(TObject *Sender)
{
  // NULL for a page group item
  TsgcPDFAnnotation *oAnnot = FComments->SelectedAnnotation;
  if (oAnnot != NULL)
    Caption = Format("%s, page %d",
      ARRAYOFCONST((String(oAnnot->Author), oAnnot->PageIndex + 1)));
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `SelectedAnnotation: TsgcPDFAnnotation (read-only)` | [TsgcPDFAnnotation](../types/TsgcPDFAnnotation.md) | `__property TsgcPDFAnnotation * SelectedAnnotation /* read-only */;` | Read only. The annotation of the selected item, nil when no item or a page item is selected. |
| `Viewer: TsgcPDFViewerFMX` | [TsgcPDFViewerFMX](../types/TsgcPDFViewerFMX.md) | `__property TsgcPDFViewerFMX * Viewer;` | The viewer to follow. The list is rebuilt when the viewer loads or closes a document and when its annotations change. |
| `GroupByPage: Boolean` | `Boolean` | `__property bool GroupByPage;` | Lists the comments under one item per page, with the text Page N (count). When False, the comments form one flat list in page order. Default True. |
| `ShowReplies: Boolean` | `Boolean` | `__property bool ShowReplies;` | Shows the replies of a comment as its child items. When False, only the top level comments are listed. Default True. |
| `UseUITheme: Boolean` | `Boolean` | `__property bool UseUITheme;` |  |

## Methods

Delphi

```pascal
procedure RebuildComments;
```

C++Builder

```cpp
void __fastcall RebuildComments();
```

| Methods | Description |
| --- | --- |
| `RebuildComments` | Reloads the list from the document of the viewer. The list already follows the viewer, and after changing Document.Annotations in code the AnnotationsChanged method of the viewer rebuilds it too. |

## Method details

### RebuildComments

Reloads the list from the document of the viewer. The list already follows the viewer, and after changing Document.Annotations in code the AnnotationsChanged method of the viewer rebuilds it too.

```pascal
procedure RebuildComments;
```

```cpp
void __fastcall RebuildComments();
```

