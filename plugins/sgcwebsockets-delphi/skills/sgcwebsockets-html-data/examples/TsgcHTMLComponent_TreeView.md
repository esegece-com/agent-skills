# TsgcHTMLComponent_TreeView - Example

Extracted from `sgcWMS_Pages.pas` in the **60.HTML/01.RunTime/13.Warehouse** demo: the interface `uses` clause, the `TsgcHTMLComponent_TreeView` instance declarations and the routines that use them.

API reference: [TsgcHTMLComponent_TreeView](../reference/api/TsgcHTMLComponent_TreeView.md)
Source demo: `60.HTML/01.RunTime/13.Warehouse` (file `sgcWMS_Pages.pas`)

```pascal
uses
  System.SysUtils, System.Classes,
  // sgc
  sgcWMS_Types, sgcWMS_DB;

  oTree: TsgcHTMLComponent_TreeView;
  oTree: TsgcHTMLComponent_TreeView;

function TWMSPages.BuildLocationsPage(const aCtx: TWMSPageCtx;
  const aZone: string): string;
var
  oRoot: TsgcHTMLNodeList;
  oTree: TsgcHTMLComponent_TreeView;
  oGrid: TsgcHTMLComponent_Grid;
  oSplit: TsgcHTMLComponent_Splitter;
  oGauge: TsgcHTMLComponent_Gauge;
  oData: TWMSDataSet;
  oZones: TWMSDataSet;
  oTabs: TsgcHTMLComponent_Tabs;
  oTab: TsgcHTMLTabItem;
  vTreeHTML, vGridHTML, vGaugeHTML: string;
  vZone: string;
  vBody: string;
begin
  vZone := aZone;
  if vZone = '' then
    vZone := 'A';

  oRoot := TsgcHTMLNodeList.Create;
  try
    // ---- TreeView straight from the self-referencing table ---- //
    oTree := TsgcHTMLComponent_TreeView.Create(nil);
    try
      oTree.TreeID := 'wmsLocTree';
      oTree.ShowLines := True;
      oTree.Selectable := True;
      oTree.IndentSize := 16;
      oData := FDB.OpenLocationTree;
      try
        oTree.LoadFromDataSet(oData.DataSet, 'id', 'parent_id', 'code');
      finally
        oData.Free;
      end;
      vTreeHTML := Wrap('', oTree.HTML, 'max-height:520px;overflow:auto;');
    finally
      oTree.Free;
    end;

    // ---- the same tree as a Grid in TreeMode, with occupancy ---- //
    oGrid := TsgcHTMLComponent_Grid.Create(nil);
    try
      oGrid.TableID := 'wmsLocGrid';
      oGrid.Responsive := True;
      oGrid.Striped := True;
      oGrid.CSSClass := 'wms-tight';
      oGrid.TreeExpandAll := False;
      oData := FDB.OpenLocationTree;
      try
        SetLabels(oData, ['code', 'Location', 'kind', 'Kind', 'zone', 'Zone',
          'capacity', 'Capacity', 'units', 'Units']);
        oGrid.LoadFromDataSetTree(oData.DataSet, 'id', 'parent_id');
      finally
        oData.Free;
      end;
      vGridHTML := oGrid.HTML;
    finally
      oGrid.Free;
    end;

    oSplit := TsgcHTMLComponent_Splitter.Create(nil);
    try
      oSplit.SplitterID := 'wmsLocSplit';
      oSplit.Orientation := soHorizontal;
      oSplit.InitialSplit := 32;
      oSplit.CSSHeight := '560px';
      oSplit.PersistKey := 'wms.locations';
      oSplit.AddPaneA(vTreeHTML);
      oSplit.AddPaneB(vGridHTML);
      oRoot.AddRaw(Card('Location hierarchy',
        'Zone, aisle, rack and bin. Left: the TreeView. Right: the same ' +
        'rows in a Grid with TreeMode on. Both from one self-join-free SELECT.',
        oSplit.HTML));
    finally
      oSplit.Free;
    end;

    // ---- per-zone occupancy gauges ---- //
    vGaugeHTML := '';
    oZones := FDB.OpenZones;
    try
      while not oZones.DataSet.Eof do
      begin
        oGauge := TsgcHTMLComponent_Gauge.Create(nil);
        try
          oGauge.GaugeID := 'wmsZone' + oZones.AsStr('zone');
          oGauge.Title := 'Zone ' + oZones.AsStr('zone');
          oGauge.Unit_ := '%';
          oGauge.MinValue := 0;
          oGauge.MaxValue := 100;
          oGauge.Width := 150;
          oGauge.Value := FDB.ScalarFloat
            ('SELECT CASE WHEN SUM(l.capacity) > 0 THEN ' +
            'ROUND(COALESCE(SUM(s.qty), 0) * 100.0 / SUM(l.capacity), 0) ' +
            'ELSE 0 END FROM locations l LEFT JOIN stock s ' +
            'ON s.location_id = l.id WHERE l.kind = ''bin'' AND l.zone = ' +
            QuotedStr(oZones.AsStr('zone')));
          oGauge.ColorLow := '#16A34A';
          oGauge.ColorMid := '#F59E0B';
          oGauge.ColorHigh := '#DC2626';
          oGauge.ThresholdMid := 60;
          oGauge.ThresholdHigh := 85;
          vGaugeHTML := vGaugeHTML + Wrap('col-6 col-lg-3 text-center',
            oGauge.HTML);
        finally
          oGauge.Free;
        end;
        oZones.DataSet.Next;
      end;
    finally
      oZones.Free;
    end;

    oTabs := TsgcHTMLComponent_Tabs.Create(nil);
    try
      oTabs.TabsID := 'wmsLocTabs';
      oTabs.Style := tsPill;
      oTab := oTabs.Items.Add as TsgcHTMLTabItem;
      oTab.Title := 'Zone capacity';
      oTab.Content := Wrap('row g-3', vGaugeHTML);
      oTab.Active := True;
      oTab := oTabs.Items.Add as TsgcHTMLTabItem;
      oTab.Title := 'Bin heatmap, zone ' + vZone;
      oTab.Content := Wrap('table-responsive', BuildHeatmapFragment(vZone));
      oRoot.AddRaw(Card('Occupancy', '', oTabs.HTML));
    finally
      oTabs.Free;
    end;

    vBody := oRoot.HTML;
  finally
    oRoot.Free;
  end;
  Result := BuildShell(aCtx, 'Locations', vBody, ['Dashboard', '/',
    'Locations', '']);
end;

{ ... truncated, see the full demo at 60.HTML/01.RunTime/13.Warehouse/sgcWMS_Pages.pas }
```

