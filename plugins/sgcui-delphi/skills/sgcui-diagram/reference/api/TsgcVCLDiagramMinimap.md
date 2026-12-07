# TsgcVCLDiagramMinimap

unit: sgcDiagram_VCL

Add `sgcDiagram_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

TsgcVCLDiagramMinimap (unit sgcDiagram_VCL) shows an overview of the whole diagram of a TsgcVCLDiagramView, with the visible part of the view as a rectangle. A click or a drag pans the view, the mouse wheel and the plus and minus keys zoom it, and the arrow keys pan it. The minimap is part of every edition.

### Example

```pascal
uses
  Vcl.Controls, sgcDiagram_VCL;

procedure TfrmMain.FormCreate(Sender: TObject);
var
  oMinimap: TsgcVCLDiagramMinimap;
begin
  oMinimap := TsgcVCLDiagramMinimap.Create(Self);
  oMinimap.Parent := pnlRight;
  oMinimap.Align := alBottom;
  oMinimap.Height := 160;
  oMinimap.View := sgcDiagramView1;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Model: TsgcDiagramMinimapModel (read-only)` | [TsgcDiagramMinimapModel](../types/TsgcDiagramMinimapModel.md) | `__property TsgcDiagramMinimapModel * Model /* read-only */;` | Public. The TsgcDiagramMinimapModel behind the control: the cached image of the diagram, the transforms between the minimap and the world, and the pointer and key handling. |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` | True by default, so the keyboard reaches the minimap. |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `View: TsgcVCLDiagramView` | [TsgcVCLDiagramView](../types/TsgcVCLDiagramView.md) | `__property TsgcVCLDiagramView * View;` | The diagram view it shows and controls. One view can have several minimaps. |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` | The highest repaint rate of the control. |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |  |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |  |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |  |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |  |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |  |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |

## Methods

Delphi

```pascal
function AccessibleText: string;
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
UnicodeString __fastcall AccessibleText();
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TPoint __fastcall ClientToLogical(const TPoint &aPoint);
TRect __fastcall LogicalToClient(const TRect &aRect);
TsgcUIAccElement * __fastcall GetAccRoot();
```

| Methods | Description |
| --- | --- |
| `AccessibleText` | The viewport as screen readers read it, for example 'Viewport 20% to 60% horizontally, 0% to 45% vertically'. |

## Method details

### AccessibleText

The viewport as screen readers read it, for example 'Viewport 20% to 60% horizontally, 0% to 45% vertically'.

```pascal
function AccessibleText: string;
```

```cpp
UnicodeString __fastcall AccessibleText();
```

