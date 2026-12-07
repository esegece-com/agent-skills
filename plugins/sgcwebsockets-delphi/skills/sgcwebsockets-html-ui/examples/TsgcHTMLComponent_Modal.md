# TsgcHTMLComponent_Modal - Example

Extracted from `sgcWMS_Pages.pas` in the **60.HTML/01.RunTime/13.Warehouse** demo: the interface `uses` clause, the `TsgcHTMLComponent_Modal` instance declarations and the routines that use them.

API reference: [TsgcHTMLComponent_Modal](../reference/api/TsgcHTMLComponent_Modal.md)
Source demo: `60.HTML/01.RunTime/13.Warehouse` (file `sgcWMS_Pages.pas`)

```pascal
uses
  System.SysUtils, System.Classes,
  // sgc
  sgcWMS_Types, sgcWMS_DB;

  oModal: TsgcHTMLComponent_Modal;

function TWMSPages.BuildProductDetailPage(const aCtx: TWMSPageCtx;
  aId: Int64): string;
var
  oRoot: TsgcHTMLNodeList;
  vProduct: TWMSProduct;
  oTabs: TsgcHTMLComponent_Tabs;
  oTab: TsgcHTMLTabItem;
  oGrid: TsgcHTMLComponent_Grid;
  oData: TWMSDataSet;
  oBarcode: TsgcHTMLComponent_Barcode;
  oQR: TsgcHTMLComponent_QRCode;
  oSpark: TsgcHTMLComponent_Sparkline;
  oModal: TsgcHTMLComponent_Modal;
  oForm: TsgcHTMLComponent_Form;
  oField: TsgcHTMLFormField;
  oList: TsgcHTMLComponent_ListGroup;
  oDL: TsgcHTMLDescriptionList;
  vCodes, vFacts, vStockHTML, vMoveHTML, vChartHTML: string;
  vBody: string;
  vValues: array of Double;
begin
  if not FDB.GetProduct(aId, vProduct) then
  begin
    Result := BuildNotFoundPage(aCtx.Theme);
    Exit;
  end;

  oRoot := TsgcHTMLNodeList.Create;
  try
    // ---- facts ---- //
    oDL := TsgcHTMLDescriptionList.Create;
    try
      oDL.CSSClass := 'row mb-0';
      oDL.TermClass := 'col-5 text-muted';
      oDL.DescClass := 'col-7';
      oDL.AddItem('SKU', vProduct.SKU);
      oDL.AddItem('Category', vProduct.Category);
      oDL.AddItem('Unit of measure', vProduct.UOM);
      oDL.AddItem('Unit cost', FmtMoney(vProduct.UnitCost));
      oDL.AddItem('Minimum stock', IntToStr(vProduct.MinStock));
      oDL.AddItem('Barcode', vProduct.Barcode);
      vFacts := oDL.HTML;
    finally
      oDL.Free;
    end;
    vFacts := vFacts + Wrap('mt-3',
      TsgcHTMLComponent_Popover.BuildButton('What is unit cost?',
      'Valuation basis', 'Stock value on every report is on-hand quantity ' +
      'times this unit cost. It is the moving average your ERP would feed ' +
      'in.', bsOutlineSecondary, plTop));
    vFacts := Card('Product', vProduct.Name, vFacts);

    // ---- codes ---- //
    oBarcode := TsgcHTMLComponent_Barcode.Create(nil);
    try
      oBarcode.Data := vProduct.SKU;
      oBarcode.Height := 60;
      oBarcode.ModuleWidth := 2;
      oBarcode.ShowText := True;
      vCodes := Wrap('text-center mb-3', oBarcode.HTML);
    finally
      oBarcode.Free;
    end;
    oQR := TsgcHTMLComponent_QRCode.Create(nil);
    try
      oQR.Data := vProduct.Barcode;
      oQR.ModuleSize := 4;
      oQR.QuietZone := 2;
      oQR.DarkColor := '#7C4A03';
      oQR.Caption := vProduct.Barcode;
      oQR.CaptionVisible := True;
      vCodes := vCodes + Wrap('text-center', oQR.HTML);
    finally
      oQR.Free;
    end;
    vCodes := Card('Scan codes',
      'Code 128 of the SKU and a QR of the EAN-13, both rendered server side.',
      vCodes);

    oRoot.AddRaw(Cols([vFacts, vCodes], cw6));

    // ---- stock by location ---- //
    oGrid := TsgcHTMLComponent_Grid.Create(nil);
    try
      oGrid.TableID := 'wmsProdStock';
      oGrid.Responsive := True;
      oGrid.Striped := True;
      oGrid.CSSClass := 'wms-tight';
      oGrid.EmptyText := 'This product is not stocked in any bin yet.';
      oData := FDB.OpenProductStock(aId);
      try
        SetLabels(oData, ['location', 'Bin', 'zone', 'Zone', 'qty', 'Quantity',
          'capacity', 'Bin capacity', 'value', 'Value']);
        oGrid.LoadFromDataSet(oData.DataSet);
      finally
        oData.Free;
      end;
      vStockHTML := oGrid.HTML;
    finally
      oGrid.Free;
    end;

    // ---- movement history ---- //
    oList := TsgcHTMLComponent_ListGroup.Create(nil);
    try
      oList.ListGroupID := 'wmsProdMoves';
      oList.Flush := True;
      oData := FDB.OpenProductMovements(aId, 25);
      try
        oList.LoadFromDataSet(oData.DataSet, 'reference', '', 'kind');
      finally
        oData.Free;
      end;
      vMoveHTML := oList.HTML;
    finally
      oList.Free;
    end;

    // ---- 12-month sparkline ---- //
    oSpark := TsgcHTMLComponent_Sparkline.Create(nil);
    try
      oSpark.ChartType := slBar;
      oSpark.Width := 460;
      oSpark.Height := 90;
      oSpark.LineColor := '#B45309';
      oSpark.FillColor := '#F59E0B';
      oSpark.ShowMinMax := True;
      oData := FDB.OpenProductMonthly(aId);
      try
        SetLength(vValues, 0);
        while not oData.DataSet.Eof do
        begin
          SetLength(vValues, Length(vValues) + 1);
          vValues[High(vValues)] := oData.AsFloat('units');
          oData.DataSet.Next;
        end;
      finally
        oData.Free;
      end;
      if Length(vValues) = 0 then
      begin
        SetLength(vValues, 1);
        vValues[0] := 0;
      end;
      oSpark.SetData(vValues);
      vChartHTML := Wrap('text-center', oSpark.HTML);
    finally
      oSpark.Free;
    end;

    oTabs := TsgcHTMLComponent_Tabs.Create(nil);
    try
      oTabs.TabsID := 'wmsProdTabs';
      oTabs.Style := tsTab;
      oTab := oTabs.Items.Add as TsgcHTMLTabItem;
      oTab.Title := 'Stock by location';
      oTab.Content := vStockHTML;
      oTab.Active := True;
      oTab := oTabs.Items.Add as TsgcHTMLTabItem;
      oTab.Title := 'Movement history';
      oTab.Content := vMoveHTML;
      oTab := oTabs.Items.Add as TsgcHTMLTabItem;
      oTab.Title := 'Monthly volume';
      oTab.Content := vChartHTML;
      oRoot.AddRaw(Card('Where it is and what it did', '', oTabs.HTML));
    finally
      oTabs.Free;
    end;

    // ---- adjust-stock modal ---- //
    oModal := TsgcHTMLComponent_Modal.Create(nil);
    try
      oModal.ModalID := 'wmsAdjust';
      oModal.Title := 'Adjust stock';
      oModal.Centered := True;
      oForm := TsgcHTMLComponent_Form.Create(nil);
      try
        oForm.FormID := 'wmsAdjustForm';
        oForm.Action := '/stock/adjust';
        oForm.Method := fmPost;
        oForm.Layout := flVertical;
        oForm.SubmitText := 'Post adjustment';
        oForm.SubmitStyle := bsWarning;

        oField := oForm.Fields.Add as TsgcHTMLFormField;
        oField.FieldType := ftHidden;
        oField.Name := 'product_id';
        oField.Value := IntToStr(aId);

        oField := oForm.Fields.Add as TsgcHTMLFormField;
        oField.FieldType := ftSelect;
        oField.Name := 'location_id';
        oField.Label_ := 'Bin';
        oData := FDB.OpenProductStock(aId);
        try
          while not oData.DataSet.Eof do
          begin
            oField.Options.Add(oData.AsStr('location'));
            oData.DataSet.Next;
          end;
        finally
          oData.Free;
        end;

        oField := oForm.Fields.Add as TsgcHTMLFormField;
        oField.FieldType := ftNumber;
        oField.Name := 'delta';
        oField.Label_ := 'Adjustment (+/-)';
        oField.Value := '0';
        oField.HelpText := 'Positive adds units, negative removes them.';

        oField := oForm.Fields.Add as TsgcHTMLFormField;
        oField.FieldType := ftText;
        oField.Name := 'reference';
        oField.Label_ := 'Reason';
        oField.Placeholder := 'Damaged in transit';

        oModal.Body := oForm.HTML;
      finally
        oForm.Free;
      end;
      oRoot.AddRaw(Wrap('mb-4',
        TsgcHTMLComponent_Modal.BuildTriggerButton('wmsAdjust',
        'Adjust stock', bsOutlineWarning)) + oModal.HTML);
    finally
      oModal.Free;
    end;

    vBody := oRoot.HTML;
  finally
    oRoot.Free;
  end;
  Result := BuildShell(aCtx, vProduct.SKU, vBody, ['Dashboard', '/',
    'Products', '/products', vProduct.SKU, '']);
end;

```

