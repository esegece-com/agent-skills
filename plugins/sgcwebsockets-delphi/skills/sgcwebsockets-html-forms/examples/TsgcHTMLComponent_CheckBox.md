# TsgcHTMLComponent_CheckBox - Example

Extracted from `sgcWMS_Pages.pas` in the **60.HTML/01.RunTime/13.Warehouse** demo: the interface `uses` clause, the `TsgcHTMLComponent_CheckBox` instance declarations and the routines that use them.

API reference: [TsgcHTMLComponent_CheckBox](../reference/api/TsgcHTMLComponent_CheckBox.md)
Source demo: `60.HTML/01.RunTime/13.Warehouse` (file `sgcWMS_Pages.pas`)

```pascal
uses
  System.SysUtils, System.Classes,
  // sgc
  sgcWMS_Types, sgcWMS_DB;

  oCheck: TsgcHTMLComponent_CheckBox;

function TWMSPages.BuildStockPage(const aCtx: TWMSPageCtx;
  const aFilter: TWMSListFilter): string;
var
  oRoot: TsgcHTMLNodeList;
  oGrid: TsgcHTMLComponent_Grid;
  oPag: TsgcHTMLComponent_Pagination;
  oData: TWMSDataSet;
  oForm: TsgcHTMLForm;
  oRow: TsgcHTMLRow;
  oInput: TsgcHTMLComponent_InputGroup;
  oMulti: TsgcHTMLComponent_MultiSelect;
  oCheck: TsgcHTMLComponent_CheckBox;
  oBtn: TsgcHTMLButton;
  oEmpty: TsgcHTMLComponent_EmptyState;
  vTotal, vPages: Integer;
  vFilterHTML, vTableHTML: string;
  vBody: string;
begin
  vTotal := FDB.CountStock(aFilter.Search, aFilter.Zone, aFilter.BelowMin);
  vPages := Ceil(vTotal / CS_WMS_PAGE_SIZE);
  if vPages < 1 then
    vPages := 1;

  oRoot := TsgcHTMLNodeList.Create;
  try
    // ---- filter bar ---- //
    oForm := TsgcHTMLForm.Create;
    try
      oForm.Method := 'GET';
      oForm.Action := '/stock';
      oForm.CSSClass := 'mb-3';
      oRow := TsgcHTMLRow.Create;
      oRow.CSSClass := 'g-2 align-items-end';

      oInput := TsgcHTMLComponent_InputGroup.Create(nil);
      try
        oInput.GroupID := 'wmsStockSearch';
        oInput.PrependText := 'Search';
        oInput.InputName := 'q';
        oInput.InputValue := SafeInputValue(aFilter.Search);
        oInput.Placeholder := 'SKU, product or bin code';
        oRow.Col(cw5).AddRaw(oInput.HTML);
      finally
        oInput.Free;
      end;

      oMulti := TsgcHTMLComponent_MultiSelect.Create(nil);
      try
        oMulti.MultiSelectID := 'wmsStockZone';
        oMulti.FieldName := 'zone';
        oMulti.Placeholder := 'Every zone';
        oMulti.ShowSearch := False;
        oMulti.MaxSelections := 1;
        oData := FDB.OpenZones;
        try
          oMulti.LoadFromDataSet(oData.DataSet, 'zone', 'zone');
        finally
          oData.Free;
        end;
        oRow.Col(cw3).AddRaw(oMulti.HTML);
      finally
        oMulti.Free;
      end;

      oCheck := TsgcHTMLComponent_CheckBox.Create(nil);
      try
        oCheck.CheckBoxID := 'wmsBelowMin';
        oCheck.ElementName := 'below';
        oCheck.Label_ := 'Below minimum only';
        oCheck.Switch := True;
        oCheck.Checked := aFilter.BelowMin;
        oRow.Col(cw2).AddRaw(oCheck.HTML);
      finally
        oCheck.Free;
      end;

      oBtn := TsgcHTMLButton.Create('Apply', bsOutlinePrimary);
      oBtn.ButtonType := 'submit';
      oBtn.CSSClass := 'w-100';
      oRow.Col(cw2).Add(oBtn);
      oForm.Add(oRow);
      vFilterHTML := oForm.HTML;
    finally
      oForm.Free;
    end;

    if vTotal = 0 then
    begin
      oEmpty := TsgcHTMLComponent_EmptyState.Create(nil);
      try
        oEmpty.Title := 'No stock rows match';
        oEmpty.Description := 'Try another zone, or clear the search.';
        oEmpty.ActionCaption := 'Show all stock';
        oEmpty.ActionHref := '/stock';
        oEmpty.ActionStyle := bsOutlineSecondary;
        oEmpty.Compact := True;
        vTableHTML := oEmpty.HTML;
      finally
        oEmpty.Free;
      end;
    end
    else
    begin
      oGrid := TsgcHTMLComponent_Grid.Create(nil);
      try
        oGrid.TableID := 'wmsStockGrid';
        oGrid.Responsive := True;
        oGrid.Striped := True;
        oGrid.Hover := True;
        oGrid.ShowSort := True;
        oGrid.CSSClass := 'wms-tight';
        oGrid.SavedViews := True;
        oGrid.PersistKey := 'wms.stock';
        oGrid.ShowColumnsMenu := True;
        oData := FDB.OpenStock(aFilter.Search, aFilter.Zone, aFilter.Sort,
          aFilter.Dir, aFilter.BelowMin, aFilter.Page, CS_WMS_PAGE_SIZE);
        try
          SetLabels(oData, ['sku', 'SKU', 'name', 'Product', 'category',
            'Category', 'location', 'Bin', 'zone', 'Zone', 'qty', 'Quantity',
            'min_stock', 'Min', 'value', 'Value']);
          oGrid.LoadFromDataSet(oData.DataSet, ['sku', 'name', 'category',
            'location', 'zone', 'qty', 'min_stock', 'value']);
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
          oPag.PaginationID := 'wmsStockPag';
          oPag.CurrentPage := aFilter.Page;
          oPag.TotalPages := vPages;
          oPag.TotalItems := vTotal;
          oPag.PageSize := CS_WMS_PAGE_SIZE;
          oPag.BaseURL := StockBaseURL(aFilter);
          oPag.ContentAlign := paCenter;
          oPag.MaxVisible := 7;
          vTableHTML := vTableHTML + oPag.HTML;
        finally
          oPag.Free;
        end;
      end;
    end;

    oRoot.AddRaw(Card('Stock on hand',
      FmtInt(vTotal) + ' product/bin rows. Page ' + IntToStr(aFilter.Page) +
      ' of ' + IntToStr(vPages) + '. Search, sort and paging are LIMIT / ' +
      'OFFSET / ORDER BY in SQLite, never an in-memory filter.',
      vFilterHTML + vTableHTML));

    vBody := oRoot.HTML;
  finally
    oRoot.Free;
  end;
  Result := BuildShell(aCtx, 'Stock on hand', vBody, ['Dashboard', '/',
    'Stock', '']);
end;

```

