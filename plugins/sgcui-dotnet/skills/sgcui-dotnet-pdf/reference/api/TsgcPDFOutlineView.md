# TsgcPDFOutlineView

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF.WinForms
host: WinForms
delphi: TsgcPDFOutlineView (unit sgcPDF_ViewerVCL)

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**TsgcPDFOutlineView** (unit sgcPDF_ViewerVCL) is a tree view that shows the bookmarks (outlines) of the document of a TsgcPDFViewerControl. Selecting a node scrolls the viewer to the bookmark destination.

In .NET, TsgcPDFOutlineView is a Windows Forms TreeView of the esegece.sgcPDF.WinForms package. The WPF and Avalonia viewers have their own outline views, TsgcWpfPDFOutlineView and TsgcAvaloniaPDFOutlineView: TreeView controls with the Viewer property, RebuildOutline and NavigateToItem(TreeViewItem). See TsgcWpfPDFViewer and TsgcAvaloniaPDFViewer.

| Member | Description |
| --- | --- |
| Viewer: TsgcPDFViewerControl | The viewer to follow. The tree is rebuilt when the viewer loads another document. |
| RebuildOutline | Reloads the tree from the document. |
| NavigateToNode(ANode: TTreeNode) | Goes to the destination of a node. |

It descends from TCustomTreeView and publishes the usual tree view properties (Items, Indent, ShowButtons, ShowLines, ShowRoot, HideSelection...) and the OnClick and OnChange events.

## Properties

| Property | Type |
| --- | --- |
| `bool UseUITheme { get; set; }` | `bool` |
| `TsgcPDFViewerControl Viewer { get; set; }` | `TsgcPDFViewerControl` |

## Methods

| Method | Returns |
| --- | --- |
| `void NavigateToNode(TreeNode ANode)` | `void` |
| `void RebuildOutline()` | `void` |

