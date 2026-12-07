# TsgcVCLWizardPage

kind: class
unit: sgcWizard_VCL

## Overview

**Unit:** sgcWizard_VCL

**TsgcVCLWizardPage** is a page of a TsgcVCLWizard. It inherits from TCustomControl, accepts child controls and also publishes Enabled, Font, ParentFont, Hint, ShowHint, ParentShowHint, PopupMenu, OnEnter, OnExit and OnResize. A page can only be placed on a wizard: setting its Parent to any other control raises EsgcWizardError.

### Example

```pascal
uses
  SysUtils, Forms, Classes, Controls, StdCtrls, Dialogs,
  sgcUICore_Theme, sgcWizard_Model, sgcWizard_VCL;

procedure TFeaturesForm.PageExample;
var
  oPage: TsgcVCLWizardPage;
begin
  oPage := TsgcVCLWizardPage.Create(Self);
  oPage.Caption := 'Licence';
  oPage.Description := 'Accept the terms';
  oPage.StepGlyph := 'L';
  // a page can only be placed on a wizard, it becomes the last page
  oPage.Parent := Wizard;
  Caption := Format('Page %d of %d', [oPage.PageIndex + 1,
    Wizard.PageCount]);
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Wizard: TsgcVCLWizard (read-only)` | [TsgcVCLWizard](./TsgcVCLWizard.md) | Public, read only. The wizard of the page, nil when it has none. |
| `PageIndex: Integer (read-only)` | `Integer` | Public, read only. The position among the pages of the wizard, -1 when it is not on a wizard. |
| `Caption` |  | The caption of the step of the page. |
| `Description: string` | `string` | The description of the step, drawn below the caption while ShowDescriptions of the band is True, and the hint of the step. |
| `Skip: Boolean` | `Boolean` | Next and Back jump over the page and the band draws its step as wssSkipped. Default False. See Navigation and skipped pages. |
| `StepGlyph: string` | `string` | A short text drawn in the step circle. Empty (default) draws the step number. |
| `Visible: Boolean` | `Boolean` | Managed by the wizard: only the active page is visible. Not stored. |
| `Enabled: Boolean` | `Boolean` |  |
| `Font: TFont` | `TFont` |  |
| `ParentFont: Boolean` | `Boolean` |  |
| `Hint: string` | `string` |  |
| `ShowHint: Boolean` | `Boolean` |  |
| `ParentShowHint: Boolean` | `Boolean` |  |
| `PopupMenu` |  |  |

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

