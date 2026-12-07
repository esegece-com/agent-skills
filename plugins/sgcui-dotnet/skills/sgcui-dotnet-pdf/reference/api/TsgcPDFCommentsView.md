# TsgcPDFCommentsView

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF.WinForms
host: WinForms
delphi: TsgcPDFCommentsView, TsgcPDFCommentsViewFMX (unit sgcPDF_ViewerVCL)

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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

```csharp
void CreateCommentsPanel()
{
  FComments = new TsgcPDFCommentsView();
  FComments.Parent = this;
  FComments.Dock = DockStyle.Right;
  FComments.Width = 280;
  // one flat list instead of the "Page N (count)" groups
  FComments.GroupByPage = false;
  FComments.ShowReplies = true;
  // AfterSelect of the TreeView: OnChange in Delphi
  FComments.AfterSelect += OnCommentChangeEvent;
  // from now on the list follows the document, the annotations and the
  // selection of the viewer
  FComments.Viewer = FViewer;
  // a selected comment is also selected in the viewer, Delete removes it
  FViewer.AnnotationEditing = true;
}

void OnCommentChangeEvent(object Sender, TreeViewEventArgs e)
{
  // null for a page group node
  TsgcPDFAnnotation oAnnot = FComments.SelectedAnnotation;
  if (oAnnot != null)
    StatusLabel.Text = string.Format("{0}, page {1}", oAnnot.Author, oAnnot.PageIndex + 1);
}
```

## Properties

| Property | Type |
| --- | --- |
| `bool GroupByPage { get; set; }` | `bool` |
| `TsgcPDFAnnotation SelectedAnnotation { get; }` | [TsgcPDFAnnotation](../types/TsgcPDFAnnotation.md) |
| `bool ShowReplies { get; set; }` | `bool` |
| `bool UseUITheme { get; set; }` | `bool` |
| `TsgcPDFViewerControl Viewer { get; set; }` | `TsgcPDFViewerControl` |

## Methods

| Method | Returns |
| --- | --- |
| `void RebuildComments()` | `void` |

