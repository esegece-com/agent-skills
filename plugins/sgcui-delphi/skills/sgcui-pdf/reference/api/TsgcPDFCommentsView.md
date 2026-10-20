# TsgcPDFCommentsView

unit: sgcPDF_ViewerVCL

Add `sgcPDF_ViewerVCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `SelectedAnnotation: TsgcPDFAnnotation (read-only)` | [TsgcPDFAnnotation](../types/TsgcPDFAnnotation.md) | `__property TsgcPDFAnnotation * SelectedAnnotation /* read-only */;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |
| `BorderStyle` |  | `__property BorderStyle;` |
| `Color` |  | `__property Color;` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `Font: TFont` | `TFont` | `__property TFont * Font;` |
| `HideSelection` |  | `__property HideSelection;` |
| `Indent` |  | `__property Indent;` |
| `Items` |  | `__property Items;` |
| `ParentColor: Boolean` | `Boolean` | `__property bool ParentColor;` |
| `ParentFont: Boolean` | `Boolean` | `__property bool ParentFont;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `ShowButtons` |  | `__property ShowButtons;` |
| `ShowLines` |  | `__property ShowLines;` |
| `ShowRoot` |  | `__property ShowRoot;` |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
| `Viewer: TsgcPDFViewerControl` | [TsgcPDFViewerControl](../types/TsgcPDFViewerControl.md) | `__property TsgcPDFViewerControl * Viewer;` |
| `GroupByPage: Boolean` | `Boolean` | `__property bool GroupByPage;` |
| `ShowReplies: Boolean` | `Boolean` | `__property bool ShowReplies;` |
| `UseUITheme: Boolean` | `Boolean` | `__property bool UseUITheme;` |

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

