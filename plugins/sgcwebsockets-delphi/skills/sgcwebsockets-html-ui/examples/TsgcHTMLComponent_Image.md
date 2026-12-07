# TsgcHTMLComponent_Image - Example

Extracted from `sgcPOS_Pages.pas` in the **60.HTML/01.RunTime/14.POS** demo: the interface `uses` clause, the `TsgcHTMLComponent_Image` instance declarations and the routines that use them.

API reference: [TsgcHTMLComponent_Image](../reference/api/TsgcHTMLComponent_Image.md)
Source demo: `60.HTML/01.RunTime/14.POS` (file `sgcPOS_Pages.pas`)

```pascal
uses
  System.SysUtils, System.Classes,
  // Data
  Data.DB,
  // sgc
  sgcPOS_Types, sgcPOS_DB;

  oImage: TsgcHTMLComponent_Image;

procedure TPOSPages.BuildComponentCSS;
var
  oList: TStringList;

  procedure Take(aComp: TsgcHTMLComponent);
  var
    vCSS: string;
  begin
    try
      vCSS := TsgcHTMLComponentCSS(aComp).GetCSS;
      if (vCSS <> '') and (oList.IndexOf(aComp.ClassName) < 0) then
      begin
        oList.Add(aComp.ClassName);
        FComponentCSS := FComponentCSS + vCSS;
      end;
    finally
      aComp.Free;
    end;
  end;

begin
  FComponentCSS := '';
  oList := TStringList.Create;
  try
    Take(TsgcHTMLComponent_NumPad.Create(nil));
    Take(TsgcHTMLComponent_CameraScanner.Create(nil));
    Take(TsgcHTMLComponent_CommandPalette.Create(nil));
    Take(TsgcHTMLComponent_EmptyState.Create(nil));
    Take(TsgcHTMLComponent_Modal.Create(nil));
    Take(TsgcHTMLComponent_Toast.Create(nil));
    Take(TsgcHTMLComponent_Snackbar.Create(nil));
    Take(TsgcHTMLComponent_ButtonGroup.Create(nil));
    Take(TsgcHTMLComponent_InputGroup.Create(nil));
    Take(TsgcHTMLComponent_Badge.Create(nil));
    Take(TsgcHTMLComponent_Chip.Create(nil));
    Take(TsgcHTMLComponent_Avatar.Create(nil));
    Take(TsgcHTMLComponent_Popover.Create(nil));
    Take(TsgcHTMLComponent_ContextMenu.Create(nil));
    Take(TsgcHTMLComponent_Carousel.Create(nil));
    Take(TsgcHTMLComponent_Image.Create(nil));
    Take(TsgcHTMLComponent_Panel.Create(nil));
    Take(TsgcHTMLComponent_Splitter.Create(nil));
    Take(TsgcHTMLComponent_Toolbar.Create(nil));
    Take(TsgcHTMLComponent_NavBar.Create(nil));
    Take(TsgcHTMLComponent_Dropdown.Create(nil));
    Take(TsgcHTMLComponent_Grid.Create(nil));
    Take(TsgcHTMLComponent_DataTable.Create(nil));
    Take(TsgcHTMLComponent_Pagination.Create(nil));
    Take(TsgcHTMLComponent_Tabs.Create(nil));
    Take(TsgcHTMLComponent_StatCard.Create(nil));
    Take(TsgcHTMLComponent_Chart.Create(nil));
    Take(TsgcHTMLComponent_Sparkline.Create(nil));
    Take(TsgcHTMLComponent_Gauge.Create(nil));
    Take(TsgcHTMLComponent_Heatmap.Create(nil));
    Take(TsgcHTMLComponent_PivotTable.Create(nil));
    Take(TsgcHTMLComponent_Rating.Create(nil));
    Take(TsgcHTMLComponent_Timeline.Create(nil));
    Take(TsgcHTMLComponent_AuditTrail.Create(nil));
    Take(TsgcHTMLComponent_UserManagement.Create(nil));
    Take(TsgcHTMLComponent_RolesPermissions.Create(nil));
    Take(TsgcHTMLComponent_Form.Create(nil));
    Take(TsgcHTMLComponent_Select.Create(nil));
    Take(TsgcHTMLComponent_DateRangePicker.Create(nil));
    Take(TsgcHTMLComponent_Login.Create(nil));
    Take(TsgcHTMLComponent_WebAuthnLogin.Create(nil));
  finally
    oList.Free;
  end;
end;

function TPOSPages.BuildPromotionsPage(const aPromos: TArray<TPOSPromotion>;
  const aCats: TArray<TPOSCategory>; const aCtx: TPOSPageCtx): string;
var
  oRoot: TsgcHTMLNodeList;
  oRow: TsgcHTMLContainer;
  oCol: TsgcHTMLContainer;
  oCard: TsgcHTMLCard;
  oImage: TsgcHTMLComponent_Image;
  oBadge: TsgcHTMLComponent_Badge;
  oDesc: TsgcHTMLDescriptionList;
  oForm: TsgcHTMLComponent_Form;
  oField: TsgcHTMLFormField;
  vI: Integer;
  vBody: string;
begin
  oRoot := TsgcHTMLNodeList.Create;
  try
    oRow := TsgcHTMLContainer.Create('div');
    oRow.CSSClass := 'row g-3';
    oRoot.Add(oRow);

    for vI := 0 to High(aPromos) do
    begin
      oCol := oRow.Children.AddElement('div', '', 'col-12 col-md-6 col-xl-4');
      oCard := TsgcHTMLCard.Create;
      try
        oCard.CSSClass := 'h-100 shadow-sm';
        oCard.BodyClass := 'card-body';
        oImage := TsgcHTMLComponent_Image.Create(nil);
        try
          oImage.Src := '/promo/' + IntToStr(aPromos[vI].Id) + '.svg';
          oImage.Alt := aPromos[vI].Name;
          oImage.Shape := isRounded;
          oImage.CSSWidth := '100%';
          oImage.LazyLoad := True;
          oCard.Body.AddRaw(oImage.HTML);
        finally
          oImage.Free;
        end;
        oCard.Body.AddElement('div', aPromos[vI].Name, 'fw-bold mt-2');
        oBadge := TsgcHTMLComponent_Badge.Create(nil);
        try
          oBadge.Text := aPromos[vI].Kind;
          oBadge.Color := bgInfo;
          oBadge.Pill := True;
          oCard.Body.AddRaw(oBadge.HTML);
        finally
          oBadge.Free;
        end;
        oDesc := TsgcHTMLDescriptionList.Create;
        oDesc.CSSClass := 'row small mt-2 mb-0';
        oDesc.TermClass := 'col-5 text-muted fw-normal';
        oDesc.DescClass := 'col-7 text-end mb-0';
        oDesc.AddItem('Value', sgcHTMLFloatToStr(aPromos[vI].Value, 2));
        oDesc.AddItem('From', WhenStr(aPromos[vI].StartsAt));
        oDesc.AddItem('To', WhenStr(aPromos[vI].EndsAt));
        oCard.Body.Add(oDesc);
        oCol.AddRaw(oCard.HTML);
      finally
        oCard.Free;
      end;
    end;

    oCol := oRow.Children.AddElement('div', '', 'col-12 col-xl-4');
    oCard := TsgcHTMLCard.Create;
    oCard.CSSClass := 'shadow-sm';
    oCard.BodyClass := 'card-body';
    oCard.Title := 'New promotion';
    oForm := TsgcHTMLComponent_Form.Create(nil);
    try
      oForm.FormID := 'pos-promo-form';
      oForm.Action := '/promotions/save';
      oForm.Method := fmPost;
      oForm.SubmitText := 'Save promotion';
      oForm.SubmitStyle := bsDanger;
      oField := oForm.Fields.Add;
      oField.FieldType := ftNumber;
      oField.Name := 'id';
      oField.Label_ := 'Id (blank for a new one)';
      oField := oForm.Fields.Add;
      oField.Name := 'name';
      oField.Label_ := 'Name';
      oField.Required := True;
      oField := oForm.Fields.Add;
      oField.FieldType := ftSelect;
      oField.Name := 'kind';
      oField.Label_ := 'Kind';
      oField.Options.Add('percent=Percent off');
      oField.Options.Add('amount=Amount off');
      oField.Options.Add('bundle=Bundle');
      oField := oForm.Fields.Add;
      oField.FieldType := ftNumber;
      oField.Name := 'value';
      oField.Label_ := 'Value';
      oField.Value := '10';
      oField := oForm.Fields.Add;
      oField.FieldType := ftSelect;
      oField.Name := 'category_id';
      oField.Label_ := 'Category';
      oField.Options.Add('0=Any');
      for vI := 0 to High(aCats) do
        oField.Options.Add(IntToStr(aCats[vI].Id) + '=' + aCats[vI].Name);
      oField := oForm.Fields.Add;
      oField.FieldType := ftDate;
      oField.Name := 'starts_at';
      oField.Label_ := 'Starts';
      oField.Value := FormatDateTime('yyyy-mm-dd', Date);
      oField := oForm.Fields.Add;
      oField.FieldType := ftDate;
      oField.Name := 'ends_at';
      oField.Label_ := 'Ends';
      oField.Value := FormatDateTime('yyyy-mm-dd', IncDay(Date, 30));
      oCard.Body.AddRaw(oForm.HTML);
    finally
      oForm.Free;
    end;
    oCol.Add(oCard);

    vBody := oRoot.HTML;
  finally
    oRoot.Free;
  end;
  Result := BuildPageShell('Promotions', vBody, aCtx);
end;

```

