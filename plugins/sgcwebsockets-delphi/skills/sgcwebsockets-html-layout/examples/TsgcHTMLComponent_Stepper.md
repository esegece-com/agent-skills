# TsgcHTMLComponent_Stepper - Example

Extracted from `sgcWMS_Pages.pas` in the **60.HTML/01.RunTime/13.Warehouse** demo: the interface `uses` clause, the `TsgcHTMLComponent_Stepper` instance declarations and the routines that use them.

API reference: [TsgcHTMLComponent_Stepper](../reference/api/TsgcHTMLComponent_Stepper.md)
Source demo: `60.HTML/01.RunTime/13.Warehouse` (file `sgcWMS_Pages.pas`)

```pascal
uses
  System.SysUtils, System.Classes,
  // sgc
  sgcWMS_Types, sgcWMS_DB;

  oStep: TsgcHTMLComponent_Stepper;
  oStep: TsgcHTMLComponent_Stepper;

function TWMSPages.BuildInboundDetailPage(const aCtx: TWMSPageCtx;
  aId: Int64): string;
var
  oRoot: TsgcHTMLNodeList;
  vPO: TWMSPurchaseOrder;
  oStep: TsgcHTMLComponent_Stepper;
  oItem: TsgcHTMLStepItem;
  oGrid: TsgcHTMLComponent_Grid;
  oData: TWMSDataSet;
  oForm: TsgcHTMLComponent_Form;
  oField: TsgcHTMLFormField;
  oUpload: TsgcHTMLComponent_FileUpload;
  oBar: TsgcHTMLComponent_Toolbar;
  vLines, vReceiveHTML: string;
  vSuggested: Int64;
  vLoc: TWMSLocation;
  vBody: string;
begin
  if not FDB.GetPurchaseOrder(aId, vPO) then
  begin
    Result := BuildNotFoundPage(aCtx.Theme);
    Exit;
  end;

  oRoot := TsgcHTMLNodeList.Create;
  try
    oBar := TsgcHTMLComponent_Toolbar.Create(nil);
    try
      oBar.ToolbarID := 'wmsPOBar';
      oBar.AddButton('Print bin and product labels', bsOutlineSecondary,
        '/inbound/' + IntToStr(aId) + '/labels.pdf');
      oBar.AddButton('Back to inbound', bsOutlineSecondary, '/inbound');
      oRoot.AddRaw(oBar.HTML);
    finally
      oBar.Free;
    end;

    // ---- Stepper: receive -> put-away -> confirm ---- //
    oStep := TsgcHTMLComponent_Stepper.Create(nil);
    try
      oStep.StepperID := 'wmsPOStep';
      oStep.Layout := slHorizontal;
      oStep.CurrentColor := CS_WMS_ACCENT;
      oStep.CompletedColor := '#16A34A';
      oItem := oStep.Items.Add as TsgcHTMLStepItem;
      oItem.Title := 'Receive';
      oItem.Description := 'Count what arrived';
      oItem := oStep.Items.Add as TsgcHTMLStepItem;
      oItem.Title := 'Put away';
      oItem.Description := 'Suggested bin';
      oItem := oStep.Items.Add as TsgcHTMLStepItem;
      oItem.Title := 'Confirm';
      oItem.Description := 'Close the order';
      if SameText(vPO.Status, 'closed') then
      begin
        TsgcHTMLStepItem(oStep.Items.Items[0]).State := ssCompleted;
        TsgcHTMLStepItem(oStep.Items.Items[1]).State := ssCompleted;
        TsgcHTMLStepItem(oStep.Items.Items[2]).State := ssCompleted;
      end
      else if SameText(vPO.Status, 'receiving') then
      begin
        TsgcHTMLStepItem(oStep.Items.Items[0]).State := ssCompleted;
        TsgcHTMLStepItem(oStep.Items.Items[1]).State := ssCurrent;
      end
      else
        TsgcHTMLStepItem(oStep.Items.Items[0]).State := ssCurrent;
      oRoot.AddRaw(Card(vPO.Reference, vPO.SupplierName + ' - expected ' +
        FmtDay(vPO.ExpectedAt) + ' - status ' + vPO.Status,
        oStep.HTML + Wrap('mt-3', StatusBadge(vPO.Status))));
    finally
      oStep.Free;
    end;

    // ---- lines ---- //
    oGrid := TsgcHTMLComponent_Grid.Create(nil);
    try
      oGrid.TableID := 'wmsPOLines';
      oGrid.Responsive := True;
      oGrid.Striped := True;
      oGrid.CSSClass := 'wms-tight';
      oData := FDB.OpenPurchaseOrderLines(aId);
      try
        SetLabels(oData, ['sku', 'SKU', 'name', 'Product', 'uom', 'UoM',
          'qty_ordered', 'Ordered', 'qty_received', 'Received', 'outstanding',
          'Outstanding']);
        oGrid.LoadFromDataSet(oData.DataSet, ['sku', 'name', 'uom',
          'qty_ordered', 'qty_received', 'outstanding']);
      finally
        oData.Free;
      end;
      vLines := oGrid.HTML;
    finally
      oGrid.Free;
    end;

    // ---- receive form with the put-away suggestion ---- //
    oForm := TsgcHTMLComponent_Form.Create(nil);
    try
      oForm.FormID := 'wmsReceive';
      oForm.Action := '/inbound/' + IntToStr(aId) + '/receive';
      oForm.Method := fmPost;
      oForm.Layout := flVertical;
      oForm.SubmitText := 'Record receipt';
      oForm.SubmitStyle := bsWarning;

      oField := oForm.Fields.Add as TsgcHTMLFormField;
      oField.FieldType := ftSelect;
      oField.Name := 'line_id';
      oField.Label_ := 'Line';
      oField.ColSpan := 5;
      vSuggested := 0;
      oData := FDB.OpenPurchaseOrderLines(aId);
      try
        while not oData.DataSet.Eof do
        begin
          if oData.AsInt('outstanding') > 0 then
          begin
            oField.Options.Add(oData.AsStr('id') + '=' + oData.AsStr('sku') +
              ' (' + oData.AsStr('outstanding') + ' outstanding)');
            if vSuggested = 0 then
              vSuggested := FDB.SuggestPutawayBin(oData.AsInt('product_id'),
                oData.AsInt('outstanding'));
          end;
          oData.DataSet.Next;
        end;
      finally
        oData.Free;
      end;

      oField := oForm.Fields.Add as TsgcHTMLFormField;
      oField.FieldType := ftNumber;
      oField.Name := 'qty';
      oField.Label_ := 'Quantity received';
      oField.Value := '';
      oField.ColSpan := 3;
      oField.Required := True;

      oField := oForm.Fields.Add as TsgcHTMLFormField;
      oField.FieldType := ftText;
      oField.Name := 'location';
      oField.Label_ := 'Put away to bin';
      oField.ColSpan := 4;
      if (vSuggested > 0) and FDB.GetLocation(vSuggested, vLoc) then
      begin
        oField.Value := vLoc.Code;
        oField.HelpText := 'Suggested: lowest-coded bin in zone ' + vLoc.Zone +
          ' with free capacity.';
      end
      else
        oField.HelpText := 'Type a bin code, for example A-01-1-01.';

      vReceiveHTML := oForm.HTML;
    finally
      oForm.Free;
    end;

    oUpload := TsgcHTMLComponent_FileUpload.Create(nil);
    try
      oUpload.UploadID := 'wmsDamage';
      oUpload.Action := '/inbound/' + IntToStr(aId) + '/photo';
      oUpload.InputName := 'photo';
      oUpload.Accept := '.jpg,.jpeg,.png';
      oUpload.Multiple := True;
      oUpload.MaxSize := '4 MB';
      oUpload.Title := 'Damage photos';
      oUpload.Subtitle := 'Drop a photo of any damaged pallet here.';
      oUpload.ButtonText := 'Choose photos';
      oUpload.ButtonStyle := bsOutlineSecondary;
      oUpload.DragDropEnabled := True;
      vReceiveHTML := vReceiveHTML + Wrap('border-top my-4 pt-4',
        oUpload.HTML);
    finally
      oUpload.Free;
    end;

    oRoot.AddRaw(Cols([Card('Order lines', '', vLines),
      Card('Receive', 'Posting a receipt writes the stock row and the ' +
      'movement in one transaction.', vReceiveHTML)], cw6));

    vBody := oRoot.HTML;
  finally
    oRoot.Free;
  end;
  Result := BuildShell(aCtx, vPO.Reference, vBody, ['Dashboard', '/',
    'Inbound', '/inbound', vPO.Reference, '']);
end;

{ ... truncated, see the full demo at 60.HTML/01.RunTime/13.Warehouse/sgcWMS_Pages.pas }
```

