# TsgcPDFCommentsViewFMX

unit: sgcPDF_ViewerFMX

Add `sgcPDF_ViewerFMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `SelectedAnnotation: TsgcPDFAnnotation (read-only)` | [TsgcPDFAnnotation](../types/TsgcPDFAnnotation.md) | `__property TsgcPDFAnnotation * SelectedAnnotation /* read-only */;` |
| `Viewer: TsgcPDFViewerFMX` | [TsgcPDFViewerFMX](../types/TsgcPDFViewerFMX.md) | `__property TsgcPDFViewerFMX * Viewer;` |
| `GroupByPage: Boolean` | `Boolean` | `__property bool GroupByPage;` |
| `ShowReplies: Boolean` | `Boolean` | `__property bool ShowReplies;` |
| `UseUITheme: Boolean` | `Boolean` | `__property bool UseUITheme;` |

## Methods

Delphi

```pascal
procedure RebuildComments;
```

C++Builder

```cpp
void __fastcall RebuildComments();
```

