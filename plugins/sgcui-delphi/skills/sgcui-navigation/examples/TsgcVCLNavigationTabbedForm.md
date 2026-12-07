# TsgcVCLNavigationTabbedForm - Example

Extracted from `frmMain.pas` in the **Navigation/Delphi/TabbedForm** demo: the interface `uses` clause, the `TsgcVCLNavigationTabbedForm` instance declarations and the routines that use them.

API reference: [TsgcVCLNavigationTabbedForm](../reference/api/TsgcVCLNavigationTabbedForm.md)
Source demo: `Navigation/Delphi/TabbedForm` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, StdCtrls,
  ExtCtrls,
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_VCL, sgcNavigation_Tabs,
  sgcNavigation_Tabs_VCL, sgcNavigation_TabbedForm_VCL;

    FTabbedForm: TsgcVCLNavigationTabbedForm;

procedure TFormMain.FormCreate(Sender: TObject);
begin
  // the tab strip: aligned to the top, it stays there when the window
  // frame cannot be applied (no DWM composition)
  FTabs := TsgcVCLNavigationTabs.Create(Self);
  FTabs.Parent := Self;
  FTabs.Top := 0;
  FTabs.ShowNewButton := True;
  FTabs.CloseButtons := tcbAlways;
  FTabs.HandleCloseShortcuts := True;
  FTabs.OnNewTab := OnNewTabEvent;
  FTabs.OnTabChange := OnTabChangeEvent;
  FTabs.OnTabClose := OnTabCloseEvent;
  FTabs.OnTabMoved := OnTabMovedEvent;

  // the tabbed form moves the strip into the title bar
  FTabbedForm := TsgcVCLNavigationTabbedForm.Create(Self);
  FTabbedForm.Tabs := FTabs;
  FTabbedForm.TearOffMode := ttmNewForm;
  FTabbedForm.OnCreateTearOffForm := OnCreateTearOffFormEvent;

  // a torn off window starts empty, the tabbed form moves the tab into it
  if not GCreatingTearOff then
  begin
    DoAddTab('Welcome');
    DoAddTab('Notes');
    DoAddTab('Reports');
    FTabs.ActiveIndex := 0;
  end;
  DoShowThemeIndex;
  sgcUIApplyThemeToForm(Self, sgcUIApplicationTheme);
  if not GCreatingTearOff then
    DoStatus('Ready.');
end;

```

