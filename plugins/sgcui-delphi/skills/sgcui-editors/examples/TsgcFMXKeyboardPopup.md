# TsgcFMXKeyboardPopup - Example

Extracted from `frmMain.pas` in the **Editors/FMX/Keyboard** demo: the interface `uses` clause, the `TsgcFMXKeyboardPopup` instance declarations and the routines that use them.

API reference: [TsgcFMXKeyboardPopup](../reference/api/TsgcFMXKeyboardPopup.md)
Source demo: `Editors/FMX/Keyboard` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  FMX.Types, FMX.Controls, FMX.Forms, FMX.Graphics, FMX.StdCtrls,
  FMX.Layouts, FMX.ListBox, FMX.Edit, FMX.TabControl,
{$IFDEF DXE7}
  FMX.Controls.Presentation,
{$ENDIF}
  // sgc
  sgcUICore_Theme, sgcEditors_FMX, sgcEditors_FMX_Memo, sgcEditors_Keyboard,
  sgcEditors_FMX_Keyboard;

    kbPopup: TsgcFMXKeyboardPopup;

procedure TFormMain.cbLayoutChange(Sender: TObject);
var
  oLayout: TsgcKeyboardLayout;
begin
  if FUpdating then
    Exit;
  oLayout := sgcKeyboardLayout(cbLayout.ItemIndex);
  if oLayout = nil then
    Exit;
  // a layout outside Layouts is shown too; the layout key goes on with the
  // names of Layouts
  kbDocked.Layout := oLayout.Name;
  kbPopup.Layout := oLayout.Name;
  lblStatus.Text := 'Layout: ' + oLayout.DisplayName + '.';
end;

procedure TFormMain.cbThemeChange(Sender: TObject);
var
  vTheme: TsgcUITheme;
begin
  case cbTheme.ItemIndex of
    1:
      vTheme := utLight;
    2:
      vTheme := utDark;
    3:
      vTheme := utHighContrast;
  else
    vTheme := utDefault;
  end;
  kbDocked.Theme := vTheme;
  kbPopup.Theme := vTheme;
  memNotes.Theme := vTheme;
end;

procedure TFormMain.tcMainChange(Sender: TObject);
begin
  // the popup opens for every edit of the form with AutoPopupAll: only on
  // the Popup keyboard tab, the Docked keyboard tab has its own keyboard
  kbPopup.ClosePopup;
  kbPopup.AutoPopupAll := tcMain.ActiveTab = tiPopup;
  if tcMain.ActiveTab = tiPopup then
    lblStatus.Text := 'Click an edit: the keyboard opens under it.'
  else
    lblStatus.Text := 'The keyboard writes to the focused control.';
end;

procedure TFormMain.cbPositionChange(Sender: TObject);
begin
  kbPopup.ClosePopup;
  if cbPosition.ItemIndex = 1 then
    kbPopup.PopupPosition := TsgcFMXKeyboardPopupPosition.kppBottomOfForm
  else
    kbPopup.PopupPosition := TsgcFMXKeyboardPopupPosition.kppBelowControl;
end;

procedure TFormMain.chkCloseOnEnterChange(Sender: TObject);
begin
  kbPopup.CloseOnEnter := chkCloseOnEnter.IsChecked;
end;

procedure TFormMain.kbLayoutChange(Sender: TObject);
var
  vLayout: string;
begin
  // the layout key moved to the next name of Layouts
  if Sender = kbDocked then
  begin
    vLayout := kbDocked.Layout;
    kbPopup.Layout := vLayout;
  end
  else
  begin
    // the open popup shows its layout on Keyboard
    if Assigned(kbPopup.Keyboard) then
      vLayout := kbPopup.Keyboard.Layout
    else
      vLayout := kbPopup.Layout;
    kbDocked.Layout := vLayout;
  end;
  FUpdating := True;
  try
    DoSelectLayout(vLayout);
  finally
    FUpdating := False;
  end;
  lblStatus.Text := 'The layout key selected ' + vLayout + '.';
end;

procedure TFormMain.kbPopupEnterKey(Sender: TObject);
begin
  lblStatus.Text := 'Enter on ' + DoControlName(kbPopup.Target) + '.';
end;

procedure TFormMain.kbPopupHide(Sender: TObject);
begin
  lblStatus.Text := 'The Hide key closed the popup keyboard.';
end;

```

