# TsgcStatusBarPanels

kind: class
unit: sgcToolbar_Model

## Overview

**Unit:** sgcToolbar_Model

**TsgcStatusBarPanels** is the collection of TsgcStatusBarPanel of a status bar and of TsgcStatusBarModel.

### Example

The example is a method of a VCL form with a **Toolbar** (TsgcVCLToolbar), a **StatusBar** (TsgcVCLStatusBar) and a **Memo** (TMemo).

```pascal
var
  i: Integer;
begin
  // resets every indicator panel
  for i := 0 to StatusBar.Panels.Count - 1 do
    if StatusBar.Panels[i].Kind = spkIndicator then
      StatusBar.SetIndicator(i, sisOff);
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Items[Index: Integer]: TsgcStatusBarPanel` | [TsgcStatusBarPanel](./TsgcStatusBarPanel.md) | The panel at Index. It is the default property, so StatusBar.Panels[0] is the first panel. |

## Methods

```pascal
function Add: TsgcStatusBarPanel;
```

| Methods | Description |
| --- | --- |
| `Add` | Adds a spkText panel at the end and returns it. |

## Method details

### Add

Adds a spkText panel at the end and returns it.

```pascal
function Add: TsgcStatusBarPanel;
```

```cpp
TsgcStatusBarPanel * __fastcall Add();
```

**Returns:** TsgcStatusBarPanel

