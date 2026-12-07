# TsgcVCLGridAlarmMenu

unit: sgcGrid_AlarmMenu_VCL

Add `sgcGrid_AlarmMenu_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Classes:** TsgcVCLGridAlarmMenu (unit sgcGrid_AlarmMenu_VCL, Windows only) and TsgcFMXGridAlarmMenu (unit sgcGrid_AlarmMenu_FMX, from Delphi XE6). In .NET: TsgcWinFormsGridAlarmMenu, TsgcWpfGridAlarmMenu and TsgcAvaloniaGridAlarmMenu, see .NET Alarm List.

The context menu of an ISA-18.2 alarm list. Both descend from the TPopupMenu of their framework. Assign the menu as the PopupMenu of the grid that a TsgcGridAlarmLink fills and set Link: a right click then offers the operator commands of the alarm model. Both are on the SGC Grid page of the component palette.

The menus are in every edition, Community included.

### Items

| Item | Command | Enabled when |
| --- | --- | --- |
| Acknowledge | Acknowledge of each target alarm. | A target is unacknowledged. |
| Acknowledge all | AcknowledgeAll: every unacknowledged alarm that passes the filter of the model. | Such an alarm exists. |
| Shelve, with 15 minutes, 1 hour and 8 hours | Shelve of each target alarm for 900, 3600 or 28800 seconds. | A target is not suppressed. |
| Unshelve | Unshelve of each target alarm. | A target is shelved. |

- The targets are the selected rows of the grid, or the focused row when nothing is selected. The key of a row is the Tag of its alarm.
- The commands use the overloads without aUser, so the User of the model is the operator stored in AckBy and in the acknowledge log.
- Suppress and Unsuppress are not in the menu, they are code only.
- The captions are translated with the other sgcGrid texts.
- Popup rebuilds the items at run time only and they are never streamed. Items added at design time stay: the VCL menu shows them below the alarm commands and a separator.
- On a TsgcVCLGrid, assigning a PopupMenu turns off the built in header menu of the grid. A header click still sorts.

### Example

```pascal
uses
  SysUtils, Classes, Forms,
  sgcGrid_AlarmLink, sgcGrid_AlarmMenu_VCL, sgcGrid_VCL;

procedure AddAlarmMenu(aForm: TForm; aGrid: TsgcVCLGrid;
  aLink: TsgcGridAlarmLink);
var
  oMenu: TsgcVCLGridAlarmMenu;
begin
  oMenu := TsgcVCLGridAlarmMenu.Create(aForm);
  oMenu.Link := aLink;
  aGrid.PopupMenu := oMenu;
end;
```

```cpp
#include <vcl.h>
#include "sgcGrid_AlarmLink.hpp"
#include "sgcGrid_AlarmMenu_VCL.hpp"
#include "sgcGrid_VCL.hpp"

void AddAlarmMenu(TForm *aForm, TsgcVCLGrid *aGrid, TsgcGridAlarmLink *aLink)
{
  TsgcVCLGridAlarmMenu *oMenu = new TsgcVCLGridAlarmMenu(aForm);
  oMenu->Link = aLink;
  aGrid->PopupMenu = oMenu;
}
```

In FireMonkey the same code uses TsgcFMXGridAlarmMenu of the unit sgcGrid_AlarmMenu_FMX and a TsgcFMXGrid. From the designer: drop the menu, set Link, and pick it in the PopupMenu property of the grid.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Link: TsgcGridAlarmLink` | [TsgcGridAlarmLink](../types/TsgcGridAlarmLink.md) | `__property TsgcGridAlarmLink * Link;` | The link whose grid and model the commands use. The grid of the link must be a TsgcVCLGrid for the VCL menu and a TsgcFMXGrid for the FMX menu. |

## Methods

Delphi

```pascal
procedure GetChildren(Proc: TGetChildProc; Root: TComponent);
procedure Popup(X, Y: Integer);
procedure Rebuild;
```

C++Builder

```cpp
void __fastcall GetChildren(TGetChildProc Proc, TComponent * Root);
void __fastcall Popup(int X, int Y);
void __fastcall Rebuild();
```

| Methods | Description |
| --- | --- |
| `Popup` | Rebuilds the items and shows the menu. |
| `Rebuild` | Reads the targets and rebuilds the items without showing the menu. Popup calls it first. Does nothing at design time. |

## Method details

### Popup

Rebuilds the items and shows the menu.

```pascal
procedure Popup(X, Y: Integer);
```

```cpp
void __fastcall Popup(int X, int Y);
```

### Rebuild

Reads the targets and rebuilds the items without showing the menu. Popup calls it first. Does nothing at design time.

```pascal
procedure Rebuild;
```

```cpp
void __fastcall Rebuild();
```

