# TsgcFMXStatusBar

unit: sgcToolbar_FMX

Add `sgcToolbar_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcToolbar_FMX (Delphi XE6 or later)

**TsgcFMXStatusBar** is the FireMonkey status bar with the same properties, methods and events as TsgcVCLStatusBar. It is aligned to the bottom by default. The thread-safe setters queue the repaint to the main thread. The size grip is drawn, but it does not resize the form. It never takes the keyboard focus (CanFocus is False), and on Windows screen readers read it and its panels.

### Example

The status bar part of the FireMonkey quick start: a spring text panel and a progress panel.

```pascal
uses
  System.Classes, FMX.Forms, FMX.Types, FMX.Memo,
  sgcUICore_Theme, sgcToolbar_Model, sgcToolbar_FMX;

procedure TMainForm.CreateBars;
var
  oItem: TsgcToolbarItem;
  oPanel: TsgcStatusBarPanel;
begin
  // the toolbar, aligned to the top by default; its height follows ButtonSize
  Toolbar := TsgcFMXToolbar.Create(Self);
  Toolbar.Parent := Self;
  Toolbar.Theme := utDark;
  Toolbar.OnItemClick := ToolbarItemClick;
  oItem := Toolbar.Items.Add;
  oItem.Caption := 'Open';
  oItem.Glyph := 'O';
  oItem := Toolbar.Items.Add;
  oItem.Kind := tikToggle;
  oItem.Caption := 'Wrap';
  oItem.Glyph := 'W';

  // the status bar, aligned to the bottom by default
  StatusBar := TsgcFMXStatusBar.Create(Self);
  StatusBar.Parent := Self;
  StatusBar.Theme := utDark;
  oPanel := StatusBar.Panels.Add;
  oPanel.Spring := True;
  oPanel.Text := 'Ready';
  oPanel := StatusBar.Panels.Add;
  oPanel.Kind := spkProgress;
  oPanel.Width := 120;

  Memo := TMemo.Create(Self);
  Memo.Parent := Self;
  Memo.Align := TAlignLayout.Client;
end;

procedure TMainForm.ToolbarItemClick(Sender: TObject; aItem: TsgcToolbarItem);
begin
  if aItem.Kind = tikToggle then
    Memo.WordWrap := aItem.Down
  else
    StatusBar.SetPanelText(0, aItem.Caption + ' clicked');
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Model: TsgcStatusBarModel (read-only)` | [TsgcStatusBarModel](../types/TsgcStatusBarModel.md) | `__property TsgcStatusBarModel * Model /* read-only */;` | The model of the bar. See TsgcStatusBarModel. |
| `Panels: TsgcStatusBarPanels` | [TsgcStatusBarPanels](../types/TsgcStatusBarPanels.md) | `__property TsgcStatusBarPanels * Panels;` | The panels, from left to right. See TsgcStatusBarPanels. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | utDefault (default, follows the application theme), utLight, utDark or utCustom, which uses the light colours. The indicator colours follow the theme. |
| `SizeGrip: Boolean` | `Boolean` | `__property bool SizeGrip;` | Draws the size grip at the right end. FireMonkey has no non client hit test, so the grip does not resize the form. Default True. See Size grip. |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` | Colour of the progress bars, as $AARRGGBB. 0 (default) uses the accent of the theme. |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `Cursor: TCursor` | `TCursor` | `__property TCursor Cursor;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `Locked: Boolean` | `Boolean` | `__property bool Locked;` |  |
| `Height` |  | `__property Height;` | Height of the bar, 24 logical pixels by default. |
| `HitTest` |  | `__property HitTest;` |  |
| `Margins` |  | `__property Margins;` |  |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` | The frame pacing limit of the sgcUICore control base. |
| `Opacity` |  | `__property Opacity;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `Position` |  | `__property Position;` |  |
| `Size` |  | `__property Size;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `Width` |  | `__property Width;` |  |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |  |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |  |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |  |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |  |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |  |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |  |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |  |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |  |
| `OnMouseEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseEnter;` |  |
| `OnMouseLeave: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseLeave;` |  |
| `OnPanelClick: TsgcStatusBarPanelEvent` | [TsgcStatusBarPanelEvent](../types/TsgcStatusBarPanelEvent.md) | `__property TsgcStatusBarPanelEvent OnPanelClick;` | A panel was clicked or tapped. aPanel is the panel. |
| `OnPainting` |  | `__property OnPainting;` |  |
| `OnPaint` |  | `__property OnPaint;` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |  |

