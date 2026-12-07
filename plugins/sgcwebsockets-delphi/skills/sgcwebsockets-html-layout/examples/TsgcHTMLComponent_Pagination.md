# TsgcHTMLComponent_Pagination - Example

Extracted from `sgcWMS_Pages.pas` in the **60.HTML/01.RunTime/13.Warehouse** demo: the interface `uses` clause, the `TsgcHTMLComponent_Pagination` instance declarations and the routines that use them.

API reference: [TsgcHTMLComponent_Pagination](../reference/api/TsgcHTMLComponent_Pagination.md)
Source demo: `60.HTML/01.RunTime/13.Warehouse` (file `sgcWMS_Pages.pas`)

```pascal
uses
  System.SysUtils, System.Classes,
  // sgc
  sgcWMS_Types, sgcWMS_DB;

  oPag: TsgcHTMLComponent_Pagination;
  oPag: TsgcHTMLComponent_Pagination;
  oPag: TsgcHTMLComponent_Pagination;

function TWMSPages.BuildProductTableFragment(const aFilter
  : TWMSListFilter): string;
var
  oGrid: TsgcHTMLComponent_Grid;
  oPag: TsgcHTMLComponent_Pagination;
  oEmpty: TsgcHTMLComponent_EmptyState;
  oData: TWMSDataSet;
  oWrap: TsgcHTMLContainer;
  vTotal, vPages: Integer;
begin
  vTotal := FDB.CountProducts(aFilter.Search, aFilter.Category);
  vPages := Ceil(vTotal / CS_WMS_PAGE_SIZE);
  if vPages < 1 then
    vPages := 1;

  oWrap := TsgcHTMLContainer.Create('div');
  try
    if vTotal = 0 then
    begin
      oEmpty := TsgcHTMLComponent_EmptyState.Create(nil);
      try
        oEmpty.Title := 'No products match';
        oEmpty.Description := 'Clear the search box or pick another category.';
        oEmpty.ActionCaption := 'Show every product';
        oEmpty.ActionHref := '/products';
        oEmpty.ActionStyle := bsOutlineSecondary;
        oEmpty.Compact := True;
        oWrap.AddRaw(oEmpty.HTML);
      finally
        oEmpty.Free;
      end;
      Result := oWrap.HTML;
      Exit;
    end;

    oGrid := TsgcHTMLComponent_Grid.Create(nil);
    try
      oGrid.TableID := 'wmsProducts';
      oGrid.Striped := True;
      oGrid.Hover := True;
      oGrid.Responsive := True;
      oGrid.ShowSort := True;
      oGrid.CSSClass := 'wms-tight';
      oGrid.EmptyText := 'No products.';
      oGrid.ExportXLSX := True;
      oGrid.ExportURL := '/products/export.xlsx' + ProductQS(aFilter,
        aFilter.Page);
      oGrid.ExportXLSXText := 'Export XLSX';
      oGrid.ExportPDF := True;
      oGrid.ExportPDFURL := '/products/export.pdf' + ProductQS(aFilter,
        aFilter.Page);
      oGrid.OnGetCellHTML := GridActionCell;

      oData := FDB.OpenProducts(aFilter.Search, aFilter.Category, aFilter.Sort,
        aFilter.Dir, aFilter.Page, CS_WMS_PAGE_SIZE);
      try
        SetLabels(oData, ['sku', 'SKU', 'barcode', 'Barcode', 'name', 'Product',
          'category', 'Category', 'uom', 'UoM', 'unit_cost', 'Unit cost',
          'min_stock', 'Min', 'onhand', 'On hand']);
        // The row-id column is loaded so the actions cell can address the
        // right product; it is hidden by the columns menu, never rendered as
        // a value (OnGetCellHTML turns it into the Edit / Delete buttons).
        oGrid.LoadFromDataSet(oData.DataSet, ['sku', 'name', 'category', 'uom',
          'unit_cost', 'min_stock', 'onhand', 'id']);
        TsgcHTMLGridColumn(oGrid.Columns.Items[7]).Title := 'Actions';
        TsgcHTMLGridColumn(oGrid.Columns.Items[7]).Align := gaRight;
        FActionCol := 7;
      finally
        oData.Free;
      end;
      oWrap.AddRaw(oGrid.HTML);
    finally
      oGrid.Free;
    end;

    if vPages > 1 then
    begin
      oPag := TsgcHTMLComponent_Pagination.Create(nil);
      try
        oPag.PaginationID := 'wmsProdPag';
        oPag.CurrentPage := aFilter.Page;
        oPag.TotalPages := vPages;
        oPag.TotalItems := vTotal;
        oPag.PageSize := CS_WMS_PAGE_SIZE;
        oPag.BaseURL := ProductBaseURL(aFilter);
        oPag.ContentAlign := paCenter;
        oPag.MaxVisible := 7;
        oWrap.AddRaw(oPag.HTML);
      finally
        oPag.Free;
      end;
    end;
    Result := oWrap.HTML;
  finally
    oWrap.Free;
  end;
end;

{ ... truncated, see the full demo at 60.HTML/01.RunTime/13.Warehouse/sgcWMS_Pages.pas }
```

