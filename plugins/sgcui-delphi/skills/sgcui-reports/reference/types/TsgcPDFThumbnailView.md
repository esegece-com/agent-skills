# TsgcPDFThumbnailView

kind: class
unit: sgcPDF_ViewerVCL

## Overview

**TsgcPDFThumbnailView** (unit sgcPDF_ViewerVCL) shows a scrollable column of page thumbnails for a TsgcPDFViewerControl. Click a thumbnail to go to that page. The current page is highlighted, and thumbnails are rendered on demand and cached.

| Member | Description |
| --- | --- |
| Viewer: TsgcPDFViewerControl | The viewer whose document is shown. The thumbnails follow its document and current page. |
| ThumbnailWidth: Integer | Width of a thumbnail in pixels. Default 120. |
| ItemCount | Number of thumbnails (pages). |
| GetItemRect(AIndex): TRect, ItemAtPos(X, Y): Integer | Layout of the thumbnails in client coordinates. |
| RenderVisibleThumbnails, CachedThumbnailCount | Rendering and cache control. |

The usual VCL properties (Align, Color, Font, PopupMenu...) and OnClick, OnMouseDown and OnResize are published. See the example in TsgcPDFViewerControl.

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `ItemCount: Integer (read-only)` | `Integer` | Number of thumbnails (pages). |
| `Align` |  |  |
| `Anchors: TAnchors` | `TAnchors` |  |
| `Color` |  |  |
| `Constraints: TSizeConstraints` | `TSizeConstraints` |  |
| `Enabled: Boolean` | `Boolean` |  |
| `Font: TFont` | `TFont` |  |
| `ParentColor: Boolean` | `Boolean` |  |
| `ParentFont: Boolean` | `Boolean` |  |
| `PopupMenu` |  |  |
| `TabOrder: TTabOrder` | `TTabOrder` |  |
| `TabStop: Boolean` | `Boolean` |  |
| `Visible: Boolean` | `Boolean` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |  |
| `ParentBiDiMode: Boolean` | `Boolean` |  |
| `Viewer: TsgcPDFViewerControl` | [TsgcPDFViewerControl](./TsgcPDFViewerControl.md) | The viewer whose document is shown. The thumbnails follow its document and current page. |
| `ThumbnailWidth: Integer` | `Integer` | Width of a thumbnail in pixels. Default 120. |
| `SelectionColor: TColor` | `TColor` |  |
| `SelectionTextColor: TColor` | `TColor` |  |
| `SelectionStyle: TsgcPDFThumbnailSelectionStyle` | [TsgcPDFThumbnailSelectionStyle](./TsgcPDFThumbnailSelectionStyle.md) |  |
| `SelectionBorderWidth: Integer` | `Integer` |  |
| `UseUITheme: Boolean` | `Boolean` |  |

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

| Methods | Description |
| --- | --- |
| `GetItemRect` | Layout of the thumbnails in client coordinates. |
| `ItemAtPos` | Layout of the thumbnails in client coordinates. |
| `RenderVisibleThumbnails` | Rendering and cache control. |
| `CachedThumbnailCount` | Rendering and cache control. |

## Method details

### GetItemRect

Layout of the thumbnails in client coordinates.

```pascal
function GetItemRect(AIndex: Integer): TRect;
```

```cpp
TRect __fastcall GetItemRect(int AIndex);
```

### ItemAtPos

Layout of the thumbnails in client coordinates.

```pascal
function ItemAtPos(X, Y: Integer): Integer;
```

```cpp
int __fastcall ItemAtPos(int X, int Y);
```

### RenderVisibleThumbnails

Rendering and cache control.

```pascal
procedure RenderVisibleThumbnails;
```

```cpp
void __fastcall RenderVisibleThumbnails();
```

### CachedThumbnailCount

Rendering and cache control.

```pascal
function CachedThumbnailCount: Integer;
```

```cpp
int __fastcall CachedThumbnailCount();
```

