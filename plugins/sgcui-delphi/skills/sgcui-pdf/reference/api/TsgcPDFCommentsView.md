# TsgcPDFCommentsView

unit: sgcPDF_ViewerVCL

Add `sgcPDF_ViewerVCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**TsgcPDFCommentsView** (unit sgcPDF_ViewerVCL) is a tree view that lists the comments of the document of a TsgcPDFViewerControl, like the comments panel of a PDF reader. Every annotation is listed except form fields, links and popups.

| Member | Description |
| --- | --- |
| Viewer: TsgcPDFViewerControl | The viewer to follow. The list is rebuilt when the viewer loads or closes a document and when its annotations change. |
| GroupByPage: Boolean | Lists the comments under one node per page, with the text Page N (count). When False, the comments form one flat list in page order. Default True. |
| ShowReplies: Boolean | Shows the replies of a comment as its child nodes. When False, only the top level comments are listed. Default True. |
| RebuildComments | Reloads the list from the document of the viewer. The list already follows the viewer, and after changing Document.Annotations in code the AnnotationsChanged method of the viewer rebuilds it too. |
| SelectedAnnotation: TsgcPDFAnnotation | Read only. The annotation of the selected node, nil when no node or a page node is selected. |

Each node reads `Author, date: contents`. The contents are shown on one line, and long texts are cut at 120 characters. When the contents are empty, the type of the annotation is shown instead, such as Highlight or Stamp (Approved). An annotation without author shows (no author), and the date is left out when the annotation has none.

- Selecting a node scrolls the viewer to the annotation with GotoAnnotation. While AnnotationEditing of the viewer is True, the annotation is also selected in the viewer.
- A double click opens the popup of the annotation.
- The Delete key deletes the selected annotation and its replies while AnnotationEditing of the viewer is True. OnAnnotationDelete of the viewer can refuse it.
- When the user selects an annotation in the viewer, its node is selected in the list.

It descends from TCustomTreeView and publishes the usual tree view properties (Items, Indent, ShowButtons, ShowLines, ShowRoot, HideSelection...) and the OnClick and OnChange events. The tree is read only, and HideSelection is False by default so that the selected comment stays visible.

### Example: Comments Panel

```pascal
procedure TMainForm.CreateCommentsPanel;
begin
  FComments := TsgcPDFCommentsView.Create(Self);
  FComments.Parent := Self;
  FComments.Align := alRight;
  FComments.Width := 280;
  // one flat list instead of the "Page N (count)" groups
  FComments.GroupByPage := False;
  FComments.ShowReplies := True;
  FComments.OnChange := OnCommentChangeEvent;
  // from now on the list follows the document, the annotations and the
  // selection of the viewer
  FComments.Viewer := FViewer;
  // a selected comment is also selected in the viewer, Delete removes it
  FViewer.AnnotationEditing := True;
end;

procedure TMainForm.OnCommentChangeEvent(Sender: TObject; Node: TTreeNode);
var
  oAnnot: TsgcPDFAnnotation;
begin
  // nil for a page group node
  oAnnot := FComments.SelectedAnnotation;
  if oAnnot <> nil then
    StatusBar.SimpleText := Format('%s, page %d', [oAnnot.Author,
      oAnnot.PageIndex + 1]);
end;
```

```cpp
void __fastcall TMainForm::CreateCommentsPanel()
{
  FComments = new TsgcPDFCommentsView(this);
  FComments->Parent = this;
  FComments->Align = alRight;
  FComments->Width = 280;
  // one flat list instead of the "Page N (count)" groups
  FComments->GroupByPage = false;
  FComments->ShowReplies = true;
  FComments->OnChange = OnCommentChangeEvent;
  // from now on the list follows the document, the annotations and the
  // selection of the viewer
  FComments->Viewer = FViewer;
  // a selected comment is also selected in the viewer, Delete removes it
  FViewer->AnnotationEditing = true;
}

void __fastcall TMainForm::OnCommentChangeEvent(TObject *Sender, TTreeNode *Node)
{
  // NULL for a page group node
  TsgcPDFAnnotation *oAnnot = FComments->SelectedAnnotation;
  if (oAnnot != NULL)
    StatusBar->SimpleText = Format("%s, page %d",
      ARRAYOFCONST((String(oAnnot->Author), oAnnot->PageIndex + 1)));
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `SelectedAnnotation: TsgcPDFAnnotation (read-only)` | [TsgcPDFAnnotation](../types/TsgcPDFAnnotation.md) | `__property TsgcPDFAnnotation * SelectedAnnotation /* read-only */;` | Read only. The annotation of the selected node, nil when no node or a page node is selected. |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |  |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |  |
| `BorderStyle` |  | `__property BorderStyle;` |  |
| `Color` |  | `__property Color;` |  |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `Font: TFont` | `TFont` | `__property TFont * Font;` |  |
| `HideSelection` |  | `__property HideSelection;` |  |
| `Indent` |  | `__property Indent;` |  |
| `Items` |  | `__property Items;` |  |
| `ParentColor: Boolean` | `Boolean` | `__property bool ParentColor;` |  |
| `ParentFont: Boolean` | `Boolean` | `__property bool ParentFont;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `ShowButtons` |  | `__property ShowButtons;` |  |
| `ShowLines` |  | `__property ShowLines;` |  |
| `ShowRoot` |  | `__property ShowRoot;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `Viewer: TsgcPDFViewerControl` | [TsgcPDFViewerControl](../types/TsgcPDFViewerControl.md) | `__property TsgcPDFViewerControl * Viewer;` | The viewer to follow. The list is rebuilt when the viewer loads or closes a document and when its annotations change. |
| `GroupByPage: Boolean` | `Boolean` | `__property bool GroupByPage;` | Lists the comments under one node per page, with the text Page N (count). When False, the comments form one flat list in page order. Default True. |
| `ShowReplies: Boolean` | `Boolean` | `__property bool ShowReplies;` | Shows the replies of a comment as its child nodes. When False, only the top level comments are listed. Default True. |
| `UseUITheme: Boolean` | `Boolean` | `__property bool UseUITheme;` |  |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnChange` |  | `__property OnChange;` |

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

