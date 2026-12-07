# TsgcFMXWizardPage

kind: class
unit: sgcWizard_FMX

## Overview

**Unit:** sgcWizard_FMX

**TsgcFMXWizardPage** is a page of a TsgcFMXWizard, aligned Client inside it. It also publishes ClipChildren, Enabled, HitTest, Padding, PopupMenu, OnEnter, OnExit and OnResize, and ShowHint and ParentShowHint from 10.1 Berlin on. A page can only be placed on a wizard: setting its Parent to any other object raises EsgcWizardError.

### Example

```pascal
uses
  System.SysUtils, System.Classes, FMX.Forms, FMX.Types, FMX.Controls,
  FMX.StdCtrls, FMX.Edit, FMX.Dialogs,
  sgcUICore_Theme, sgcWizard_Model, sgcWizard_FMX;

procedure TMainForm.PageExample;
var
  oPage: TsgcFMXWizardPage;
begin
  oPage := TsgcFMXWizardPage.Create(Self);
  oPage.Caption := 'Options';
  oPage.Description := 'Optional settings';
  oPage.Skip := True;
  // a page can only be placed on a wizard; it is aligned Client
  oPage.Parent := Wizard;
  Caption := Format('Page %d of %d', [oPage.PageIndex + 1,
    Wizard.PageCount]);
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Wizard: TsgcFMXWizard (read-only)` | [TsgcFMXWizard](./TsgcFMXWizard.md) | Public, read only. The wizard of the page, nil when it has none. |
| `PageIndex: Integer (read-only)` | `Integer` | Public, read only. The position among the pages of the wizard, -1 when it is not on a wizard. |
| `Caption: string` | `string` | The caption of the step of the page. |
| `Description: string` | `string` | The description of the step, drawn below the caption while ShowDescriptions of the band is True, and the hint of the step. |
| `Skip: Boolean` | `Boolean` | Next and Back jump over the page and the band draws its step as wssSkipped. Default False. See Navigation and skipped pages. |
| `StepGlyph: string` | `string` | A short text drawn in the step circle. Empty (default) draws the step number. |
| `Visible: Boolean` | `Boolean` | Managed by the wizard: only the active page is visible. Not stored. |
| `ClipChildren: Boolean` | `Boolean` |  |
| `Enabled: Boolean` | `Boolean` |  |
| `HitTest` |  |  |
| `Padding` |  |  |
| `PopupMenu` |  |  |
| `ParentShowHint: Boolean` | `Boolean` |  |
| `ShowHint: Boolean` | `Boolean` |  |

## Events

| Delphi | Type |
| --- | --- |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
function GetAccRoot: TsgcUIAccElement;
```

