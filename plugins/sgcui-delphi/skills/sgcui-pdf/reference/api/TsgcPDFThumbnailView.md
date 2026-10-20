# TsgcPDFThumbnailView

unit: sgcPDF_ViewerVCL

Add `sgcPDF_ViewerVCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `ItemCount: Integer (read-only)` | `Integer` | `__property int ItemCount /* read-only */;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `Color` |  | `__property Color;` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `Font: TFont` | `TFont` | `__property TFont * Font;` |
| `ParentColor: Boolean` | `Boolean` | `__property bool ParentColor;` |
| `ParentFont: Boolean` | `Boolean` | `__property bool ParentFont;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |
| `Viewer: TsgcPDFViewerControl` | [TsgcPDFViewerControl](../types/TsgcPDFViewerControl.md) | `__property TsgcPDFViewerControl * Viewer;` |
| `ThumbnailWidth: Integer` | `Integer` | `__property int ThumbnailWidth;` |
| `SelectionColor: TColor` | `TColor` | `__property TColor SelectionColor;` |
| `SelectionTextColor: TColor` | `TColor` | `__property TColor SelectionTextColor;` |
| `SelectionStyle: TsgcPDFThumbnailSelectionStyle` | [TsgcPDFThumbnailSelectionStyle](../types/TsgcPDFThumbnailSelectionStyle.md) | `__property TsgcPDFThumbnailSelectionStyle SelectionStyle;` |
| `SelectionBorderWidth: Integer` | `Integer` | `__property int SelectionBorderWidth;` |
| `UseUITheme: Boolean` | `Boolean` | `__property bool UseUITheme;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |

## Methods

Delphi

```pascal
function GetItemRect(AIndex: Integer): TRect;
function ItemAtPos(X, Y: Integer): Integer;
procedure RenderVisibleThumbnails;
function CachedThumbnailCount: Integer;
```

C++Builder

```cpp
TRect __fastcall GetItemRect(int AIndex);
int __fastcall ItemAtPos(int X, int Y);
void __fastcall RenderVisibleThumbnails();
int __fastcall CachedThumbnailCount();
```

