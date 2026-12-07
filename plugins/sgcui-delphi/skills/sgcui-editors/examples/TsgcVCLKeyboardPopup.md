# TsgcVCLKeyboardPopup - Example

Extracted from `frmMain.pas` in the **Editors/Delphi/Keyboard** demo: the interface `uses` clause, the `TsgcVCLKeyboardPopup` instance declarations and the routines that use them.

API reference: [TsgcVCLKeyboardPopup](../reference/api/TsgcVCLKeyboardPopup.md)
Source demo: `Editors/Delphi/Keyboard` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, StdCtrls,
  ExtCtrls, ComCtrls,
  // sgc
  sgcUICore_Theme, sgcEditors_VCL, sgcEditors_VCL_Memo, sgcEditors_Keyboard,
  sgcEditors_VCL_Keyboard;

    kbPopup: TsgcVCLKeyboardPopup;

procedure TFormMain.cbLayoutChange(Sender: TObject);
var
  oLayout: TsgcKeyboardLayout;
begin
  oLayout := sgcKeyboardLayout(cbLayout.ItemIndex);
  if oLayout = nil then
    Exit;
  // a layout outside Layouts is shown too; the layout key goes on with the
  // names of Layouts
  kbDocked.Layout := oLayout.Name;
  kbPopup.Layout := oLayout.Name;
  lblStatus.Caption := 'Layout: ' + oLayout.DisplayName + '.';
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

procedure TFormMain.pcMainChange(Sender: TObject);
begin
  // the popup opens for every edit of the form with AutoPopupAll: only on
  // the Popup keyboard page, the Docked keyboard page has its own keyboard
  kbPopup.ClosePopup;
  kbPopup.AutoPopupAll := pcMain.ActivePage = tsPopup;
  if pcMain.ActivePage = tsPopup then
    lblStatus.Caption := 'Click an edit: the keyboard opens under it.'
  else
    lblStatus.Caption := 'The keyboard writes to the focused control.';
end;

procedure TFormMain.cbPositionChange(Sender: TObject);
begin
  kbPopup.ClosePopup;
  if cbPosition.ItemIndex = 1 then
    kbPopup.PopupPosition := kppBottomOfForm
  else
    kbPopup.PopupPosition := kppBelowControl;
end;

procedure TFormMain.chkCloseOnEnterClick(Sender: TObject);
begin
  kbPopup.CloseOnEnter := chkCloseOnEnter.Checked;
end;

procedure TFormMain.kbLayoutChange(Sender: TObject);
begin
  // the layout key moved to the next name of Layouts
  if Sender = kbDocked then
  begin
    DoSelectLayout(kbDocked.Layout);
    kbPopup.Layout := kbDocked.Layout;
  end
  else
  begin
    DoSelectLayout(kbPopup.Layout);
    kbDocked.Layout := kbPopup.Layout;
  end;
  lblStatus.Caption := 'The layout key selected ' + cbLayout.Text + '.';
end;

procedure TFormMain.kbPopupEnterKey(Sender: TObject);
begin
  lblStatus.Caption := 'Enter on ' + DoControlName(kbPopup.Target) + '.';
end;

procedure TFormMain.kbPopupHide(Sender: TObject);
begin
  lblStatus.Caption := 'The Hide key closed the popup keyboard.';
end;

```

