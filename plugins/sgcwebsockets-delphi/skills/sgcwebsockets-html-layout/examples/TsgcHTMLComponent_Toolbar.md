# TsgcHTMLComponent_Toolbar - Example

Extracted from `sgcWMS_Pages.pas` in the **60.HTML/01.RunTime/13.Warehouse** demo: the interface `uses` clause, the `TsgcHTMLComponent_Toolbar` instance declarations and the routines that use them.

API reference: [TsgcHTMLComponent_Toolbar](../reference/api/TsgcHTMLComponent_Toolbar.md)
Source demo: `60.HTML/01.RunTime/13.Warehouse` (file `sgcWMS_Pages.pas`)

```pascal
uses
  System.SysUtils, System.Classes,
  // sgc
  sgcWMS_Types, sgcWMS_DB;

  oBar: TsgcHTMLComponent_Toolbar;
  oBar: TsgcHTMLComponent_Toolbar;
  oBar: TsgcHTMLComponent_Toolbar;
  oBar: TsgcHTMLComponent_Toolbar;

function TWMSPages.BuildTopbar(const aCtx: TWMSPageCtx; const aTitle: string;
  const aCrumbs: array of string): string;
var
  oBar: TsgcHTMLContainer;
  oLeft: TsgcHTMLContainer;
  oCrumb: TsgcHTMLComponent_Breadcrumb;
  oItem: TsgcHTMLBreadcrumbItem;
  oSide: TsgcHTMLComponent_Sidebar;
  oH: TsgcHTMLHeading;
  vI: Integer;
begin
  oBar := TsgcHTMLContainer.Create('div');
  try
    oBar.CSSClass := 'd-flex flex-wrap gap-2 justify-content-between ' +
      'align-items-center mb-3';

    oLeft := TsgcHTMLContainer.Create('div');
    oLeft.CSSClass := 'd-flex align-items-center gap-2';

    // Hamburger that opens the sidebar as a drawer below 992px.
    oSide := TsgcHTMLComponent_Sidebar.Create(nil);
    try
      oSide.SidebarID := 'wmsSide';
      oLeft.AddRaw(oSide.GetToggleButtonHTML);
    finally
      oSide.Free;
    end;

    oH := TsgcHTMLHeading.Create(aTitle, 1);
    oH.CSSClass := 'h4 mb-0';
    oLeft.Add(oH);
    oBar.Add(oLeft);
    oBar.AddRaw(BuildUserMenu(aCtx));
    Result := oBar.HTML;

    if Length(aCrumbs) > 0 then
    begin
      oCrumb := TsgcHTMLComponent_Breadcrumb.Create(nil);
      try
        oCrumb.BreadcrumbID := 'wmsCrumb';
        vI := Low(aCrumbs);
        while vI < High(aCrumbs) do
        begin
          oItem := oCrumb.Items.Add;
          oItem.Text := aCrumbs[vI];
          oItem.Href := aCrumbs[vI + 1];
          oItem.Active := aCrumbs[vI + 1] = '';
          Inc(vI, 2);
        end;
        Result := Result + oCrumb.HTML;
      finally
        oCrumb.Free;
      end;
    end;
  finally
    oBar.Free;
  end;
end;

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

{ ... truncated, see the full demo at 60.HTML/01.RunTime/13.Warehouse/sgcWMS_Pages.pas }
```

