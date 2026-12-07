---
name: sgcui-wizard
description: Use for the eSeGeCe sgcWizard components in Delphi or C++Builder: multi page wizard and stepper controls.
compatibility: Requires Delphi 7 to Delphi 13 (FireMonkey from Delphi XE6), or C++Builder 2007 to 13. A valid eSeGeCe license is required.
metadata:
  author: eSeGeCe
  version: "2026.11.0"
  product: sgcUI
---

# sgcWizard

sgcWizard is a multi page wizard with a stepper band on top and a Back, Next,
Finish and Cancel bar at the bottom. Every page is a step of the band. The
stepper also works on its own as a step indicator for any form, for example a
checkout. Every edition has every feature.

## When to use this skill

- Guide the user through setup, onboarding or an import in several steps
- Validate a page before the user may move on
- Skip optional pages based on earlier answers
- Show progress through a process with a standalone stepper
- Mark a step as failed or skipped in the band

For tabs the user moves through freely, load `sgcui-navigation`. Themes are
covered by `sgcui-core`.

## Install and uses clause

The components are on the SGC Wizard palette page:

```pascal
uses
  sgcUICore_Theme, sgcWizard_Model, sgcWizard_VCL;
```

`sgcWizard_Model` gives you the steps and the step states (`wssPending`,
`wssActive`, `wssCompleted`, `wssError`, `wssSkipped`). FireMonkey uses
`sgcWizard_FMX`.

## Before you start, ask the developer

If your host offers a structured question tool, for example Claude Code's
`AskUserQuestion`, use it. Otherwise ask in chat before writing code:

1. **VCL or FireMonkey?** FireMonkey needs Delphi XE6 or later, and hints on
   the FMX controls need 10.1 Berlin.
2. **Which pages, and which are optional?** Optional pages are set with
   `Skip`, they stay in the wizard and the band draws them dashed.
3. **Validate per page or only at Finish?** Both go through
   `OnBeforePageChange`.
4. **A modal dialog or embedded in a form?** The wizard never closes
   anything by itself; your `OnFinish` and `OnCancel` do.
5. **Only a step indicator?** Then use the stepper alone, without pages.

## Components in this skill

| Component | Use it for |
| --- | --- |
| `TsgcVCLWizard` / `TsgcFMXWizard` | Pages, stepper band and button bar |
| `TsgcVCLWizardPage` / `TsgcFMXWizardPage` | One page, created with `AddPage`, holds your controls |
| `TsgcVCLStepper` / `TsgcFMXStepper` | Standalone step indicator, horizontal or vertical |

## Quickstart, a wizard with an optional page

```pascal
procedure TMainForm.CreateWizard;
var
  oPage: TsgcVCLWizardPage;
begin
  // stepper band on top, button bar at the bottom
  FWizard := TsgcVCLWizard.Create(Self);
  FWizard.Parent := Self;
  FWizard.Align := alClient;

  // every page is a step of the band
  oPage := FWizard.AddPage('Account');
  oPage.Description := 'Your name';
  FName := TEdit.Create(Self);
  FName.Parent := oPage;
  FName.SetBounds(24, 24, 240, 24);
  FAdvanced := TCheckBox.Create(Self);
  FAdvanced.Parent := oPage;
  FAdvanced.SetBounds(24, 64, 240, 24);
  FAdvanced.Caption := 'Show advanced options';
  FAdvanced.OnClick := DoAdvancedClick;

  oPage := FWizard.AddPage('Options');
  oPage.Description := 'Advanced';
  oPage.Skip := True; // until the check box asks for it

  oPage := FWizard.AddPage('Done');
  oPage.Description := 'Summary';
  FAccept := TCheckBox.Create(Self);
  FAccept.Parent := oPage;
  FAccept.SetBounds(24, 24, 240, 24);
  FAccept.Caption := 'I accept the terms';

  FWizard.ActivePageIndex := 0;
  FWizard.OnBeforePageChange := DoBeforePageChange;
  FWizard.OnFinish := DoFinish;
  FWizard.OnCancel := DoCancel;
end;

procedure TMainForm.DoAdvancedClick(Sender: TObject);
begin
  // Next and Back jump over a skipped page, the band draws it dashed
  FWizard.Pages[1].Skip := not FAdvanced.Checked;
end;
```

