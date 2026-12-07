# TsgcHTMLComponent_DataTable - Example

Extracted from `sgcWMS_Pages.pas` in the **60.HTML/01.RunTime/13.Warehouse** demo: the interface `uses` clause, the `TsgcHTMLComponent_DataTable` instance declarations and the routines that use them.

API reference: [TsgcHTMLComponent_DataTable](../reference/api/TsgcHTMLComponent_DataTable.md)
Source demo: `60.HTML/01.RunTime/13.Warehouse` (file `sgcWMS_Pages.pas`)

```pascal
uses
  System.SysUtils, System.Classes,
  // sgc
  sgcWMS_Types, sgcWMS_DB;

  oTable: TsgcHTMLComponent_DataTable;
  oTable: TsgcHTMLComponent_DataTable;

function TWMSPages.BuildProductListPage(const aCtx: TWMSPageCtx;
  const aFilter: TWMSListFilter): string;
var
  oRoot: TsgcHTMLNodeList;
  oBar: TsgcHTMLComponent_Toolbar;
  oForm: TsgcHTMLForm;
  oRow: TsgcHTMLRow;
  oInput: TsgcHTMLComponent_InputGroup;
  oSel: TsgcHTMLComponent_Select;
  oBtn: TsgcHTMLButton;
  oData: TWMSDataSet;
  oPanel: TsgcHTMLContainer;
  oTable: TsgcHTMLContainer;
  vFilterHTML: string;
  vBody: string;
begin
  oRoot := TsgcHTMLNodeList.Create;
  try
    // ---- toolbar ---- //
    oBar := TsgcHTMLComponent_Toolbar.Create(nil);
    try
      oBar.ToolbarID := 'wmsProdBar';
      oBar.AddButton('Export XLSX', bsOutlineSecondary,
        '/products/export.xlsx' + ProductQS(aFilter, aFilter.Page));
      oBar.AddButton('Export PDF', bsOutlineSecondary, '/products/export.pdf' +
        ProductQS(aFilter, aFilter.Page));
      oBar.AddSeparator;
      oBar.AddButton('Stock on hand', bsOutlinePrimary, '/stock');
      oRoot.AddRaw(oBar.HTML);
    finally
      oBar.Free;
    end;

    // The New button has to be an htmx trigger, so it is emitted as its own
    // node right after the toolbar rather than as a toolbar link.
    oBtn := TsgcHTMLButton.Create('New product', bsWarning);
    try
      oBtn.CSSClass := 'mb-3';
      oBtn.Attributes := 'hx-get="/products/form" ' +
        'hx-target="#wmsProductForm" hx-swap="innerHTML"';
      oRoot.AddRaw(oBtn.HTML);
    finally
      oBtn.Free;
    end;

    // ---- filter form: InputGroup + Select ---- //
    oForm := TsgcHTMLForm.Create;
    try
      oForm.Method := 'GET';
      oForm.Action := '/products';
      oForm.CSSClass := 'mb-3';
      oRow := TsgcHTMLRow.Create;
      oRow.CSSClass := 'g-2 align-items-end';

      oInput := TsgcHTMLComponent_InputGroup.Create(nil);
      try
        oInput.GroupID := 'wmsProdSearch';
        oInput.PrependText := 'Search';
        oInput.InputName := 'q';
        oInput.InputValue := SafeInputValue(aFilter.Search);
        oInput.Placeholder := 'SKU, description or barcode';
        oRow.Col(cw6).AddRaw(oInput.HTML);
      finally
        oInput.Free;
      end;

      oSel := TsgcHTMLComponent_Select.Create(nil);
      try
        oSel.SelectID := 'wmsProdCat';
        oSel.ElementName := 'cat';
        oSel.Placeholder := 'Every category';
        oData := FDB.OpenCategories;
        try
          oSel.LoadFromDataSet(oData.DataSet, 'category', 'category');
        finally
          oData.Free;
        end;
        if aFilter.Category <> '' then
          oSel.AddOption(aFilter.Category, aFilter.Category, True);
        oRow.Col(cw4).AddRaw(oSel.HTML);
      finally
        oSel.Free;
      end;

      oBtn := TsgcHTMLButton.Create('Filter', bsOutlinePrimary);
      oBtn.ButtonType := 'submit';
      oBtn.CSSClass := 'w-100';
      oRow.Col(cw2).Add(oBtn);

      oForm.Add(oRow);
      vFilterHTML := oForm.HTML;
    finally
      oForm.Free;
    end;

    // ---- form panel (htmx target) ---- //
    oPanel := TsgcHTMLContainer.Create('div');
    try
      oPanel.ID := 'wmsProductForm';
      oRoot.AddRaw(oPanel.HTML);
    finally
      oPanel.Free;
    end;

    // ---- table panel (htmx target) ---- //
    oTable := TsgcHTMLContainer.Create('div');
    try
      oTable.ID := 'wmsProductsTable';
      oTable.AddRaw(BuildProductTableFragment(aFilter));
      oRoot.AddRaw(Card('Product catalogue',
        'Search, sort and paging all happen in SQL. The table is a Grid; ' +
        'the pager is the Pagination component.', vFilterHTML + oTable.HTML));
    finally
      oTable.Free;
    end;

    vBody := oRoot.HTML;
  finally
    oRoot.Free;
  end;
  Result := BuildShell(aCtx, 'Products', vBody, ['Dashboard', '/',
    'Products', '']);
end;

function TWMSPages.BuildInboundListPage(const aCtx: TWMSPageCtx;
  const aFilter: TWMSListFilter): string;
var
  oRoot: TsgcHTMLNodeList;
  oTable: TsgcHTMLComponent_DataTable;
  oData: TWMSDataSet;
  oEmpty: TsgcHTMLComponent_EmptyState;
  vBody: string;
begin
  oRoot := TsgcHTMLNodeList.Create;
  try
    oData := FDB.OpenPurchaseOrders(aFilter.Status, aFilter.Search);
    try
      if oData.IsEmpty then
      begin
        oEmpty := TsgcHTMLComponent_EmptyState.Create(nil);
        try
          oEmpty.Title := 'No purchase orders';
          oEmpty.Description := 'Nothing matches that status filter.';
          oEmpty.ActionCaption := 'Show every order';
          oEmpty.ActionHref := '/inbound?status=all';
          oEmpty.ActionStyle := bsOutlineSecondary;
          oEmpty.Bordered := True;
          oRoot.AddRaw(oEmpty.HTML);
        finally
          oEmpty.Free;
        end;
      end
      else
      begin
        oTable := TsgcHTMLComponent_DataTable.Create(nil);
        try
          oTable.TableID := 'wmsInbound';
          oTable.Title := 'Purchase orders';
          oTable.ShowSearch := True;
          oTable.SearchPlaceholder := 'Reference or supplier...';
          oTable.ShowRowCount := True;
          oTable.ShowPageSize := True;
          oTable.PageSizes := '10,25,50';
          oTable.Grid.Responsive := True;
          oTable.Grid.CSSClass := 'wms-tight';
          oTable.Grid.ShowSort := True;
          SetLabels(oData, ['reference', 'Reference', 'supplier', 'Supplier',
            'status', 'Status', 'lines', 'Lines', 'qty_ordered', 'Ordered',
            'qty_received', 'Received', 'expected_at', 'Expected',
            'created_at', 'Raised']);
          oTable.LoadFromDataSet(oData.DataSet, 25);
          oRoot.AddRaw(Card('Inbound',
            'DataTable.LoadFromDataSet with client-side search and paging ' +
            'on top of the SQL result.', oTable.HTML));
        finally
          oTable.Free;
        end;
      end;
    finally
      oData.Free;
    end;
    vBody := oRoot.HTML;
  finally
    oRoot.Free;
  end;
  Result := BuildShell(aCtx, 'Inbound', vBody, ['Dashboard', '/',
    'Inbound', '']);
end;

{ ... truncated, see the full demo at 60.HTML/01.RunTime/13.Warehouse/sgcWMS_Pages.pas }
```

