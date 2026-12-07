# TsgcToolbarItems

kind: class
unit: sgcToolbar_Model

## Overview

**Unit:** sgcToolbar_Model

**TsgcToolbarItems** is the collection of TsgcToolbarItem of a toolbar and of TsgcToolbarModel. A change of an item updates the bar.

### Example

The example is a method of a VCL form with a **Toolbar** (TsgcVCLToolbar), a **StatusBar** (TsgcVCLStatusBar) and a **Memo** (TMemo).

```pascal
var
  i: Integer;
begin
  // disables every clickable item with Tag 1, in one repaint
  Toolbar.Model.BeginUpdate;
  try
    for i := 0 to Toolbar.Items.Count - 1 do
      if Toolbar.Items[i].IsButton and (Toolbar.Items[i].Tag = 1) then
        Toolbar.Items[i].Enabled := False;
  finally
    Toolbar.Model.EndUpdate;
  end;
  Toolbar.Items.Delete(Toolbar.Items.Count - 1);
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Items[Index: Integer]: TsgcToolbarItem` | [TsgcToolbarItem](./TsgcToolbarItem.md) | The item at Index. It is the default property, so Toolbar.Items[0] is the first item. |

## Methods

```pascal
function Add: TsgcToolbarItem;
```

| Methods | Description |
| --- | --- |
| `Add` | Adds a tikButton item at the end and returns it. |

## Method details

### Add

Adds a tikButton item at the end and returns it.

```pascal
function Add: TsgcToolbarItem;
```

```cpp
TsgcToolbarItem * __fastcall Add();
```

**Returns:** TsgcToolbarItem

