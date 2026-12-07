# TsgcHTMLComponent_ListGroup - Example

Extracted from `sgcWMS_Pages.pas` in the **60.HTML/01.RunTime/13.Warehouse** demo: the interface `uses` clause, the `TsgcHTMLComponent_ListGroup` instance declarations and the routines that use them.

API reference: [TsgcHTMLComponent_ListGroup](../reference/api/TsgcHTMLComponent_ListGroup.md)
Source demo: `60.HTML/01.RunTime/13.Warehouse` (file `sgcWMS_Pages.pas`)

```pascal
uses
  System.SysUtils, System.Classes,
  // sgc
  sgcWMS_Types, sgcWMS_DB;

  oList: TsgcHTMLComponent_ListGroup;
  oList: TsgcHTMLComponent_ListGroup;
  oList: TsgcHTMLComponent_ListGroup;
  oList: TsgcHTMLComponent_ListGroup;

function TWMSPages.BuildDashboardPage(const aCtx: TWMSPageCtx): string;
var
  oRoot: TsgcHTMLNodeList;
  vStats: TWMSDashboardStats;
  vSeries: TArray<TWMSActivityPoint>;
  oChart: TsgcHTMLComponent_Chart;
  oSpark: TsgcHTMLComponent_Sparkline;
  oGauge: TsgcHTMLComponent_Gauge;
  oTreeMap: TsgcHTMLComponent_TreeMap;
  oList: TsgcHTMLComponent_ListGroup;
  oGrid: TsgcHTMLComponent_Grid;
  oData: TWMSDataSet;
  oPanel: TsgcHTMLContainer;
  vI: Integer;
  vReceived: array of Double;
  vPicked: array of Double;
  vLeft, vRight: string;
  vBody: string;
begin
  vStats := FDB.GetDashboardStats;
  vSeries := FDB.GetActivitySeries(12);

  oRoot := TsgcHTMLNodeList.Create;
  try
    // ---- KPI strip: six StatCards ---- //
    oRoot.AddRaw(KPIStrip([TsgcHTMLComponent_StatCard.Build('Products',
      FmtInt(vStats.Products), scPrimary),
      TsgcHTMLComponent_StatCard.Build('Units on hand',
      FmtInt(vStats.StockUnits), scInfo),
      TsgcHTMLComponent_StatCard.Build('Stock value',
      FmtMoney(vStats.StockValue), scSuccess),
      TsgcHTMLComponent_StatCard.Build('Below minimum',
      FmtInt(vStats.BelowMin), scDanger, stDown, 'reorder'),
      TsgcHTMLComponent_StatCard.Build('Open purchase orders',
      FmtInt(vStats.OpenPOs), scWarning),
      TsgcHTMLComponent_StatCard.Build('Open sales orders',
      FmtInt(vStats.OpenSOs), scSecondary)]));

    // ---- received vs picked, 12 months ---- //
    oChart := TsgcHTMLComponent_Chart.Create(nil);
    try
      oChart.ChartID := 'wmsFlow';
      oChart.ChartType := ctBar;
      oChart.Title := '';
      oChart.CSSHeight := '280px';
      oChart.ShowLegend := True;
      SetLength(vReceived, Length(vSeries));
      SetLength(vPicked, Length(vSeries));
      for vI := 0 to High(vSeries) do
      begin
        oChart.AddLabel(vSeries[vI].BucketLabel);
        vReceived[vI] := vSeries[vI].Received;
        vPicked[vI] := vSeries[vI].Shipped;
      end;
      oChart.AddDataset('Received', vReceived, '#F59E0B');
      oChart.AddDataset('Picked', vPicked, '#0EA5E9');
      vLeft := Card('Goods in and goods out',
        'Twelve months of receipt and pick movements, aggregated in SQL.',
        oChart.HTML);
    finally
      oChart.Free;
    end;

    // ---- capacity gauge + picked sparkline ---- //
    oGauge := TsgcHTMLComponent_Gauge.Create(nil);
    try
      oGauge.GaugeID := 'wmsCapacity';
      oGauge.Title := 'Bins in use';
      oGauge.Unit_ := '%';
      oGauge.MinValue := 0;
      oGauge.MaxValue := 100;
      if vStats.BinsTotal > 0 then
        oGauge.Value := Round(vStats.BinsUsed * 100 / vStats.BinsTotal)
      else
        oGauge.Value := 0;
      oGauge.ColorLow := '#16A34A';
      oGauge.ColorMid := '#F59E0B';
      oGauge.ColorHigh := '#DC2626';
      oGauge.ThresholdMid := 60;
      oGauge.ThresholdHigh := 85;
      vRight := oGauge.HTML;
    finally
      oGauge.Free;
    end;

    oSpark := TsgcHTMLComponent_Sparkline.Create(nil);
    try
      oSpark.ChartType := slArea;
      oSpark.Width := 220;
      oSpark.Height := 48;
      oSpark.LineColor := '#B45309';
      oSpark.FillColor := '#FDE68A';
      oSpark.ShowLastPoint := True;
      oSpark.SetData(vPicked);
      vRight := vRight + Wrap('text-center mt-2',
        Wrap('text-muted small', 'Units picked per month') + oSpark.HTML);
    finally
      oSpark.Free;
    end;
    vRight := Card('Warehouse capacity',
      IntToStr(vStats.BinsUsed) + ' of ' + IntToStr(vStats.BinsTotal) +
      ' bins hold stock.', vRight);

    oRoot.AddRaw(Cols([vLeft, vRight], cw6));

    // ---- stock value by category (TreeMap, LoadFromDataSet) ---- //
    oTreeMap := TsgcHTMLComponent_TreeMap.Create(nil);
    try
      oTreeMap.ElementID := 'wmsTreeMap';
      oTreeMap.Width := 640;
      oTreeMap.Height := 300;
      oTreeMap.ShowLabels := True;
      oTreeMap.ShowValues := True;
      oTreeMap.ColorScheme := tmWarm;
      oTreeMap.Decimals := 0;
      oData := FDB.OpenValueByCategory;
      try
        oTreeMap.LoadFromDataSet(oData.DataSet, 'category', 'value');
      finally
        oData.Free;
      end;
      vLeft := Card('Stock value by category',
        'One GROUP BY, straight into TreeMap.LoadFromDataSet.',
        Wrap('table-responsive', oTreeMap.HTML));
    finally
      oTreeMap.Free;
    end;

    // ---- bin utilisation, htmx-loaded behind a Placeholder skeleton ---- //
    oPanel := TsgcHTMLContainer.Create('div');
    try
      oPanel.ID := 'wmsHeatPanel';
      oPanel.Attributes :=
        'hx-get="/dashboard/heatmap?zone=A" hx-trigger="load" ' +
        'hx-swap="innerHTML"';
      oPanel.AddRaw(TsgcHTMLComponent_Placeholder.BuildCard(4, paWave));
      vRight := Card('Bin utilisation, zone A',
        'Loaded after the page paints. The skeleton is the Placeholder ' +
        'component; the swap is one htmx attribute.',
        Wrap('table-responsive', oPanel.HTML));
    finally
      oPanel.Free;
    end;

    oRoot.AddRaw(Cols([vLeft, vRight], cw6));

    // ---- top picked products (Grid from SQL) + recent movements ---- //
    oGrid := TsgcHTMLComponent_Grid.Create(nil);
    try
      oGrid.TableID := 'wmsTop';
      oGrid.Striped := True;
      oGrid.Hover := True;
      oGrid.Responsive := True;
      oGrid.CSSClass := 'wms-tight';
      oData := FDB.OpenTopProducts(8);
      try
        SetLabels(oData, ['sku', 'SKU', 'name', 'Product', 'units',
          'Units picked']);
        oGrid.LoadFromDataSet(oData.DataSet);
      finally
        oData.Free;
      end;
      vLeft := Card('Top movers', 'The eight most-picked SKUs.', oGrid.HTML);
    finally
      oGrid.Free;
    end;

    oList := TsgcHTMLComponent_ListGroup.Create(nil);
    try
      oList.ListGroupID := 'wmsRecent';
      oList.Flush := True;
      oData := FDB.OpenMovements('', '', '', '', 'created', 'desc', 1, 10);
      try
        oList.LoadFromDataSet(oData.DataSet, 'reference', '', 'kind');
      finally
        oData.Free;
      end;
      vRight := Card('Latest movements',
        'ListGroup.LoadFromDataSet over the movements ledger.', oList.HTML);
    finally
      oList.Free;
    end;

    oRoot.AddRaw(Cols([vLeft, vRight], cw6));
    vBody := oRoot.HTML;
  finally
    oRoot.Free;
  end;
  Result := BuildShell(aCtx, 'Dashboard', vBody, []);
end;

{ ... truncated, see the full demo at 60.HTML/01.RunTime/13.Warehouse/sgcWMS_Pages.pas }
```

