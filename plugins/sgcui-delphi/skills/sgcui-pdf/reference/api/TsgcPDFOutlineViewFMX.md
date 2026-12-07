# TsgcPDFOutlineViewFMX

unit: sgcPDF_ViewerFMX

Add `sgcPDF_ViewerFMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Viewer: TsgcPDFViewerFMX` | [TsgcPDFViewerFMX](../types/TsgcPDFViewerFMX.md) | `__property TsgcPDFViewerFMX * Viewer;` |
| `UseUITheme: Boolean` | `Boolean` | `__property bool UseUITheme;` |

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

