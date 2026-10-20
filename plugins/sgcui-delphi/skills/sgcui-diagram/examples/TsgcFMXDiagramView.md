# TsgcFMXDiagramView - Example

Extracted from `frmMain.pas` in the **Diagram/Delphi/DiagramStudioFMX** demo: the interface `uses` clause, the `TsgcFMXDiagramView` instance declarations and the routines that use them.

API reference: [TsgcFMXDiagramView](../reference/api/TsgcFMXDiagramView.md)
Source demo: `Diagram/Delphi/DiagramStudioFMX` (file `frmMain.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes,
  System.IOUtils, FMX.Types, FMX.Controls, FMX.Forms, FMX.Graphics,
  FMX.StdCtrls, FMX.Objects, FMX.Layouts, FMX.ListBox, FMX.Dialogs, FMX.Edit,
  FMX.Controls.Presentation,
  // sgc
  sgcUICore_Theme, sgcUICore_FMX, sgcDiagram_Types, sgcDiagram_Model,
  sgcDiagram_Palette, sgcDiagram_Layout, sgcDiagram_Stencil,
  sgcDiagram_Import, sgcDiagram_MindMap, sgcDiagram_Status, sgcDiagram_FMX;

    vwDiagram: TsgcFMXDiagramView;

procedure TFormMain.FormCreate(Sender: TObject);
begin
  FTesting := (ParamCount >= 1) and (SameText(ParamStr(1), '/test') or
    SameText(ParamStr(1), '--test') or SameText(ParamStr(1), '-test'));
  FUpdating := True;
  try
    cbSample.Items.Add('Flowchart');
    cbSample.Items.Add('BPMN process');
    cbSample.Items.Add('Mind map');
    cbSample.Items.Add('Network status');
    cbSample.ItemIndex := CS_SAMPLE_FLOWCHART;
    cbTheme.Items.Add('Light');
    cbTheme.Items.Add('Dark');
    cbTheme.ItemIndex := CS_THEME_LIGHT;
    // the live feed waits for a click while the self test runs
    chkLive.IsChecked := not FTesting;
  finally
    FUpdating := False;
  end;
  // five stencil libraries, filtered by the search box on top
  palDiagram.Libraries.CommaText := CS_LIBRARIES;
  palDiagram.ShowSearch := True;
  vwDiagram.Diagram.DefaultConnectorKind := dgcOrthogonal;
  vwDiagram.MindMap.Layout.LevelGap := 70;
  vwDiagram.MindMap.Layout.SiblingGap := 14;
  // the status binding colours the network sample; it never touches the
  // document, the undo stack and the JSON stay as they are
  FStatus := TsgcDiagramStatusBinding.Create(Self);
  FStatus.KeySource := dskData;
  FStatus.View := vwDiagram;
  DoBuildRules;
  DoApplyTheme(utLight);
  DoLoadSample(CS_SAMPLE_FLOWCHART);
  // hidden switch used by the build verification (Windows):
  // /test [file.txt] (or --test, -test) drives the studio, writes one
  // PASS / FAIL line per check to the file and exits with the failure count
  if FTesting then
  begin
    if ParamCount >= 2 then
      FTestFile := ParamStr(2)
    else
      FTestFile := ExtractFilePath(ParamStr(0)) + 'diagramstudiofmx_test.txt';
    tmrTest.Enabled := True;
  end;
end;

procedure TFormMain.DoFitView;
begin
  vwDiagram.ZoomToFit;
end;

procedure TFormMain.DoLoadSample(aIndex: Integer);
begin
  // a sample replaces the diagram; Clear also empties the undo stack
  tmrStatus.Enabled := False;
  FStatus.Clear;
  FPool := nil;
  FRoot := nil;
  vwDiagram.Diagram.Clear;
  vwDiagram.MindMapMode := aIndex = CS_SAMPLE_MINDMAP;
  case aIndex of
    CS_SAMPLE_BPMN:
      DoBuildBPMN;
    CS_SAMPLE_MINDMAP:
      DoBuildMindMap;
    CS_SAMPLE_NETWORK:
      DoBuildNetwork;
  else
    DoBuildFlowchart;
  end;
  FStatus.Refresh;
  if aIndex = CS_SAMPLE_NETWORK then
  begin
    DoInitialValues;
    tmrStatus.Enabled := chkLive.IsChecked;
  end;
  DoFitView;
  DoUpdateStatus;
end;

function TFormMain.DoAddStencil(const aStencilId: string;
  const aX, aY, aWidth, aHeight: Double; const aText: string): TsgcDiagramNode;
var
  oStencil: TsgcDiagramStencil;
begin
  // a stencil node with the default properties of its stencil; aX, aY is
  // the centre of the node
  Result := vwDiagram.Diagram.AddNode(dgsStencil, aX - aWidth / 2,
    aY - aHeight / 2, aWidth, aHeight, aText);
  Result.StencilId := aStencilId;
  oStencil := sgcDiagramStencilFind(aStencilId);
  if oStencil <> nil then
    Result.Props.Assign(oStencil.Props);
end;

procedure TFormMain.DoBuildFlowchart;
var
  oDoc: TsgcDiagramDocument;
  oStart, oReceive, oStock, oPick, oSupplier, oShip, oEnd: TsgcDiagramNode;
  oLayout: TsgcDiagramLayeredLayout;
begin
  // an order flow arranged by the layered layout; not an undo step
  oDoc := vwDiagram.Diagram;
  oDoc.BeginUndoSuspend;
  try
    oDoc.BeginUpdate;
    try
      oStart := oDoc.AddNode(dgsTerminator, 0, 0, 120, 44, 'Start');
      oReceive := oDoc.AddNode(dgsProcess, 0, 100, 150, 56, 'Receive order');
      oStock := oDoc.AddNode(dgsDecision, 0, 200, 150, 80, 'In stock?');
      oPick := oDoc.AddNode(dgsProcess, 0, 320, 150, 56, 'Pick and pack');
      oSupplier := oDoc.AddNode(dgsProcess, 200, 320, 150, 56,
        'Order from supplier');
      oShip := oDoc.AddNode(dgsDocument, 0, 420, 150, 60, 'Ship and invoice');
      oEnd := oDoc.AddNode(dgsTerminator, 0, 520, 120, 44, 'End');
      oDoc.AddConnector(oStart, oReceive);
      oDoc.AddConnector(oReceive, oStock);
      oDoc.AddConnector(oStock, oPick).Labels.Add.Text := 'Yes';
      oDoc.AddConnector(oStock, oSupplier).Labels.Add.Text := 'No';
      oDoc.AddConnector(oSupplier, oPick);
      oDoc.AddConnector(oPick, oShip);
      oDoc.AddConnector(oShip, oEnd);
    finally
      oDoc.EndUpdate;
    end;
    oLayout := TsgcDiagramLayeredLayout.Create(oDoc);
    try
      oLayout.Direction := dglTopToBottom;
      oLayout.LayerSpacing := 50;
      oLayout.NodeSpacing := 40;
      oLayout.Execute;
    finally
      oLayout.Free;
    end;
  finally
    oDoc.EndUndoSuspend;
  end;
end;

procedure TFormMain.DoBuildBPMN;
var
  oDoc: TsgcDiagramDocument;
  oLanes: TList;
  oSales, oStore, oStart, oCheck, oGateway, oReject, oPick, oShip,
    oDone: TsgcDiagramNode;
  vX, vSalesY, vStoreY: Double;
begin
  // an order process: a pool with a Sales and a Warehouse lane, the tasks
  // are children of the lanes; not an undo step
  oDoc := vwDiagram.Diagram;
  oDoc.BeginUndoSuspend;
  oLanes := TList.Create;
  try
    oDoc.BeginUpdate;
    try
      FPool := vwDiagram.AddPool(0, 0, 2, False);
      FPool.Text := 'Online shop';
      oDoc.LanesOf(FPool, oLanes);
      oSales := TsgcDiagramNode(oLanes[0]);
      oStore := TsgcDiagramNode(oLanes[1]);
      oSales.Text := 'Sales';
      oStore.Text := 'Warehouse';
      oSales.Height := 160;
      oStore.Height := 160;
      oSales.Width := 900 - FPool.HeaderSize;
      oDoc.RestackLanes(FPool, oLanes, oSales);
      vX := oSales.Left + oSales.HeaderSize + 40;
      vSalesY := oSales.Top + oSales.Height / 2;
      vStoreY := oStore.Top + oStore.Height / 2;
      oStart := DoAddStencil('bpmn.event.start.message', vX, vSalesY, 48,
        48, 'Order');
      oCheck := DoAddStencil('bpmn.task.user', vX + 130, vSalesY, 130, 72,
        'Check order');
      oGateway := DoAddStencil('bpmn.gateway.exclusive', vX + 300, vSalesY, 60,
        60, 'In stock?');
      oReject := DoAddStencil('bpmn.event.end', vX + 450, vSalesY, 48, 48,
        'Rejected');
      oPick := DoAddStencil('bpmn.task.manual', vX + 300, vStoreY, 130, 72,
        'Pick and pack');
      oShip := DoAddStencil('bpmn.task.service', vX + 480, vStoreY, 130, 72,
        'Ship parcel');
      oDone := DoAddStencil('bpmn.event.end', vX + 660, vStoreY, 48,
        48, 'Done');
      oStart.ContainerId := oSales.Id;
      oCheck.ContainerId := oSales.Id;
      oGateway.ContainerId := oSales.Id;
      oReject.ContainerId := oSales.Id;
      oPick.ContainerId := oStore.Id;
      oShip.ContainerId := oStore.Id;
      oDone.ContainerId := oStore.Id;
      oDoc.AddConnector(oStart, oCheck);
      oDoc.AddConnector(oCheck, oGateway);
      oDoc.AddConnector(oGateway, oPick).Labels.Add.Text := 'Yes';
      oDoc.AddConnector(oGateway, oReject).Labels.Add.Text := 'No';
      oDoc.AddConnector(oPick, oShip);
      oDoc.AddConnector(oShip, oDone);
    finally
      oDoc.EndUpdate;
    end;
  finally
    oLanes.Free;
    oDoc.EndUndoSuspend;
  end;
end;

{ ... truncated, see the full demo at Diagram/Delphi/DiagramStudioFMX/frmMain.pas }
```

