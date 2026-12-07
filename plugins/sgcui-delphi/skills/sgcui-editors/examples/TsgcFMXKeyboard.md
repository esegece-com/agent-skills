# TsgcFMXKeyboard - Example

Extracted from `frmMain.pas` in the **Editors/FMX/Keyboard** demo: the interface `uses` clause, the `TsgcFMXKeyboard` instance declarations and the routines that use them.

API reference: [TsgcFMXKeyboard](../reference/api/TsgcFMXKeyboard.md)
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

    kbDocked: TsgcFMXKeyboard;

procedure TFormMain.FormCreate(Sender: TObject);
var
  i: Integer;
  oLayout: TsgcKeyboardLayout;
begin
  // every layout of the registry: the built in ones and the ones an
  // application adds with sgcKeyboardRegisterLayout
  FUpdating := True;
  try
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
  finally
    FUpdating := False;
  end;
  tcMain.ActiveTab := tiDocked;
  tcMainChange(tcMain);
  ActiveControl := edtName;
end;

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

procedure TFormMain.btnShowKeyboardClick(Sender: TObject);
begin
  kbDocked.Visible := True;
  btnShowKeyboard.Visible := False;
  if Assigned(kbDocked.Target) and kbDocked.Target.CanFocus then
    kbDocked.Target.SetFocus;
end;

procedure TFormMain.kbDockedKeyText(Sender: TObject; aTarget: TControl;
  var aText: TsgcKeyboardText);
begin
  // the name is written in capitals; an empty aText would write nothing
  if aTarget = edtName then
    aText := UpperCase(aText);
end;

procedure TFormMain.kbDockedEnterKey(Sender: TObject);
begin
  lblStatus.Text := 'Enter on ' + DoControlName(kbDocked.Target) + '.';
end;

procedure TFormMain.kbDockedHide(Sender: TObject);
begin
  btnShowKeyboard.Visible := True;
  lblStatus.Text := 'The Hide key hid the keyboard.';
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

```

