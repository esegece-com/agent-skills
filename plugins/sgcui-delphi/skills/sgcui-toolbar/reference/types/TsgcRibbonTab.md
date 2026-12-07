# TsgcRibbonTab

kind: class
unit: sgcToolbar_Ribbon_Model

## Overview

**Unit:** sgcToolbar_Ribbon_Model

**TsgcRibbonTab** is a tab of the ribbon, an item of the **Tabs** collection (TsgcRibbonTabs). A tab holds the groups shown in the body when it is selected.

The Ribbon is not part of the Community edition (SGC_TOOLBAR_ADVANCED): its units compile empty and the ribbon components are not registered. In .NET the Community packages have no ribbon classes. See Editions.

### Contextual tabs

A contextual tab, such as Picture Format or Table Design, is a normal tab with a **ContextColor**. The application shows it with Visible when the selection needs it and hides it again later, usually from the event that reports the selection. The ribbon does not track the selection itself.

```pascal
// created once, hidden until a picture is selected
FPictureTab := Ribbon.Tabs.Add;
FPictureTab.Caption := 'Picture Format';
FPictureTab.ContextColor := $FF7A3DB8;
FPictureTab.Visible := False;

procedure TMainForm.SelectionChanged(aPicture: Boolean);
begin
  FPictureTab.Visible := aPicture;
  if aPicture then
    Ribbon.ActiveTab := FPictureTab.Index;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `BoundsRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) | Results of the last layout: the rectangle in device pixels, whether the tab fits in the tab row, and the KeyTip in use. |
| `Shown: Boolean (read-only)` | `Boolean` | Results of the last layout: the rectangle in device pixels, whether the tab fits in the tab row, and the KeyTip in use. |
| `EffectiveKeyTip: string (read-only)` | `string` | Results of the last layout: the rectangle in device pixels, whether the tab fits in the tab row, and the KeyTip in use. |
| `Caption: string` | `string` | Text of the tab. It is also the key that SaveLayout stores for the active tab. |
| `Groups: TsgcRibbonGroups` | [TsgcRibbonGroups](./TsgcRibbonGroups.md) | The groups of the tab, from left to right. |
| `Visible: Boolean` | `Boolean` | Default True. A hidden tab takes no space; when the active tab is hidden the first visible tab is shown. |
| `KeyTip: string` | `string` | Explicit KeyTip. Empty (default) assigns one automatically. See KeyTips. |
| `ContextColor: TsgcUIColor` | `TsgcUIColor` | Colour of a contextual tab, as $AARRGGBB. 0 (default) is a normal tab. A contextual tab gets a coloured band and a tinted caption. |

## Methods

```pascal
procedure Assign(Source: TPersistent);
```

