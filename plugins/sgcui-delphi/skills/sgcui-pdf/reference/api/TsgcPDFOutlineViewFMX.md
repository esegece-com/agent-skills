# TsgcPDFOutlineViewFMX

unit: sgcPDF_ViewerFMX

Add `sgcPDF_ViewerFMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Viewer: TsgcPDFViewerFMX` | [TsgcPDFViewerFMX](../types/TsgcPDFViewerFMX.md) | `__property TsgcPDFViewerFMX * Viewer;` | The viewer to follow. The tree is rebuilt when the viewer loads another document. |
| `UseUITheme: Boolean` | `Boolean` | `__property bool UseUITheme;` |  |

## Methods

Delphi

```pascal
procedure RebuildOutline;
procedure NavigateToNode(ANode: TTreeViewItem);
```

C++Builder

```cpp
void __fastcall RebuildOutline();
void __fastcall NavigateToNode(TTreeViewItem * ANode);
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
procedure NavigateToNode(ANode: TTreeViewItem);
```

```cpp
void __fastcall NavigateToNode(TTreeViewItem * ANode);
```

