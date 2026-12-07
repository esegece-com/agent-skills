# TsgcFMXLayoutControl - Example

Extracted from `frmMain.pas` in the **Editors/FMX/DataForm** demo: the interface `uses` clause, the `TsgcFMXLayoutControl` instance declarations and the routines that use them.

API reference: [TsgcFMXLayoutControl](../reference/api/TsgcFMXLayoutControl.md)
Source demo: `Editors/FMX/DataForm` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  System.Variants, System.TypInfo, FMX.Types, FMX.Controls, FMX.Forms,
  FMX.Graphics, FMX.StdCtrls, FMX.Objects, FMX.Layouts, FMX.ListBox,
  FMX.Edit, FMX.Memo, FMX.TabControl,
{$IFDEF DXE7}
  FMX.Controls.Presentation,
{$ENDIF}
{$IFDEF DXE8}
  FMX.ScrollBox,
{$ENDIF}
{$IFDEF D10_4}
  FMX.Memo.Types,
{$ENDIF}
  Data.DB,
  FireDAC.Stan.Intf, FireDAC.Stan.Option, FireDAC.Stan.Param,
  FireDAC.Stan.Error, FireDAC.DatS, FireDAC.Phys.Intf, FireDAC.DApt.Intf,
  FireDAC.Comp.DataSet, FireDAC.Comp.Client,
{$IFDEF MSWINDOWS}
  System.Win.Registry,
{$ENDIF}
{$IF CompilerVersion >= 31}
  System.Generics.Collections, System.Net.HttpClient, System.Net.URLClient,
  System.JSON,
{$IFEND}
  // sgc
  sgcUICore_Theme, sgcUICore_Theme_FMX, sgcUICore_AI, sgcEditors_Types,
  sgcEditors_FMX, sgcEditors_FMX_Value, sgcEditors_FMX_Mask,
  sgcEditors_FMX_Date, sgcEditors_FMX_Memo, sgcEditors_Layout,
  sgcEditors_FMX_Layout, sgcEditors_DataForm, sgcEditors_FMX_DataForm;

    layMain: TsgcFMXLayoutControl;

procedure TFormMain.DoBuildFrame;
var
  oLabel: TLabel;

  procedure AddLabel(const aText: string; aX: Single);
  begin
    oLabel := TLabel.Create(Self);
    oLabel.Parent := lytTop;
    oLabel.Text := aText;
    oLabel.Position.X := aX;
    oLabel.Position.Y := 12;
    oLabel.Width := 80;
  end;

begin
  rctRoot := TRectangle.Create(Self);
  rctRoot.Parent := Self;
  rctRoot.Align := DoAlign('Client');
  rctRoot.Stroke.Thickness := 0;
  lytTop := NewBar(rctRoot);
  AddLabel('Theme', 12);
  cbTheme := TComboBox.Create(Self);
  cbTheme.Parent := lytTop;
  cbTheme.Items.Add('Light');
  cbTheme.Items.Add('Dark');
  cbTheme.SetBounds(70, 10, 100, 26);
  cbTheme.OnChange := OnThemeChange;
  chkRTL := TCheckBox.Create(Self);
  chkRTL.Parent := lytTop;
  chkRTL.Text := 'Right to left';
  chkRTL.SetBounds(190, 12, 120, 22);
  chkRTL.OnChange := OnRTLChange;
  AddLabel('Smart Paste', 320);
  cbAI := TComboBox.Create(Self);
  cbAI.Parent := lytTop;
  cbAI.Items.Add('Rule based (no AI)');
  cbAI.Items.Add('Canned AI answer (offline)');
  cbAI.Items.Add('OpenAI (type your key)');
  cbAI.SetBounds(400, 10, 220, 26);
  cbAI.OnChange := OnAIChange;
  AddLabel('OpenAI key', 640);
  edtKey := TEdit.Create(Self);
  edtKey.Parent := lytTop;
  edtKey.Password := True;
  edtKey.SetBounds(720, 10, 280, 26);
  edtKey.OnChange := OnAIChange;
  memLog := TMemo.Create(Self);
  memLog.Parent := rctRoot;
  memLog.Align := DoAlign('Bottom');
  memLog.Height := 90;
  memLog.ReadOnly := True;
  tbcMain := TTabControl.Create(Self);
  tbcMain.Parent := rctRoot;
  tbcMain.Align := DoAlign('Client');
  tabLayout := TTabItem.Create(Self);
  tabLayout.Parent := tbcMain;
  tabLayout.Text := 'Layout';
  tabForm := TTabItem.Create(Self);
  tabForm.Parent := tbcMain;
  tabForm.Text := 'Data form';
  tabObject := TTabItem.Create(Self);
  tabObject.Parent := tbcMain;
  tabObject.Text := 'Object';
  // layout tab
  FLayoutBar := NewBar(tabLayout);
  NewButton(FLayoutBar, 'Save layout', 8, OnSaveLayout);
  memJSON := NewMemo(tabLayout);
  layMain := TsgcFMXLayoutControl.Create(Self);
  layMain.Parent := tabLayout;
  layMain.Align := DoAlign('Client');
  // data form tab
  memSample := NewMemo(tabForm);
  dfCustomers := TsgcFMXDataForm.Create(Self);
  dfCustomers.Parent := tabForm;
  dfCustomers.Align := DoAlign('Client');
  // object tab
  memOrder := NewMemo(tabObject);
  memOrder.ReadOnly := True;
  dfOrder := TsgcFMXDataForm.Create(Self);
  dfOrder.Parent := tabObject;
  dfOrder.Align := DoAlign('Client');
end;