On FireMonkey the code is the same with `TsgcFMXWizard`, `TsgcFMXWizardPage`,
the unit `sgcWizard_FMX` and `Align := TAlignLayout.Client`.

## Validating pages and Finish

`OnBeforePageChange` fires before every move made by Next, Back, `GoToPage`,
Finish or a click on a step. Set `aAllow` to False to stay on the page:

```pascal
procedure TMainForm.DoBeforePageChange(Sender: TObject;
  aFromIndex, aToIndex: Integer; var aAllow: Boolean);
begin
  if aToIndex < aFromIndex then
    Exit; // backward moves need no validation
  // aToIndex > aFromIndex is every forward move, Finish included
  if (aFromIndex = 0) and (Trim(FName.Text) = '') then
  begin
    aAllow := False;
    ShowMessage('Enter your name.');
    FName.SetFocus;
  end;
  // aToIndex = PageCount means Finish was pressed
  if aAllow and (aToIndex = FWizard.PageCount) then
    aAllow := FAccept.Checked;
end;

procedure TMainForm.DoFinish(Sender: TObject);
begin
  ShowMessage('Welcome, ' + FName.Text);
  Close; // the wizard never closes the form itself
end;
```

## A standalone stepper

```pascal
procedure TMainForm.CreateStepper;
begin
  FStepper := TsgcVCLStepper.Create(Self);
  FStepper.Parent := Self;
  FStepper.Align := alTop;
  FStepper.Height := 80;
  FStepper.Steps.AddStep('Cart', 'Review the items');
  FStepper.Steps.AddStep('Shipping', 'Address and carrier');
  FStepper.Steps.AddStep('Payment', 'Card or transfer');
  FStepper.ActiveIndex := 1; // the steps before it become completed
  FStepper.Steps[0].State := wssError;
end;
```

With `AutoStates` True (the default) setting `ActiveIndex` completes the
steps before it, except steps in `wssError` or `wssSkipped`. Set `AutoStates`
to False to set every state yourself.

## Things that catch people out

- A page must be a direct child of its wizard. Setting the `Parent` of a page
  to a panel or a form raises `EsgcWizardError`. Use `AddPage`, and put a
  `TPanel` or frame on the page to group controls.
- Next does nothing when `OnBeforePageChange` vetoed it, or when every
  following page is skipped, in which case Next calls Finish.
- Setting `ActivePageIndex` in code switches the page without any event, so
  no validation runs.
- Finish and Cancel do not close the form. Close it, or set `ModalResult`, in
  `OnFinish` and `OnCancel`.
- Enter moves to the next page unless a control keeps it: a `TMemo`, a
  focused button, or a button with `Default` True.
- Only completed steps, and error steps before the active one, can be
  clicked in the band, and only while `Clickable` is True.
- Windows asks for administrator rights for an executable named like
  `SetupWizard.exe` or `InstallWizard.exe`. Pick another name for test
  programs, or add an `asInvoker` manifest.
- Styled FireMonkey edits keep the colours of their style on a dark page.
  Use a dark style or set the control colours.

## Routing

- **Find a component**: `reference/components-index.md` lists every component and its `unit`, grouped by module.
- **Uses clause**: add the component's `unit:` value (shown on its API page) to your `uses` clause. Nothing compiles without it.
- **API detail**: `reference/api/<Component>.md` has the Properties, Events and Methods, each in both Delphi and C++Builder form. Where the help documents a component, the page also opens with an `Overview` section (what it is and how to set it up) and ends with `Method details` (parameters, return value, remarks and examples for each documented method).
- **Option / enum / event types**: property and event types link to `reference/types/<TypeName>.md`, which documents the sub-properties of option classes, the values of enums, and the parameter list of event handlers.
- **Examples**: `examples/index.md` is the full demo catalog; `examples/<Component>.md` is a focused, real usage snippet.
- **Concepts**: `concepts/overview.md` (getting started + uses-clause rule).
- **Version history**: `reference/history.md` lists what changed in each sgcUI release.

Only public and published members are documented. Method bodies, private fields and protected members are intentionally not included.

