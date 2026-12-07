# TsgcPDFOutlineView

unit: sgcPDF_ViewerVCL

Add `sgcPDF_ViewerVCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**TsgcPDFOutlineView** (unit sgcPDF_ViewerVCL) is a tree view that shows the bookmarks (outlines) of the document of a TsgcPDFViewerControl. Selecting a node scrolls the viewer to the bookmark destination.

| Member | Description |
| --- | --- |
| Viewer: TsgcPDFViewerControl | The viewer to follow. The tree is rebuilt when the viewer loads another document. |
| RebuildOutline | Reloads the tree from the document. |
| NavigateToNode(ANode: TTreeNode) | Goes to the destination of a node. |

It descends from TCustomTreeView and publishes the usual tree view properties (Items, Indent, ShowButtons, ShowLines, ShowRoot, HideSelection...) and the OnClick and OnChange events.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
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
| `Viewer: TsgcPDFViewerControl` | [TsgcPDFViewerControl](../types/TsgcPDFViewerControl.md) | `__property TsgcPDFViewerControl * Viewer;` | The viewer to follow. The tree is rebuilt when the viewer loads another document. |
| `UseUITheme: Boolean` | `Boolean` | `__property bool UseUITheme;` |  |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnChange` |  | `__property OnChange;` |

## Methods

Delphi

```pascal
procedure RebuildOutline;
procedure NavigateToNode(ANode: TTreeNode);
```

C++Builder

```cpp
void __fastcall RebuildOutline();
void __fastcall NavigateToNode(TTreeNode * ANode);
```

| Methods | Description |
| --- | --- |
| `RebuildOutline` | Reloads the tree from the document. |
| `NavigateToNode` | Goes to the destination of a node. |

## Method details

### RebuildOutline

Reloads the tree from the document.

```pascal
procedure RebuildOutline;
```

```cpp
void __fastcall RebuildOutline();
```

### NavigateToNode

Goes to the destination of a node.

```pascal
procedure NavigateToNode(ANode: TTreeNode);
```

```cpp
void __fastcall NavigateToNode(TTreeNode * ANode);
```

