# TsgcVCLStatusBar

unit: sgcToolbar_VCL

Add `sgcToolbar_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcToolbar_VCL

**TsgcVCLStatusBar** is the VCL status bar, Windows only. It is aligned to the bottom by default and shows its Panels: text panels, progress panels and indicator panels, fixed, AutoSize or Spring. It shows the Hint of the panel under the mouse and its size grip resizes the form. Any thread can update the panels with the four thread-safe setters. It is not a tab stop and never takes the keyboard focus, and screen readers read it and its panels, see Keyboard.

### Example

The example is a method of a VCL form with a **Toolbar** (TsgcVCLToolbar), a **StatusBar** (TsgcVCLStatusBar) and a **Memo** (TMemo).

```pascal
procedure TFeatureForm.StatusBarEvents;
begin
  StatusBar.ShowHint := True;          // shows the Hint of the panel under the mouse
  StatusBar.OnPanelClick := StatusPanelClick;
end;

procedure TFeatureForm.StatusPanelClick(Sender: TObject;
  aPanel: TsgcStatusBarPanel);
begin
  if aPanel.Kind = spkIndicator then
    ShowMessage(aPanel.Text);
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Model: TsgcStatusBarModel (read-only)` | [TsgcStatusBarModel](../types/TsgcStatusBarModel.md) | `__property TsgcStatusBarModel * Model /* read-only */;` | The model of the bar. See TsgcStatusBarModel. |
| `Panels: TsgcStatusBarPanels` | [TsgcStatusBarPanels](../types/TsgcStatusBarPanels.md) | `__property TsgcStatusBarPanels * Panels;` | The panels, from left to right. See TsgcStatusBarPanels. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | utDefault (default, follows the application theme), utLight, utDark or utCustom, which uses the light colours. The indicator colours follow the theme. |
| `SizeGrip: Boolean` | `Boolean` | `__property bool SizeGrip;` | Draws the size grip at the right end. It resizes the parent form when the form has a sizeable border and is not maximized. Default True. See Size grip. |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` | Colour of the progress bars, as $AARRGGBB. 0 (default) uses the accent of the theme. |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `Height` |  | `__property Height;` | Height of the bar, 24 logical pixels by default. |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` | The frame pacing limit of the sgcUICore control base. |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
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
| `OnContextPopup: TContextPopupEvent` | `TContextPopupEvent` | `__property TContextPopupEvent OnContextPopup;` |  |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |  |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |  |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |  |
| `OnPanelClick: TsgcStatusBarPanelEvent` | [TsgcStatusBarPanelEvent](../types/TsgcStatusBarPanelEvent.md) | `__property TsgcStatusBarPanelEvent OnPanelClick;` | A panel was clicked or tapped. aPanel is the panel. |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |  |

## Methods

Delphi

```pascal
function PanelAtPos(X, Y: Integer): Integer;
function PanelRect(aIndex: Integer): TRect;
function GripRect: TRect;
procedure SetPanelText(aIndex: Integer; const aText: string);
procedure SetProgress(aIndex: Integer; aValue: Integer);
procedure SetIndicator(aIndex: Integer; aState: TsgcStatusIndicatorState);
procedure SetPanelVisible(aIndex: Integer; aValue: Boolean);
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
int __fastcall PanelAtPos(int X, int Y);
TRect __fastcall PanelRect(int aIndex);
TRect __fastcall GripRect();
void __fastcall SetPanelText(int aIndex, const UnicodeString aText);
void __fastcall SetProgress(int aIndex, int aValue);
void __fastcall SetIndicator(int aIndex, TsgcStatusIndicatorState aState);
void __fastcall SetPanelVisible(int aIndex, bool aValue);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TPoint __fastcall ClientToLogical(const TPoint &aPoint);
TRect __fastcall LogicalToClient(const TRect &aRect);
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
function PanelAtPos(X, Y: Integer): Integer;
```

```cpp
int __fastcall PanelAtPos(int X, int Y);
```

**Returns:** Integer

### PanelRect

The rectangle of a panel in control coordinates.

```pascal
function PanelRect(aIndex: Integer): TRect;
```

```cpp
TRect __fastcall PanelRect(int aIndex);
```

**Returns:** TRect

### GripRect

The rectangle of the size grip, empty when SizeGrip is False.

```pascal
function GripRect: TRect;
```

```cpp
TRect __fastcall GripRect();
```

**Returns:** TRect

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

