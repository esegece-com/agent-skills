# TsgcNavigationBreadcrumbModel

kind: class
unit: sgcNavigation_Breadcrumb

## Overview

**Unit:** sgcNavigation_Breadcrumb

**TsgcNavigationBreadcrumbModel** is the framework neutral breadcrumb bar: the segments, Path, the link to a navigation model, the layout, the hit test and the segment actions with their events. **TsgcNavigationBreadcrumbController** in the same unit holds the mouse and keyboard rules, the chevron and overflow lists and the edit mode. Every breadcrumb control owns one model and one controller. The model is used from the main thread.

**Layout**

Every segment is a button with an optional icon and a caption, followed by a slot with the chevron when HasChildren is True, else a separator (not after the last segment). When the segments do not fit, the leading ones are folded into the overflow button ('...') at the left. The last segment always stays visible and its caption is shortened when even it does not fit. The free space after the last segment is the edit area.

**Events**

OnChange, OnSegmentClick(Sender, aIndex), OnGetChildren(Sender, aSegment, aList), OnListItemClick(Sender, aSegmentIndex, aItemIndex) and OnPathEdit(Sender, aText, aAccept).

### Controller

**TsgcNavigationBreadcrumbController**.Create(aModel, aHost) takes an IsgcNavigationBreadcrumbHost (Invalidate, ShowList, BeginEdit, EndEdit, NotifyAcc). KeyDown(aKey, aShift, aRightToLeft) moves the focus with Left, Right, Home and End, activates with Enter, opens the list of the focused chevron or overflow button with Down or Alt+Down, and begins the edit with F4 or Ctrl+L. OpenChildren, OpenOverflow, ListItemClick, BeginEdit, EndEdit and CancelEdit are the same actions in code. BeginEdit returns False without the Registered edition.

### Example

