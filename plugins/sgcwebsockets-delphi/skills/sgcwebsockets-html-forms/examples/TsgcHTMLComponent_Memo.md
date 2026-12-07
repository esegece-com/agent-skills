# TsgcHTMLComponent_Memo - Example

Extracted from `sgcWMS_Pages.pas` in the **60.HTML/01.RunTime/13.Warehouse** demo: the interface `uses` clause, the `TsgcHTMLComponent_Memo` instance declarations and the routines that use them.

API reference: [TsgcHTMLComponent_Memo](../reference/api/TsgcHTMLComponent_Memo.md)
Source demo: `60.HTML/01.RunTime/13.Warehouse` (file `sgcWMS_Pages.pas`)

```pascal
uses
  System.SysUtils, System.Classes,
  // sgc
  sgcWMS_Types, sgcWMS_DB;

  oMemo: TsgcHTMLComponent_Memo;

function TWMSPages.BuildProductFormFragment(aId: Int64): string;
var
  oCard: TsgcHTMLCard;
  oForm: TsgcHTMLForm;
  oRow: TsgcHTMLRow;
  oEdit: TsgcHTMLComponent_Edit;
  oMemo: TsgcHTMLComponent_Memo;
  oSel: TsgcHTMLComponent_Select;
  oBtn: TsgcHTMLButton;
  oData: TWMSDataSet;
  vProduct: TWMSProduct;
  vHas: Boolean;
begin
  vHas := (aId > 0) and FDB.GetProduct(aId, vProduct);
  if not vHas then
  begin
    vProduct.Id := 0;
    vProduct.SKU := '';
    vProduct.Barcode := '';
    vProduct.Name := '';
    vProduct.Description := '';
    vProduct.UOM := 'EA';
    vProduct.UnitCost := 0;
    vProduct.MinStock := 10;
    vProduct.Category := '';
  end;

  oCard := TsgcHTMLCard.Create;
  try
    oCard.CSSClass := 'shadow-sm mb-4 border-warning';
    if vHas then
      oCard.Title := 'Edit ' + vProduct.SKU
    else
      oCard.Title := 'New product';

    // The node-layer form carries the htmx attributes; every field inside it
    // is an sgcHTML input component.
    oForm := TsgcHTMLForm.Create;
    try
      oForm.FormID := 'wmsProductFormEl';
      oForm.Method := 'POST';
      oForm.Action := '/products/save';
      oForm.Attributes := 'hx-post="/products/save" ' +
        'hx-target="#wmsProductsTable" hx-swap="innerHTML"';
      oForm.AddHidden('id', IntToStr(vProduct.Id));

      oRow := TsgcHTMLRow.Create;
      oRow.CSSClass := 'g-3';

      oEdit := TsgcHTMLComponent_Edit.Create(nil);
      try
        oEdit.EditID := 'wmsPfSku';
        oEdit.ElementName := 'sku';
        oEdit.Label_ := 'SKU';
        oEdit.Value := vProduct.SKU;
        oEdit.Required := True;
        oRow.Col(cw6).AddRaw(oEdit.HTML);
      finally
        oEdit.Free;
      end;

      oEdit := TsgcHTMLComponent_Edit.Create(nil);
      try
        oEdit.EditID := 'wmsPfBarcode';
        oEdit.ElementName := 'barcode';
        oEdit.Label_ := 'Barcode (EAN-13)';
        oEdit.Value := vProduct.Barcode;
        oEdit.HelpText := 'Scanned by the handheld lookup screen.';
        oRow.Col(cw6).AddRaw(oEdit.HTML);
      finally
        oEdit.Free;
      end;

      oEdit := TsgcHTMLComponent_Edit.Create(nil);
      try
        oEdit.EditID := 'wmsPfName';
        oEdit.ElementName := 'name';
        oEdit.Label_ := 'Description';
        oEdit.Value := vProduct.Name;
        oEdit.Required := True;
        oRow.Col(cw12).AddRaw(oEdit.HTML);
      finally
        oEdit.Free;
      end;

      oMemo := TsgcHTMLComponent_Memo.Create(nil);
      try
        oMemo.MemoID := 'wmsPfDesc';
        oMemo.ElementName := 'description';
        oMemo.Label_ := 'Long description';
        oMemo.Value := vProduct.Description;
        oMemo.Rows := 3;
        oRow.Col(cw12).AddRaw(oMemo.HTML);
      finally
        oMemo.Free;
      end;

      oSel := TsgcHTMLComponent_Select.Create(nil);
      try
        oSel.SelectID := 'wmsPfCat';
        oSel.ElementName := 'category';
        oSel.Label_ := 'Category';
        oData := FDB.OpenCategories;
        try
          oSel.LoadFromDataSet(oData.DataSet, 'category', 'category');
        finally
          oData.Free;
        end;
        if vProduct.Category <> '' then
          oSel.AddOption(vProduct.Category, vProduct.Category, True);
        oRow.Col(cw4).AddRaw(oSel.HTML);
      finally
        oSel.Free;
      end;

      oSel := TsgcHTMLComponent_Select.Create(nil);
      try
        oSel.SelectID := 'wmsPfUom';
        oSel.ElementName := 'uom';
        oSel.Label_ := 'Unit of measure';
        oSel.AddOption('EA', 'EA', vProduct.UOM = 'EA');
        oSel.AddOption('BOX', 'BOX', vProduct.UOM = 'BOX');
        oSel.AddOption('PK', 'PK', vProduct.UOM = 'PK');
        oSel.AddOption('KG', 'KG', vProduct.UOM = 'KG');
        oSel.AddOption('M', 'M', vProduct.UOM = 'M');
        oSel.AddOption('L', 'L', vProduct.UOM = 'L');
        oRow.Col(cw2).AddRaw(oSel.HTML);
      finally
        oSel.Free;
      end;

      oEdit := TsgcHTMLComponent_Edit.Create(nil);
      try
        oEdit.EditID := 'wmsPfCost';
        oEdit.ElementName := 'unit_cost';
        oEdit.Label_ := 'Unit cost';
        oEdit.InputType := itNumber;
        oEdit.Value := FormatFloat('0.00', vProduct.UnitCost);
        oRow.Col(cw3).AddRaw(oEdit.HTML);
      finally
        oEdit.Free;
      end;

      oEdit := TsgcHTMLComponent_Edit.Create(nil);
      try
        oEdit.EditID := 'wmsPfMin';
        oEdit.ElementName := 'min_stock';
        oEdit.Label_ := 'Minimum stock';
        oEdit.InputType := itNumber;
        oEdit.Value := IntToStr(vProduct.MinStock);
        oRow.Col(cw3).AddRaw(oEdit.HTML);
      finally
        oEdit.Free;
      end;

      oForm.Add(oRow);

      oBtn := TsgcHTMLButton.Create('Save product', bsWarning);
      oBtn.ButtonType := 'submit';
      oBtn.CSSClass := 'mt-3 me-2';
      oForm.Add(oBtn);

      oBtn := TsgcHTMLButton.Create('Cancel', bsOutlineSecondary);
      oBtn.ButtonType := 'button';
      oBtn.CSSClass := 'mt-3';
      oBtn.Attributes := 'hx-get="/products/form?cancel=1" ' +
        'hx-target="#wmsProductForm" hx-swap="innerHTML"';
      oForm.Add(oBtn);

      oCard.Body.Add(oForm);
    except
      oForm.Free;
      raise;
    end;
    Result := oCard.HTML;
  finally
    oCard.Free;
  end;
end;

```

