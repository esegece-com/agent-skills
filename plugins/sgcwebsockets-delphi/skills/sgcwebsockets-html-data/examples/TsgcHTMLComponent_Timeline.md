# TsgcHTMLComponent_Timeline - Example

Extracted from `AppPages.pas` in the **60.HTML/01.RunTime/11.WebBroker** demo: the interface `uses` clause, the `TsgcHTMLComponent_Timeline` instance declarations and the routines that use them.

API reference: [TsgcHTMLComponent_Timeline](../reference/api/TsgcHTMLComponent_Timeline.md)
Source demo: `60.HTML/01.RunTime/11.WebBroker` (file `AppPages.pas`)

```pascal
uses
  System.SysUtils, System.Classes, System.JSON;

  oTimeline: TsgcHTMLComponent_Timeline;
  oTimeline: TsgcHTMLComponent_Timeline;

function TimelineCSS: string;
var
  oTimeline: TsgcHTMLComponent_Timeline;
begin
  if vTimelineCSS = '' then
  begin
    oTimeline := TsgcHTMLComponent_Timeline.Create(nil);
    try
      vTimelineCSS := TAppTimelineCSS(oTimeline).GetCSS;
    finally
      oTimeline.Free;
    end;
  end;
  Result := vTimelineCSS;
end;

function BuildDashboardLiveFragment: string;
var
  oServer: TServerMethods1;
  oStats, oJson: TJSONObject;
  oMonths, oActivity, oOrders: TJSONArray;
  oRoot: TsgcHTMLNodeList;
  oCards, oCol, oSplit, oColLeft, oColRight, oStamp: TsgcHTMLContainer;
  oCard: TsgcHTMLCard;
  oTimeline: TsgcHTMLComponent_Timeline;
  oItem: TsgcHTMLTimelineItem;
  oTable: TsgcHTMLTable;
  oRow: TsgcHTMLTableRow;
  vKind, vTrend: string;
  vCount, i: Integer;

  procedure AddStat(const aTitle, aValue: string; aColor: TsgcHTMLStatColor;
    aTrend: TsgcHTMLStatTrend; const aTrendValue, aCardID: string);
  begin
    oCol := TsgcHTMLContainer.Create('div');
    oCol.CSSClass := 'col-6 col-xl-3';
    oCol.AddRaw(TsgcHTMLComponent_StatCard.Build(aTitle, aValue, aColor, aTrend,
      aTrendValue, aCardID));
    oCards.Add(oCol);
  end;

begin
  // ... every value below comes from the DataSnap backend as JSON, the
  // renderer owns and frees the returned instances (in-process ownership)
  oServer := TServerMethods1.Create(nil);
  try
    oStats := oServer.GetDashboardStats;
    oMonths := oServer.GetRevenueByMonth;
    oActivity := oServer.GetRecentActivity;
    oOrders := oServer.GetOrders('');
  finally
    oServer.Free;
  end;
  try
    vTrend := '';
    if oMonths.Count > 0 then
      vTrend := IntToStr(JsonInt(JsonObjAt(oMonths, oMonths.Count - 1), 'count')
        ) + ' this month';

    oRoot := TsgcHTMLNodeList.Create;
    try
      // --- stat cards row (sgcHTML StatCard components) --- //
      oCards := TsgcHTMLContainer.Create('div');
      oCards.CSSClass := 'row g-3 mb-4';
      AddStat('Customers', IntToStr(JsonInt(oStats, 'customers')), scPrimary,
        stNone, '', 'stat-customers');
      AddStat('Orders', IntToStr(JsonInt(oStats, 'orders')), scInfo, stUp,
        vTrend, 'stat-orders');
      AddStat('Revenue', FmtMoney(JsonFloat(oStats, 'revenue')), scSuccess,
        stNone, '', 'stat-revenue');
      AddStat('Products', IntToStr(JsonInt(oStats, 'products')), scWarning,
        stNone, '', 'stat-products');
      oRoot.Add(oCards);

      // --- recent activity timeline + latest orders --- //
      oSplit := TsgcHTMLContainer.Create('div');
      oSplit.CSSClass := 'row g-3';

      oColLeft := TsgcHTMLContainer.Create('div');
      oColLeft.CSSClass := 'col-12 col-lg-6';
      oCard := TsgcHTMLCard.Create;
      oCard.CSSClass := 'h-100 shadow-sm';
      oCard.Header.Add(TsgcHTMLHeading.Create('Recent activity', 5));
      oTimeline := TsgcHTMLComponent_Timeline.Create(nil);
      try
        oTimeline.TimelineID := 'dash-timeline';
        vCount := oActivity.Count;
        if vCount > 6 then
          vCount := 6;
        for i := 0 to vCount - 1 do
        begin
          oJson := JsonObjAt(oActivity, i);
          oItem := oTimeline.Items.Add;
          oItem.Title := JsonStr(oJson, 'text');
          oItem.Timestamp := JsonStr(oJson, 'ts');
          vKind := JsonStr(oJson, 'kind');
          if SameText(vKind, 'customer') then
            oItem.Color := '#0d6efd'
          else if SameText(vKind, 'order') then
            oItem.Color := '#198754'
          else if SameText(vKind, 'product') then
            oItem.Color := '#ffc107'
          else
            oItem.Color := '#6c757d';
        end;
        oCard.Body.AddRaw(oTimeline.HTML);
      finally
        oTimeline.Free;
      end;
      oColLeft.Add(oCard);
      oSplit.Add(oColLeft);

      oColRight := TsgcHTMLContainer.Create('div');
      oColRight.CSSClass := 'col-12 col-lg-6';
      oCard := TsgcHTMLCard.Create;
      oCard.CSSClass := 'h-100 shadow-sm';
      oCard.Header.Add(TsgcHTMLHeading.Create('Latest orders', 5));
      oTable := TsgcHTMLTable.Create;
      oTable.CSSClass := 'table table-sm table-hover align-middle mb-0';
      oTable.TheadClass := 'table-light';
      oTable.AddColumn('Number');
      oTable.AddColumn('Customer');
      oTable.AddColumn('Status');
      oTable.AddColumn('Total', 'text-end');
      // ... GetOrders returns the list newest first, render the top 5
      vCount := oOrders.Count;
      if vCount > 5 then
        vCount := 5;
      if vCount = 0 then
        oTable.AddEmptyRow('No orders yet.', 4)
      else
        for i := 0 to vCount - 1 do
        begin
          oJson := JsonObjAt(oOrders, i);
          oRow := oTable.AddRow;
          oRow.AddCellText(JsonStr(oJson, 'number'));
          oRow.AddCellText(JsonStr(oJson, 'customerName'));
          oRow.AddCellRaw(OrderStatusBadge(JsonStr(oJson, 'status')));
          oRow.AddCellText(FmtMoney(JsonFloat(oJson, 'total')), 'text-end');
        end;
      oCard.Body.Add(oTable);
      oColRight.Add(oCard);
      oSplit.Add(oColRight);
      oRoot.Add(oSplit);

      // --- polling stamp, proves the fragment refreshes without WebSocket --- //
      oStamp := TsgcHTMLContainer.Create('div');
      oStamp.CSSClass := 'text-muted small mt-2';
      oStamp.AddText('Updated at ' + FormatDateTime('hh:nn:ss', Now) +
        ', auto-refresh every 5 s over plain HTTP polling.');
      oRoot.Add(oStamp);

      Result := oRoot.HTML;
    finally
      oRoot.Free;
    end;
  finally
    oStats.Free;
    oMonths.Free;
    oActivity.Free;
    oOrders.Free;
  end;
end;

```

