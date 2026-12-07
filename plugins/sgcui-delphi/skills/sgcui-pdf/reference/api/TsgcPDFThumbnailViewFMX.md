# TsgcPDFThumbnailViewFMX

unit: sgcPDF_ViewerFMX

Add `sgcPDF_ViewerFMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `ItemCount: Integer (read-only)` | `Integer` | `__property int ItemCount /* read-only */;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `Height` |  | `__property Height;` |
| `Margins` |  | `__property Margins;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `Position` |  | `__property Position;` |
| `Size` |  | `__property Size;` |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
| `Width` |  | `__property Width;` |
| `Viewer: TsgcPDFViewerFMX` | [TsgcPDFViewerFMX](../types/TsgcPDFViewerFMX.md) | `__property TsgcPDFViewerFMX * Viewer;` |
| `ThumbnailWidth: Integer` | `Integer` | `__property int ThumbnailWidth;` |
| `Color: TAlphaColor` | `TAlphaColor` | `__property TAlphaColor Color;` |
| `FontColor: TAlphaColor` | `TAlphaColor` | `__property TAlphaColor FontColor;` |
| `SelectionColor: TAlphaColor` | `TAlphaColor` | `__property TAlphaColor SelectionColor;` |
| `SelectionTextColor: TAlphaColor` | `TAlphaColor` | `__property TAlphaColor SelectionTextColor;` |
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
function GetItemRect(AIndex: Integer): TRectF;
function ItemAtPos(X, Y: Single): Integer;
procedure RenderVisibleThumbnails;
function CachedThumbnailCount: Integer;
```

C++Builder

```cpp
TRectF __fastcall GetItemRect(int AIndex);
int __fastcall ItemAtPos(float X, float Y);
void __fastcall RenderVisibleThumbnails();
int __fastcall CachedThumbnailCount();
```

