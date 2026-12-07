# TsgcStatusBarPanel

kind: class
unit: sgcToolbar_Model

## Overview

**Unit:** sgcToolbar_Model

**TsgcStatusBarPanel** is one panel of a status bar, a TCollectionItem of TsgcStatusBarPanels. Text, Progress, IndicatorState and Visible are guarded by the lock of the model.

### Example

The example is a method of a VCL form with a **Toolbar** (TsgcVCLToolbar), a **StatusBar** (TsgcVCLStatusBar) and a **Memo** (TMemo).

```pascal
var
  oPanel: TsgcStatusBarPanel;
begin
  StatusBar.Panels.Clear;

  oPanel := StatusBar.Panels.Add;      // Spring: takes the width that is left
  oPanel.Spring := True;
  oPanel.Text := 'Ready';

  oPanel := StatusBar.Panels.Add;      // AutoSize: as wide as its text
  oPanel.AutoSize := True;
  oPanel.Text := 'UTF-8';

  oPanel := StatusBar.Panels.Add;      // fixed: Width logical pixels
  oPanel.Width := 110;
  oPanel.Alignment := taRightJustify;
  oPanel.Text := 'Ln 1, Col 1';
  oPanel.Hint := 'Caret position';
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `BoundsRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) | The rectangle of the last layout, in device pixels. |
| `Kind: TsgcStatusPanelKind` | [TsgcStatusPanelKind](./TsgcStatusPanelKind.md) | spkText (default), spkProgress or spkIndicator. See Progress and indicators. |
| `Text: string` | `string` | The text of a text or indicator panel. |
| `Width: Integer` | `Integer` | Width in logical pixels when neither AutoSize nor Spring is set. Default 100. |
| `AutoSize: Boolean` | `Boolean` | The width follows the text, and the dot of an indicator. Default False. |
| `Spring: Boolean` | `Boolean` | The spring panels share the width left by the others. Default False. See Status panels. |
| `Alignment: TAlignment` | `TAlignment` | taLeftJustify (default), taCenter or taRightJustify. |
| `Progress: Integer` | `Integer` | The value of a spkProgress panel, 0 to 100. Default 0. |
| `IndicatorState: TsgcStatusIndicatorState` | [TsgcStatusIndicatorState](./TsgcStatusIndicatorState.md) | The state of a spkIndicator panel: sisOff (default), sisOk, sisWarning or sisError. |
| `Visible: Boolean` | `Boolean` | Shows or hides the panel (default True). A hidden panel takes no width, is never hit (no click, no hint), and Spring panels share the width it leaves. |
| `Hint: string` | `string` | The hint shown over the panel. |
| `Tag: Integer` | `Integer` | A free value for your code. |

## Methods

```pascal
procedure Assign(Source: TPersistent);
```

