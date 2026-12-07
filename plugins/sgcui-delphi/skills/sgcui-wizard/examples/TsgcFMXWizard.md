# TsgcFMXWizard - Example

Extracted from `ERP_Wizard_NewCustomer.pas` in the **Suite/FMX/ERP** demo: the interface `uses` clause, the `TsgcFMXWizard` instance declarations and the routines that use them.

API reference: [TsgcFMXWizard](../reference/api/TsgcFMXWizard.md)
Source demo: `Suite/FMX/ERP` (file `ERP_Wizard_NewCustomer.pas`)

```pascal
uses
  System.Types, System.UITypes, System.Variants, FMX.Types, FMX.Dialogs,
  FMX.Controls.Presentation, FMX.ListBox, FMX.Edit, FMX.Objects,
  FMX.Layouts, System.SysUtils, System.Classes, FMX.Graphics, FMX.Controls,
  FMX.Forms, FMX.StdCtrls, System.Math, ERP_Module, ERP_Data,
  // sgc
  sgcUICore_Canvas, sgcUICore_Theme, sgcUICore_Theme_FMX, sgcWizard_Model,
  sgcWizard_FMX, sgcEditors_Types, sgcEditors_FMX_Value, sgcMaps_Classes,
  sgcMaps_FMX;

    wizNewCustomer: TsgcFMXWizard;

procedure TFormERPWizardNewCustomer.FormCreate(Sender: TObject);
var
  vList: TStringList;
  i: Integer;
begin
  FTheme := utLight;
  // the field change handlers validate from here on (the .dfm is loaded)
  FReady := True;
  FCaps := [lblCodeCaption, lblName, lblTaxId, lblContact, lblEmail, lblPhone,
    lblAddress, lblCity, lblSegment, lblCredit, lblRep, lblRating];
  FErrors := [lblErrName, lblErrTaxId, lblErrContact, lblErrEmail, lblErrPhone,
    lblErrAddress, lblErrCity, lblErrSegment, lblErrCredit];
  FHints := [lblCompanyIntro, lblContactIntro, lblTermsHint, lblReviewIntro];
  FEditBorders := [pnlNameBorder, pnlTaxIdBorder, pnlContactBorder,
    pnlEmailBorder, pnlPhoneBorder, pnlAddressBorder];
  FEditBoxes := [pnlNameBox, pnlTaxIdBox, pnlContactBox, pnlEmailBox,
    pnlPhoneBox, pnlAddressBox];
  FEdits := [edtName, edtTaxId, edtContact, edtEmail, edtPhone, edtAddress];
  FRevCaps := [lblRevCodeCap, lblRevCompanyCap, lblRevTaxIdCap,
    lblRevContactCap, lblRevEmailCap, lblRevPhoneCap, lblRevAddressCap,
    lblRevCityCap, lblRevSegmentCap, lblRevCreditCap, lblRevRepCap,
    lblRevRatingCap];
  FRevVals := [lblRevCode, lblRevCompany, lblRevTaxId, lblRevContact,
    lblRevEmail, lblRevPhone, lblRevAddress, lblRevCity, lblRevSegment,
    lblRevCredit, lblRevRep, lblRevRating];
  // values from the data module
  lblCode.Text := ERPData.NextCustomerCode;
  for i := 0 to ERPData.Cities.Count - 1 do
    cbxCity.Items.Add(ERPData.Cities[i].Name);
  mapCity.Layers[0].CacheFolder := IncludeTrailingPathDelimiter
    (GetEnvironmentVariable('TEMP')) + 'sgcUIERP_tiles\osm';
  vList := TStringList.Create;
  try
    vList.Sorted := True;
    vList.Duplicates := dupIgnore;
    for i := 0 to ERPData.Customers.Count - 1 do
      vList.Add(ERPData.Customers[i].Segment);
    cbxSegment.Items.Assign(vList);
  finally
    vList.Free;
  end;
  edtCredit.FormatSettings := GFS;
  for i := 0 to ERPData.Users.Count - 1 do
    if ERPData.Users[i].Department = 'Sales' then
      cbxRep.Items.AddObject(ERPData.Users[i].Name, ERPData.Users[i]);
  cbxRep.ItemIndex := 0;
  wizNewCustomer.GoToPage(0);
  DoValidatePage(0, False);
  DoSnapshotView;
end;

procedure TFormERPWizardNewCustomer.DoSnapshotView;
var
  i, vStep: Integer;
  vView: string;
  vErrors: Boolean;
begin
  // /snapshot wizard.<step>[e]: a sample customer on step 1..5, with 'e'
  // the step shows its validation messages (screenshots of every step)
  vView := '';
  for i := 1 to ParamCount - 1 do
    if SameText(ParamStr(i), '/snapshot') then
    begin
      vView := LowerCase(ParamStr(i + 1));
      Break;
    end;
  if Pos('wizard.', vView) <> 1 then
    Exit;
  vView := Copy(vView, 8, MaxInt);
  vErrors := (vView <> '') and (vView[Length(vView)] = 'e');
  if vErrors then
    Delete(vView, Length(vView), 1);
  vStep := EnsureRange(StrToIntDef(vView, 1), 1, 5) - 1;
  edtName.Text := 'Nordwind Logistik GmbH';
  edtTaxId.Text := 'DE811907980';
  edtContact.Text := 'Katrin Vogel';
  edtEmail.Text := 'k.vogel@nordwind-logistik.example';
  edtPhone.Text := '+49 40 3861 2200';
  edtAddress.Text := 'Am Sandtorkai 41';
  cbxCity.ItemIndex := cbxCity.Items.IndexOf('Hamburg');
  if cbxCity.ItemIndex < 0 then
    for i := 0 to ERPData.Cities.Count - 1 do
      if ERPData.Cities[i].Country = 'Germany' then
      begin
        cbxCity.ItemIndex := cbxCity.Items.IndexOf(ERPData.Cities[i].Name);
        Break;
      end;
  DoUpdateCity;
  cbxSegment.ItemIndex := Max(0, cbxSegment.Items.IndexOf('Retail'));
  edtCredit.Value := 60000;
  rtgRating.Value := 4;
  if vErrors then
    case vStep of
      0:
        begin
          edtName.Text := ERPData.Customers[0].Name;
          edtTaxId.Text := '811907';
        end;
      1:
        begin
          edtContact.Text := '';
          edtEmail.Text := 'k.vogel@nordwind';
          edtPhone.Text := '040 / call me';
        end;
      2:
        begin
          edtAddress.Text := '';
          cbxCity.ItemIndex := -1;
          DoUpdateCity;
        end;
      3:
        begin
          cbxSegment.ItemIndex := -1;
          edtCredit.Value := 400000;
        end;
    end;
  wizNewCustomer.GoToPage(vStep);
  for i := 0 to 4 do
    DoValidatePage(i, vErrors and (i = vStep));
  // no focused field with selected text in the screenshot
  for i := 0 to High(FEdits) do
    FEdits[i].SelStart := Length(FEdits[i].Text);
  wizNewCustomer.SetFocus;
end;

function TFormERPWizardNewCustomer.DoValidatePage(aIndex: Integer;
  aShow: Boolean): Boolean;
var
  vText: string;
  i: Integer;

  procedure DoCheck(aLabel: TLabel; const aError: string);
  begin
    DoSetError(aLabel, aError, aShow);
    if aError <> '' then
      Result := False;
  end;

begin
  Result := True;
  case aIndex of
    0:
      begin
        vText := Trim(edtName.Text);
        if vText = '' then
          DoCheck(lblErrName, 'The company name is required')
        else if Length(vText) < 3 then
          DoCheck(lblErrName, 'At least 3 characters')
        else
        begin
          DoCheck(lblErrName, '');
          for i := 0 to ERPData.Customers.Count - 1 do
            if SameText(ERPData.Customers[i].Name, vText) then
              DoCheck(lblErrName, 'A customer with this name already exists');
        end;
        vText := Trim(edtTaxId.Text);
        if (vText <> '') and ((Length(vText) < 8) or (Length(vText) > 14) or
          not CharInSet(vText[1], ['A' .. 'Z'])) then
          DoCheck(lblErrTaxId, 'Country prefix and 6 to 12 characters')
        else
          DoCheck(lblErrTaxId, '');
      end;
    1:
      begin
        if Trim(edtContact.Text) = '' then
          DoCheck(lblErrContact, 'The contact name is required')
        else
          DoCheck(lblErrContact, '');
        if Trim(edtEmail.Text) = '' then
          DoCheck(lblErrEmail, 'The e-mail is required')
        else if not DoValidEmail(Trim(edtEmail.Text)) then
          DoCheck(lblErrEmail, 'Enter a valid e-mail, like name@company.com')
        else
          DoCheck(lblErrEmail, '');
        if (Trim(edtPhone.Text) <> '') and not DoValidPhone(edtPhone.Text) then
          DoCheck(lblErrPhone, 'Digits, spaces and + only, 7 to 15 digits')
        else
          DoCheck(lblErrPhone, '');
      end;
    2:
      begin
        if Trim(edtAddress.Text) = '' then
          DoCheck(lblErrAddress, 'The street address is required')
        else
          DoCheck(lblErrAddress, '');
        if cbxCity.ItemIndex < 0 then
          DoCheck(lblErrCity, 'Choose the city')
        else
          DoCheck(lblErrCity, '');
      end;
    3:
      begin
        if cbxSegment.ItemIndex < 0 then
          DoCheck(lblErrSegment, 'Choose the segment')
        else
          DoCheck(lblErrSegment, '');
        if (edtCredit.Value < CS_CREDIT_MIN) or (edtCredit.Value > CS_CREDIT_MAX)
        then
          DoCheck(lblErrCredit, Format('Between %s and %s EUR',
            [FormatFloat('#,##0', CS_CREDIT_MIN, GFS), FormatFloat('#,##0',
            CS_CREDIT_MAX, GFS)]))
        else
          DoCheck(lblErrCredit, '');
      end;
  end;
  if aIndex < 4 then
  begin
    if Result then
    begin
      if wizNewCustomer.Stepper.Steps.Items[aIndex].State = wssError then
        wizNewCustomer.Stepper.Steps.Items[aIndex].State := wssActive;
    end
    else if aShow then
      wizNewCustomer.Stepper.Steps.Items[aIndex].State := wssError;
  end;
end;

{ ... truncated, see the full demo at Suite/FMX/ERP/ERP_Wizard_NewCustomer.pas }
```

