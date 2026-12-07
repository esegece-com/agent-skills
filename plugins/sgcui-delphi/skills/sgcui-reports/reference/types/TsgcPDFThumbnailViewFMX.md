# TsgcPDFThumbnailViewFMX

kind: class
unit: sgcPDF_ViewerFMX

## Properties

| Delphi | Type |
| --- | --- |
| `ItemCount: Integer (read-only)` | `Integer` |
| `Align` |  |
| `Anchors: TAnchors` | `TAnchors` |
| `Enabled: Boolean` | `Boolean` |
| `Height` |  |
| `Margins` |  |
| `PopupMenu` |  |
| `Position` |  |
| `Size` |  |
| `TabOrder: TTabOrder` | `TTabOrder` |
| `Visible: Boolean` | `Boolean` |
| `Width` |  |
| `Viewer: TsgcPDFViewerFMX` | [TsgcPDFViewerFMX](./TsgcPDFViewerFMX.md) |
| `ThumbnailWidth: Integer` | `Integer` |
| `Color: TAlphaColor` | `TAlphaColor` |
| `FontColor: TAlphaColor` | `TAlphaColor` |
| `SelectionColor: TAlphaColor` | `TAlphaColor` |
| `SelectionTextColor: TAlphaColor` | `TAlphaColor` |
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
function GetItemRect(AIndex: Integer): TRectF;
function ItemAtPos(X, Y: Single): Integer;
procedure RenderVisibleThumbnails;
function CachedThumbnailCount: Integer;
```

