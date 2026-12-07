# TsgcPDFThumbnailView

unit: sgcPDF_ViewerVCL

Add `sgcPDF_ViewerVCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `ItemCount: Integer (read-only)` | `Integer` | `__property int ItemCount /* read-only */;` | Number of thumbnails (pages). |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `Color` |  | `__property Color;` |  |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `Font: TFont` | `TFont` | `__property TFont * Font;` |  |
| `ParentColor: Boolean` | `Boolean` | `__property bool ParentColor;` |  |
| `ParentFont: Boolean` | `Boolean` | `__property bool ParentFont;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |  |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |  |
| `Viewer: TsgcPDFViewerControl` | [TsgcPDFViewerControl](../types/TsgcPDFViewerControl.md) | `__property TsgcPDFViewerControl * Viewer;` | The viewer whose document is shown. The thumbnails follow its document and current page. |
| `ThumbnailWidth: Integer` | `Integer` | `__property int ThumbnailWidth;` | Width of a thumbnail in pixels. Default 120. |
| `SelectionColor: TColor` | `TColor` | `__property TColor SelectionColor;` |  |
| `SelectionTextColor: TColor` | `TColor` | `__property TColor SelectionTextColor;` |  |
| `SelectionStyle: TsgcPDFThumbnailSelectionStyle` | [TsgcPDFThumbnailSelectionStyle](../types/TsgcPDFThumbnailSelectionStyle.md) | `__property TsgcPDFThumbnailSelectionStyle SelectionStyle;` |  |
| `SelectionBorderWidth: Integer` | `Integer` | `__property int SelectionBorderWidth;` |  |
| `UseUITheme: Boolean` | `Boolean` | `__property bool UseUITheme;` |  |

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