procedure TFormMain.DoBuildLayout;
var
  oRow, oCustomer, oOrder, oNotes, oOptions: TsgcLayoutItem;
  oBar: TLayout;
begin
  oBar := FLayoutBar;
  NewButton(oBar, 'Load layout', 166, OnLoadLayout);
  NewButton(oBar, 'Hide item', 324, OnHideItem);
  oBar := NewBar(tabForm);
  NewButton(oBar, 'Labelled sample', 8, OnLabelled);
  NewButton(oBar, 'E-mail sample', 166, OnMail);
  NewButton(oBar, 'Smart Paste the text', 324, OnPaste);
  NewButton(oBar, 'Undo paste', 482, OnUndo);
  oBar := NewBar(tabObject);
  NewButton(oBar, 'Smart Paste an order', 8, OnPasteOrder);
  NewButton(oBar, 'Show the object', 166, OnShowOrder);

  // the layout positions the controls; AddControl parents them
  layMain.AutoAddControls := False;
  edtName := TEdit.Create(Self);
  edtName.Name := 'edtName';
  edtName.Text := 'Laura Bianchi';
  edtEmail := TEdit.Create(Self);
  edtEmail.Name := 'edtEmail';
  edtEmail.Text := 'laura.bianchi@example.com';
  mskPhone := TsgcFMXMaskEdit.Create(Self);
  mskPhone.Name := 'mskPhone';
  mskPhone.EditMask := '(000) 000-0000;1;_';
  mskPhone.Text := '(555) 123-4567';
  cboCountry := TComboBox.Create(Self);
  cboCountry.Name := 'cboCountry';
  cboCountry.Items.Add('Italy');
  cboCountry.Items.Add('Spain');
  cboCountry.Items.Add('Germany');
  cboCountry.ItemIndex := 0;
  spnQuantity := TsgcFMXSpinEdit.Create(Self);
  spnQuantity.Name := 'spnQuantity';
  spnQuantity.Value := 3;
  curPrice := TsgcFMXCurrencyEdit.Create(Self);
  curPrice.Name := 'curPrice';
  curPrice.Value := 49.9;
  dtpDate := TsgcFMXDatePicker.Create(Self);
  dtpDate.Name := 'dtpDate';
  dtpDate.Date := EncodeDate(2026, 10, 29);
  rtgRating := TsgcFMXRating.Create(Self);
  rtgRating.Name := 'rtgRating';
  rtgRating.Value := 4;
  memNotes := TsgcFMXMemo.Create(Self);
  memNotes.Name := 'memNotes';
  memNotes.Height := 90;
  memNotes.Text := 'Deliver after 10:00.';
  chkGift := TCheckBox.Create(Self);
  chkGift.Name := 'chkGift';
  chkGift.Text := 'Gift wrap';
  chkExpress := TCheckBox.Create(Self);
  chkExpress.Name := 'chkExpress';
  chkExpress.Text := 'Express delivery';

  // a row: two captioned groups with a splitter between them
  oRow := layMain.Items.AddGroup('');
  oRow.Name := 'grpRow';
  oRow.Direction := eldHorizontal;
  oCustomer := oRow.Items.AddGroup('Customer');
  oCustomer.Name := 'grpCustomer';
  FSplitter := oRow.Items.Add;
  FSplitter.Kind := elkSplitter;
  FSplitter.Name := 'splRow';
  oOrder := oRow.Items.AddGroup('Order');
  oOrder.Name := 'grpOrder';
  layMain.AddControl(edtName, 'Name', oCustomer);
  layMain.AddControl(edtEmail, 'E-mail', oCustomer);
  layMain.AddControl(mskPhone, 'Phone', oCustomer);
  layMain.AddControl(cboCountry, 'Country', oCustomer);
  layMain.AddControl(spnQuantity, 'Quantity', oOrder);
  layMain.AddControl(curPrice, 'Unit price', oOrder);
  layMain.AddControl(dtpDate, 'Delivery', oOrder);
  layMain.AddControl(rtgRating, 'Rating', oOrder);
  // under the row: a tabbed group with two pages
  FTabs := layMain.Items.AddTabs;
  FTabs.Name := 'tabsExtra';
  oNotes := FTabs.Items.AddGroup('Notes');
  oNotes.Name := 'pageNotes';
  oOptions := FTabs.Items.AddGroup('Options');
  oOptions.Name := 'pageOptions';
  layMain.AddControl(memNotes, 'Notes', oNotes);
  layMain.AddControl(chkGift, '', oOptions);
  layMain.AddControl(chkExpress, '', oOptions);
  memJSON.Text := layMain.SaveLayout;
end;

procedure TFormMain.DoApplyRTL(aRTL: Boolean);
begin
  // every sgcUI control follows the application direction
  if aRTL then
    sgcUISetApplicationBiDiMode(TBiDiMode.bdRightToLeft, True)
  else
    sgcUISetApplicationBiDiMode(TBiDiMode.bdLeftToRight, True);
  layMain.RefreshLayout;
  dfCustomers.RefreshLayout;
  dfOrder.RefreshLayout;
end;

procedure TFormMain.OnSaveLayout(Sender: TObject);
begin
  memJSON.Text := layMain.SaveLayout;
  DoLog('Layout saved as JSON');
end;

procedure TFormMain.OnLoadLayout(Sender: TObject);
begin
  if layMain.LoadLayout(memJSON.Text) then
    DoLog('Layout loaded')
  else
    DoLog('The JSON in the memo is not a layout');
end;

procedure TFormMain.OnHideItem(Sender: TObject);
begin
  layMain.HideItem('edtEmail');
  DoLog('E-mail item hidden: Load layout brings it back');
end;

{ ... truncated, see the full demo at Editors/FMX/DataForm/frmMain.pas }
```

