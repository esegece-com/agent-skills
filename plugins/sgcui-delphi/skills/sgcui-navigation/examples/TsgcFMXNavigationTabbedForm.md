# TsgcFMXNavigationTabbedForm - Example

Extracted from `frmMain.pas` in the **Navigation/FMX/TabbedForm** demo: the interface `uses` clause, the `TsgcFMXNavigationTabbedForm` instance declarations and the routines that use them.

API reference: [TsgcFMXNavigationTabbedForm](../reference/api/TsgcFMXNavigationTabbedForm.md)
Source demo: `Navigation/FMX/TabbedForm` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  FMX.Types, FMX.Controls, FMX.Forms, FMX.Graphics, FMX.StdCtrls,
  FMX.Layouts, FMX.ListBox, FMX.Memo,
{$IFDEF DXE7}
  FMX.Controls.Presentation,
{$ENDIF}
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_FMX, sgcNavigation_Tabs,
  sgcNavigation_Tabs_FMX, sgcNavigation_TabbedForm_FMX;

    FTabbedForm: TsgcFMXNavigationTabbedForm;

procedure TFormMain.FormCreate(Sender: TObject);
begin
  // the tab strip: aligned to the top, it stays there when the window
  // frame cannot be applied (not Windows, no DWM composition)
  FTabs := TsgcFMXNavigationTabs.Create(Self);
  FTabs.Parent := Self;
  FTabs.Align := TAlignLayout.Top;
  FTabs.Position.Y := -1;
  FTabs.ShowNewButton := True;
  FTabs.CloseButtons := tcbAlways;
  FTabs.OnNewTab := OnNewTabEvent;
  FTabs.OnTabChange := OnTabChangeEvent;
  FTabs.OnTabClose := OnTabCloseEvent;
  FTabs.OnTabMoved := OnTabMovedEvent;

  // the tabbed form moves the strip into the title bar
  FTabbedForm := TsgcFMXNavigationTabbedForm.Create(Self);
  FTabbedForm.Tabs := FTabs;
  FTabbedForm.TearOffMode := fttmNewForm;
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
  DoApplyFill;
  if not GCreatingTearOff then
    DoStatus('Ready.');
end;

```