```pascal
uses
  SysUtils, sgcNavigation_Model, sgcNavigation_Breadcrumb;

procedure TestBreadcrumb(aTree: TsgcNavigationModel);
var
  oModel: TsgcNavigationBreadcrumbModel;
begin
  oModel := TsgcNavigationBreadcrumbModel.Create;
  try
    oModel.PathDelimiter := ' / ';
    oModel.NavigationModel := aTree;
    oModel.UpdateFromNavigation;
    WriteLn(oModel.Path);
    oModel.NavigationModel := nil;
  finally
    oModel.Free;
  end;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `HotIndex: Integer (read-only)` | `Integer` |  |
| `HotKind: TsgcNavigationBreadcrumbHitKind (read-only)` | [TsgcNavigationBreadcrumbHitKind](./TsgcNavigationBreadcrumbHitKind.md) |  |
| `PressedIndex: Integer (read-only)` | `Integer` |  |
| `PressedKind: TsgcNavigationBreadcrumbHitKind (read-only)` | [TsgcNavigationBreadcrumbHitKind](./TsgcNavigationBreadcrumbHitKind.md) |  |
| `FocusedIndex: Integer` | `Integer` | The segment the keyboard is on, CS_NAVIGATION_BREADCRUMB_OVERFLOW (-2) for the overflow button, or -1. |
| `ShowFocus: Boolean` | `Boolean` |  |
| `OverflowCount: Integer (read-only)` | `Integer` | The leading segments folded into the overflow button by the last Layout, and the button. |
| `OverflowRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) | The leading segments folded into the overflow button by the last Layout, and the button. |
| `LayoutWidth: Integer (read-only)` | `Integer` |  |
| `LayoutHeight: Integer (read-only)` | `Integer` |  |
| `LayoutScale: Double (read-only)` | `Double` |  |
| `Path: string` | `string` | The captions joined by PathDelimiter. Setting it splits the text into new segments. |
| `NavigationModel: TsgcNavigationModel` | [TsgcNavigationModel](./TsgcNavigationModel.md) | A TsgcNavigationModel, not owned. The segments follow its selected item and the ancestors of the item (ParentOf), and a segment lists the items one level below it. The host clears it before the navigation model is freed. Each segment then has the item in its ItemIndex. |
| `Segments: TsgcNavigationBreadcrumbSegments` | [TsgcNavigationBreadcrumbSegments](./TsgcNavigationBreadcrumbSegments.md) | Published, see TsgcVCLNavigationBreadcrumb. |
| `PathDelimiter: string` | `string` | Published, see TsgcVCLNavigationBreadcrumb. |
| `AutoTruncate: Boolean` | `Boolean` | Published, see TsgcVCLNavigationBreadcrumb. |
| `ShowRootIcon: Boolean` | `Boolean` | Published, see TsgcVCLNavigationBreadcrumb. |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) | Published, see TsgcVCLNavigationBreadcrumb. |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | Published, see TsgcVCLNavigationBreadcrumb. |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |
| `OnSegmentClick: TsgcNavigationBreadcrumbSegmentEvent` | [TsgcNavigationBreadcrumbSegmentEvent](./TsgcNavigationBreadcrumbSegmentEvent.md) |
| `OnGetChildren: TsgcNavigationBreadcrumbChildrenEvent` | [TsgcNavigationBreadcrumbChildrenEvent](./TsgcNavigationBreadcrumbChildrenEvent.md) |
| `OnPathEdit: TsgcNavigationBreadcrumbPathEditEvent` | [TsgcNavigationBreadcrumbPathEditEvent](./TsgcNavigationBreadcrumbPathEditEvent.md) |
| `OnListItemClick: TsgcNavigationBreadcrumbListItemEvent` | [TsgcNavigationBreadcrumbListItemEvent](./TsgcNavigationBreadcrumbListItemEvent.md) |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function GetNamePath: string;
procedure Layout(aWidth, aHeight: Integer; aScale: Double = 1; aCanvas: TsgcUICanvas = nil);
function HitTest(aX, aY: Double): TsgcNavigationBreadcrumbHit;
procedure UpdateFromNavigation;
procedure GetChildren(aSegment: Integer; aList: TStrings);
procedure GetOverflowSegments(aList: TStrings);
function ClickSegment(aIndex: Integer): Boolean;
procedure ListItemClick(aSegmentIndex, aItemIndex: Integer; aItems: TStrings);
procedure ApplyPath(const aPath: string);
function EditPath(const aText: string): Boolean;
function IsFocusable(aIndex: Integer): Boolean;
function NextFocusable(aIndex: Integer): Integer;
function PrevFocusable(aIndex: Integer): Integer;
function FirstFocusable: Integer;
function LastFocusable: Integer;
procedure SetHot(aIndex: Integer; aKind: TsgcNavigationBreadcrumbHitKind);
procedure SetPressed(aIndex: Integer; aKind: TsgcNavigationBreadcrumbHitKind);
function GetAccent: TsgcUIColor;
```

| Methods | Description |
| --- | --- |
| `Layout` | Syncs the segments with NavigationModel, then lays them out in device pixels. |
| `HitTest` | Kind is bkNone, bkSegment, bkChevron, bkOverflow or bkEditArea, Index the segment. |
| `UpdateFromNavigation` | Rebuilds the segments from the linked model. The hosts call it on every change of the bar. |
| `GetChildren` | The linked items one level below the segment (Objects[] is the item index), then OnGetChildren. |
| `GetOverflowSegments` | The captions of the folded segments. |
| `ClickSegment` | When linked, selects the item of the segment. Else with AutoTruncate removes the segments after it. Then fires OnSegmentClick. |
| `ApplyPath` | Sets Path and, when linked, selects the item with that path. |
| `EditPath` | A committed edit: OnPathEdit, then ApplyPath. False when refused. |

## Method details

### Layout

Syncs the segments with NavigationModel, then lays them out in device pixels.

```pascal
procedure Layout(aWidth, aHeight: Integer; aScale: Double = 1; aCanvas: TsgcUICanvas = nil);
```

```cpp
void __fastcall Layout(int aWidth, int aHeight, double aScale = 1, TsgcUICanvas * aCanvas = nil);
```

### HitTest

Kind is bkNone, bkSegment, bkChevron, bkOverflow or bkEditArea, Index the segment.

```pascal
function HitTest(aX, aY: Double): TsgcNavigationBreadcrumbHit;
```

```cpp
TsgcNavigationBreadcrumbHit __fastcall HitTest(double aX, double aY);
```

### UpdateFromNavigation

Rebuilds the segments from the linked model. The hosts call it on every change of the bar.

```pascal
procedure UpdateFromNavigation;
```

```cpp
void __fastcall UpdateFromNavigation();
```

### GetChildren

The linked items one level below the segment (Objects[] is the item index), then OnGetChildren.

```pascal
procedure GetChildren(aSegment: Integer; aList: TStrings);
```

```cpp
void __fastcall GetChildren(int aSegment, TStrings * aList);
```

### GetOverflowSegments

The captions of the folded segments.

```pascal
procedure GetOverflowSegments(aList: TStrings);
```

```cpp
void __fastcall GetOverflowSegments(TStrings * aList);
```

### ClickSegment

When linked, selects the item of the segment. Else with AutoTruncate removes the segments after it. Then fires OnSegmentClick.

```pascal
function ClickSegment(aIndex: Integer): Boolean;
```

```cpp
bool __fastcall ClickSegment(int aIndex);
```

### ApplyPath

Sets Path and, when linked, selects the item with that path.

```pascal
procedure ApplyPath(const aPath: string);
```

```cpp
void __fastcall ApplyPath(const UnicodeString aPath);
```

### EditPath

A committed edit: OnPathEdit, then ApplyPath. False when refused.

```pascal
function EditPath(const aText: string): Boolean;
```

```cpp
bool __fastcall EditPath(const UnicodeString aText);
```

