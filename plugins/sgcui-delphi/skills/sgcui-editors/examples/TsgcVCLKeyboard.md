# TsgcVCLKeyboard - Example

Extracted from `frmMain.pas` in the **Editors/Delphi/Keyboard** demo: the interface `uses` clause, the `TsgcVCLKeyboard` instance declarations and the routines that use them.

API reference: [TsgcVCLKeyboard](../reference/api/TsgcVCLKeyboard.md)
Source demo: `Editors/Delphi/Keyboard` (file `frmMain.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Classes, Graphics, Controls, Forms, StdCtrls,
  ExtCtrls, ComCtrls,
  // sgc
  sgcUICore_Theme, sgcEditors_VCL, sgcEditors_VCL_Memo, sgcEditors_Keyboard,
  sgcEditors_VCL_Keyboard;

    kbDocked: TsgcVCLKeyboard;

procedure TFormMain.FormCreate(Sender: TObject);
var
  i: Integer;
  oLayout: TsgcKeyboardLayout;
begin
  // every layout of the registry: the built in ones and the ones an
  // application adds with sgcKeyboardRegisterLayout
  cbLayout.Items.BeginUpdate;
  try
    cbLayout.Items.Clear;
    for i := 0 to sgcKeyboardLayoutCount - 1 do
    begin
      oLayout := sgcKeyboardLayout(i);
      cbLayout.Items.Add(oLayout.DisplayName + ' (' + oLayout.Name + ')');
    end;
  finally
    cbLayout.Items.EndUpdate;
  end;
  DoSelectLayout(kbDocked.Layout);
  cbTheme.ItemIndex := 0;
  cbPosition.ItemIndex := 0;
  pcMain.ActivePage := tsDocked;
  pcMainChange(pcMain);
  ActiveControl := edtName;
end;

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

procedure TFormMain.btnShowKeyboardClick(Sender: TObject);
begin
  kbDocked.Visible := True;
  btnShowKeyboard.Visible := False;
  if Assigned(kbDocked.Target) and (kbDocked.Target is TWinControl) and
    TWinControl(kbDocked.Target).CanFocus then
    TWinControl(kbDocked.Target).SetFocus;
end;

procedure TFormMain.kbDockedKeyText(Sender: TObject; aTarget: TControl;
  var aText: TsgcKeyboardText);
begin
  // the name is written in capitals; an empty aText would write nothing
  if aTarget = edtName then
    aText := WideUpperCase(aText);
end;

procedure TFormMain.kbDockedEnterKey(Sender: TObject);
begin
  lblStatus.Caption := 'Enter on ' + DoControlName(kbDocked.Target) + '.';
end;

procedure TFormMain.kbDockedHide(Sender: TObject);
begin
  btnShowKeyboard.Visible := True;
  lblStatus.Caption := 'The Hide key hid the keyboard.';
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

```

