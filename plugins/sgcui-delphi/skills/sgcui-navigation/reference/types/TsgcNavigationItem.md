# TsgcNavigationItem

kind: class
unit: sgcNavigation_Model

## Overview

**Unit:** sgcNavigation_Model

**TsgcNavigationItem** is one row of a navigation bar: a page of the application, or a group header when IsGroup is True. Items live in the Items collection of the bar.

### Example

```pascal
uses
  Forms, Classes, Controls, StdCtrls, ActnList, ImgList, Graphics,
  sgcUICore_Theme, sgcNavigation_Model, sgcNavigation_VCL;

procedure TfrmMain.SetupItems;
var
  oItem: TsgcNavigationItem;
begin
  FNav.Items.Clear;
  FNav.Items.AddItem('Workspace', '', True);
  FNav.Items.AddItem('Dashboard', 'D');

  oItem := FNav.Items.Add;
  oItem.Caption := 'Inbox';
  oItem.Glyph := 'I';
  oItem.Badge := '12';
  oItem.Hint := '12 unread messages';

  oItem := FNav.Items.AddItem('Billing', 'B');
  oItem.Enabled := False;
  oItem.Hint := 'Requires an administrator account';

  oItem := FNav.Items.AddItem('Settings', 'S');
  oItem.Tag := 100;
  oItem.OnClick := OnSettingsClick;
end;

procedure TfrmMain.OnSettingsClick(Sender: TObject);
begin
  // Sender is the item
  FStatus.Caption := 'Settings, tag ' +
    IntToStr((Sender as TsgcNavigationItem).Tag);
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `BoundsRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) | The row of the last layout in device pixels, content coordinates before scrolling. |
| `Shown: Boolean (read-only)` | `Boolean` | Whether the last layout gave the item a row. |
| `Separator: Boolean (read-only)` | `Boolean` | Whether the row is a separator line of a group in the rail. |
| `Level: Integer (read-only)` | `Integer` | The indent level of the row, 1 for the items of an accordion group. |
| `Caption: string` | `string` | The text of the row. It is hidden in the collapsed icon rail. |
| `Glyph: string` | `string` | A short text or symbol, for example a letter, drawn centred in the icon slot when the item has no image. |
| `ImageIndex: Integer` | `Integer` | Index of the image in the Images of the bar. Default -1, no image. |
| `Badge: string` | `string` | A short text drawn as an accent pill at the right of the row, a dot on the icon in the rail. Empty (default) draws no badge. See Badges. |
| `IsGroup: Boolean` | `Boolean` | Makes the item a group header. A header is never selected. In accordion mode it expands and collapses the items below it until the next header. Default False. |
| `Expanded: Boolean` | `Boolean` | Whether the items of a group header are shown in accordion mode. Default True. |
| `Enabled: Boolean` | `Boolean` | A disabled item is painted muted and cannot be selected or clicked. Default True. |
| `Visible: Boolean` | `Boolean` | A hidden item gets no row. Default True. |
| `Hint: string` | `string` | The hint of the row. In the collapsed rail an item without a Hint shows its Caption as hint. |
| `Tag: TsgcNavigationTag` | `TsgcNavigationTag` | A free value for the application, Integer before XE2. |
| `Depth: Integer` | `Integer` |  |
| `Placement: TsgcNavigationItemPlacement` | [TsgcNavigationItemPlacement](./TsgcNavigationItemPlacement.md) | nipTop (default) or nipFooter. nipFooter pins a top level item at the bottom of the bar, after a divider, with its children and, for a group header, its items. A child item ignores it. See Footer and Menu Button. |
| `Action: TBasicAction` | `TBasicAction` | A linked action. Caption, Enabled, Visible, Hint and ImageIndex follow it and a click executes it, unless OnClick is assigned. Not in the Community edition. See Action links. |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | The item was activated. Sender is the item. |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure Click(aComponent: TComponent = nil);
procedure InitiateAction;
```

| Methods | Description |
| --- | --- |
| `Click` | Runs the item: its OnClick when assigned, else its Action, executed with aComponent as the ActionComponent. The bar calls it after OnItemClick. |
| `InitiateAction` | Lets the linked Action update itself. Does nothing without an Action. |

## Method details

### Click

Runs the item: its OnClick when assigned, else its Action, executed with aComponent as the ActionComponent. The bar calls it after OnItemClick.

```pascal
procedure Click(aComponent: TComponent = nil);
```

```cpp
void __fastcall Click(TComponent * aComponent = nil);
```

### InitiateAction

Lets the linked Action update itself. Does nothing without an Action.

```pascal
procedure InitiateAction;
```

```cpp
void __fastcall InitiateAction();
```