## Methods

Delphi

```pascal
function PanelAtPos(X, Y: Single): Integer;
function PanelRect(aIndex: Integer): TRectF;
function GripRect: TRectF;
procedure SetPanelText(aIndex: Integer; const aText: string);
procedure SetProgress(aIndex: Integer; aValue: Integer);
procedure SetIndicator(aIndex: Integer; aState: TsgcStatusIndicatorState);
procedure SetPanelVisible(aIndex: Integer; aValue: Boolean);
class function DetectPixelOrder(var aData: TBitmapData): TsgcUIFMXPixelOrder;
class procedure CopyToBitmapData(aRasterizer: TsgcUIRasterizer; var aData: TBitmapData);
procedure ContentChanged;
procedure OverlayChanged;
function ResolvedBiDiMode: TBiDiMode;
function LogicalPoint(X, Y: Single): TPointF;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
int __fastcall PanelAtPos(float X, float Y);
TRectF __fastcall PanelRect(int aIndex);
TRectF __fastcall GripRect();
void __fastcall SetPanelText(int aIndex, const UnicodeString aText);
void __fastcall SetProgress(int aIndex, int aValue);
void __fastcall SetIndicator(int aIndex, TsgcStatusIndicatorState aState);
void __fastcall SetPanelVisible(int aIndex, bool aValue);
static TsgcUIFMXPixelOrder __fastcall DetectPixelOrder(TBitmapData &aData);
static void __fastcall CopyToBitmapData(TsgcUIRasterizer * aRasterizer, TBitmapData &aData);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TBiDiMode __fastcall ResolvedBiDiMode();
TPointF __fastcall LogicalPoint(float X, float Y);
TsgcUIAccElement * __fastcall GetAccRoot();
```

| Methods | Description |
| --- | --- |
| `PanelAtPos` | The index of the panel at a point of the control, or -1. |
| `PanelRect` | The rectangle of a panel in control coordinates. |
| `GripRect` | The rectangle of the size grip, empty when SizeGrip is False. |
| `SetPanelText` | Sets the Text of a panel. Thread-safe, an invalid index is ignored. See Thread-safe updates. |
| `SetProgress` | Sets the Progress (0 to 100) of a panel. Thread-safe. |
| `SetIndicator` | Sets the IndicatorState of a panel. Thread-safe. |
| `SetPanelVisible` | Shows or hides a panel. Thread-safe. |

## Method details

### PanelAtPos

The index of the panel at a point of the control, or -1.

```pascal
function PanelAtPos(X, Y: Single): Integer;
```

```cpp
int __fastcall PanelAtPos(float X, float Y);
```

**Returns:** Integer

### PanelRect

The rectangle of a panel in control coordinates.

```pascal
function PanelRect(aIndex: Integer): TRectF;
```

```cpp
TRectF __fastcall PanelRect(int aIndex);
```

**Returns:** TRectF

### GripRect

The rectangle of the size grip, empty when SizeGrip is False.

```pascal
function GripRect: TRectF;
```

```cpp
TRectF __fastcall GripRect();
```

**Returns:** TRectF

### SetPanelText

Sets the Text of a panel. Thread-safe, an invalid index is ignored. See Thread-safe updates.

```pascal
procedure SetPanelText(aIndex: Integer; const aText: string);
```

```cpp
void __fastcall SetPanelText(int aIndex, const UnicodeString aText);
```

### SetProgress

Sets the Progress (0 to 100) of a panel. Thread-safe.

```pascal
procedure SetProgress(aIndex: Integer; aValue: Integer);
```

```cpp
void __fastcall SetProgress(int aIndex, int aValue);
```

### SetIndicator

Sets the IndicatorState of a panel. Thread-safe.

```pascal
procedure SetIndicator(aIndex: Integer; aState: TsgcStatusIndicatorState);
```

```cpp
void __fastcall SetIndicator(int aIndex, TsgcStatusIndicatorState aState);
```

### SetPanelVisible

Shows or hides a panel. Thread-safe.

```pascal
procedure SetPanelVisible(aIndex: Integer; aValue: Boolean);
```

```cpp
void __fastcall SetPanelVisible(int aIndex, bool aValue);
```

