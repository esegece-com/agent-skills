# TsgcPDFThumbnailView

kind: class
unit: sgcPDF_ViewerVCL

## Properties

| Delphi | Type |
| --- | --- |
| `ItemCount: Integer (read-only)` | `Integer` |
| `Align` |  |
| `Anchors: TAnchors` | `TAnchors` |
| `Color` |  |
| `Constraints: TSizeConstraints` | `TSizeConstraints` |
| `Enabled: Boolean` | `Boolean` |
| `Font: TFont` | `TFont` |
| `ParentColor: Boolean` | `Boolean` |
| `ParentFont: Boolean` | `Boolean` |
| `PopupMenu` |  |
| `TabOrder: TTabOrder` | `TTabOrder` |
| `TabStop: Boolean` | `Boolean` |
| `Visible: Boolean` | `Boolean` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |
| `ParentBiDiMode: Boolean` | `Boolean` |
| `Viewer: TsgcPDFViewerControl` | [TsgcPDFViewerControl](./TsgcPDFViewerControl.md) |
| `ThumbnailWidth: Integer` | `Integer` |
| `SelectionColor: TColor` | `TColor` |
| `SelectionTextColor: TColor` | `TColor` |
| `SelectionStyle: TsgcPDFThumbnailSelectionStyle` | [TsgcPDFThumbnailSelectionStyle](./TsgcPDFThumbnailSelectionStyle.md) |
| `SelectionBorderWidth: Integer` | `Integer` |
| `UseUITheme: Boolean` | `Boolean` |

## Events

| Delphi | Type |
| --- | --- |
| `OnClick: TNotifyEvent` | `TNotifyEvent` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
function GetItemRect(AIndex: Integer): TRect;
function ItemAtPos(X, Y: Integer): Integer;
procedure RenderVisibleThumbnails;
function CachedThumbnailCount: Integer;
```

