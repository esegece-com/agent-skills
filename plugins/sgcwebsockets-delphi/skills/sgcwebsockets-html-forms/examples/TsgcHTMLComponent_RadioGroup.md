# TsgcHTMLComponent_RadioGroup - Example

Extracted from `sgcWMS_Pages.pas` in the **60.HTML/01.RunTime/13.Warehouse** demo: the interface `uses` clause, the `TsgcHTMLComponent_RadioGroup` instance declarations and the routines that use them.

API reference: [TsgcHTMLComponent_RadioGroup](../reference/api/TsgcHTMLComponent_RadioGroup.md)
Source demo: `60.HTML/01.RunTime/13.Warehouse` (file `sgcWMS_Pages.pas`)

```pascal
uses
  System.SysUtils, System.Classes,
  // sgc
  sgcWMS_Types, sgcWMS_DB;

  oRadio: TsgcHTMLComponent_RadioGroup;

function TWMSPages.BuildMovementsPage(const aCtx: TWMSPageCtx;
  const aFilter: TWMSListFilter): string;
var
  oRoot: TsgcHTMLNodeList;
  oGrid: TsgcHTMLComponent_Grid;
  oPag: TsgcHTMLComponent_Pagination;
  oData: TWMSDataSet;
  oForm: TsgcHTMLForm;
  oRow: TsgcHTMLRow;
  oInput: TsgcHTMLComponent_InputGroup;
  oRadio: TsgcHTMLComponent_RadioGroup;
  oDate: TsgcHTMLComponent_DatePicker;
  oBtn: TsgcHTMLButton;
  vTotal, vPages: Integer;
  vQS: string;
  vFilterHTML, vTableHTML: string;
  vBody: string;
begin
  vTotal := FDB.CountMovements(aFilter.Search, aFilter.Kind, aFilter.DateFrom,
    aFilter.DateTo);
  vPages := Ceil(vTotal / CS_WMS_PAGE_SIZE);
  if vPages < 1 then
    vPages := 1;
  // The page parameter must come last and appear once (see ProductBaseURL).
  vQS := '?';
  if aFilter.Search <> '' then
    vQS := vQS + 'q=' + UrlEnc(aFilter.Search) + '&';
  if aFilter.Kind <> '' then
    vQS := vQS + 'kind=' + UrlEnc(aFilter.Kind) + '&';
  if aFilter.DateFrom <> '' then
    vQS := vQS + 'from=' + UrlEnc(aFilter.DateFrom) + '&';
  if aFilter.DateTo <> '' then
    vQS := vQS + 'to=' + UrlEnc(aFilter.DateTo) + '&';

  oRoot := TsgcHTMLNodeList.Create;
  try
    oForm := TsgcHTMLForm.Create;
    try
      oForm.Method := 'GET';
      oForm.Action := '/stock/movements';
      oForm.CSSClass := 'mb-3';
      oRow := TsgcHTMLRow.Create;
      oRow.CSSClass := 'g-2 align-items-end';

      oInput := TsgcHTMLComponent_InputGroup.Create(nil);
      try
        oInput.GroupID := 'wmsMovSearch';
        oInput.PrependText := 'Search';
        oInput.InputName := 'q';
        oInput.InputValue := SafeInputValue(aFilter.Search);
        oInput.Placeholder := 'SKU, product or reference';
        oRow.Col(cw5).AddRaw(oInput.HTML);
      finally
        oInput.Free;
      end;

      // The library has no DateRangePicker, so the range is two DatePickers
      // that post 'from' and 'to'.
      oDate := TsgcHTMLComponent_DatePicker.Create(nil);
      try
        oDate.DatePickerID := 'wmsMovFrom';
        oDate.ElementName := 'from';
        oDate.Label_ := 'From';
        oDate.Mode := dmDate;
        oDate.Value := aFilter.DateFrom;
        oRow.Col(cw2).AddRaw(oDate.HTML);
      finally
        oDate.Free;
      end;

      oDate := TsgcHTMLComponent_DatePicker.Create(nil);
      try
        oDate.DatePickerID := 'wmsMovTo';
        oDate.ElementName := 'to';
        oDate.Label_ := 'To';
        oDate.Mode := dmDate;
        oDate.Value := aFilter.DateTo;
        oRow.Col(cw2).AddRaw(oDate.HTML);
      finally
        oDate.Free;
      end;

      oRadio := TsgcHTMLComponent_RadioGroup.Create(nil);
      try
        oRadio.RadioGroupID := 'wmsMovKind';
        oRadio.ElementName := 'kind';
        oRadio.Label_ := 'Movement kind';
        oRadio.InlineLayout := True;
        oRadio.Items.Add('all');
        oRadio.Items.Add('receipt');
        oRadio.Items.Add('putaway');
        oRadio.Items.Add('pick');
        oRadio.Items.Add('adjust');
        oRadio.Items.Add('count');
        oRadio.SelectedIndex := oRadio.Items.IndexOf(LowerCase(aFilter.Kind));
        if oRadio.SelectedIndex < 0 then
          oRadio.SelectedIndex := 0;
        oRow.Col(cw12).AddRaw(oRadio.HTML);
      finally
        oRadio.Free;
      end;

      oBtn := TsgcHTMLButton.Create('Apply', bsOutlinePrimary);
      oBtn.ButtonType := 'submit';
      oBtn.CSSClass := 'w-100';
      oRow.Col(cw3).Add(oBtn);
      oForm.Add(oRow);
      vFilterHTML := oForm.HTML;
    finally
      oForm.Free;
    end;

    oGrid := TsgcHTMLComponent_Grid.Create(nil);
    try
      oGrid.TableID := 'wmsMovGrid';
      oGrid.Responsive := True;
      oGrid.Striped := True;
      oGrid.ShowSort := True;
      oGrid.CSSClass := 'wms-tight';
      oGrid.EmptyText := 'No movements match.';
      oData := FDB.OpenMovements(aFilter.Search, aFilter.Kind,
        aFilter.DateFrom, aFilter.DateTo, aFilter.Sort, aFilter.Dir,
        aFilter.Page, CS_WMS_PAGE_SIZE);
      try
        SetLabels(oData, ['created_at', 'When', 'kind', 'Kind', 'sku', 'SKU',
          'name', 'Product', 'qty', 'Quantity', 'from_code', 'From',
          'to_code', 'To', 'reference', 'Reference', 'user_name', 'User']);
        oGrid.LoadFromDataSet(oData.DataSet, ['created_at', 'kind', 'sku',
          'name', 'qty', 'from_code', 'to_code', 'reference', 'user_name']);
      finally
        oData.Free;
      end;
      vTableHTML := oGrid.HTML;
    finally
      oGrid.Free;
    end;

    if vPages > 1 then
    begin
      oPag := TsgcHTMLComponent_Pagination.Create(nil);
      try
        oPag.PaginationID := 'wmsMovPag';
        oPag.CurrentPage := aFilter.Page;
        oPag.TotalPages := vPages;
        oPag.TotalItems := vTotal;
        oPag.PageSize := CS_WMS_PAGE_SIZE;
        oPag.BaseURL := '/stock/movements' + vQS + 'page=';
        oPag.ContentAlign := paCenter;
        oPag.MaxVisible := 7;
        vTableHTML := vTableHTML + oPag.HTML;
      finally
        oPag.Free;
      end;
    end;

    oRoot.AddRaw(Card('Movement ledger', FmtInt(vTotal) +
      ' movements recorded. Every receipt, put-away, pick, adjustment and ' +
      'count writes one row here.', vFilterHTML + vTableHTML));
    vBody := oRoot.HTML;
  finally
    oRoot.Free;
  end;
  Result := BuildShell(aCtx, 'Movements', vBody, ['Dashboard', '/',
    'Stock', '/stock', 'Movements', '']);
end;

```

