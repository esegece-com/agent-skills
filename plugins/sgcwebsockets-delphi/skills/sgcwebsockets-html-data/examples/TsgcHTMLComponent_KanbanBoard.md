# TsgcHTMLComponent_KanbanBoard - Example

Extracted from `sgcHelpdesk_Pages.pas` in the **60.HTML/01.RunTime/09.Helpdesk** demo: the interface `uses` clause, the `TsgcHTMLComponent_KanbanBoard` instance declarations and the routines that use them.

API reference: [TsgcHTMLComponent_KanbanBoard](../reference/api/TsgcHTMLComponent_KanbanBoard.md)
Source demo: `60.HTML/01.RunTime/09.Helpdesk` (file `sgcHelpdesk_Pages.pas`)

```pascal
uses
  System.SysUtils, System.Classes, System.Generics.Collections,
  System.NetEncoding,
  // sgcHTML
  sgcHTML_Enums, sgcHTML_Nodes, sgcHTML_Nodes_Bootstrap, sgcHTML_Nodes_Forms,
  sgcHTML_Nodes_Table, sgcHTML_Nodes_Charts, sgcHTML_Template_Bootstrap,
  sgcHTML_Component, sgcHTML_Component_Badge, sgcHTML_Component_KanbanBoard,
  // sgc
  sgcHelpdesk_Types;

  oKanban: TsgcHTMLComponent_KanbanBoard;

function THelpdeskPages.CreateTicketBoard(const aRows
  : TArray<THelpdeskTicket>): TsgcHTMLComponent_KanbanBoard;
var
  oCol: TsgcHTMLKanbanColumn;
  oLane: TsgcHTMLKanbanSwimlane;
  vColIdx, vI: Integer;
begin
  Result := TsgcHTMLComponent_KanbanBoard.Create(nil);
  try
    Result.BoardID := CS_KANBAN_BOARD_ID;
    Result.CSSHeight := '70vh';
    Result.IncludeCSS := True;
    // drag a card to change its status (column) or priority (swimlane)
    Result.DragEnabled := True;
    Result.DragUpdateURL := '/tickets/kanban-move';
    Result.ShowCardCount := True;
    Result.CollapsibleColumns := True;
    Result.ShowSearch := True;
    Result.SearchPlaceholder := 'Search tickets';
    // "+" form at the bottom of every column / lane cell
    Result.QuickAdd := True;
    Result.QuickAddURL := '/tickets/kanban-add';
    Result.QuickAddText := 'New ticket';
    // clicking a card opens the edit dialog
    Result.EditURL := '/tickets/kanban-edit';
    Result.ShowAssigneeInitials := True;
    Result.LiveSync := FLiveSync;

    for vI := 0 to High(CS_KANBAN_LANES) do
    begin
      oLane := Result.Swimlanes.Add;
      oLane.SwimlaneID := CS_KANBAN_LANES[vI];
      oLane.Title := CS_KANBAN_LANE_LABELS[vI];
    end;

    for vColIdx := 0 to High(CS_KANBAN_COLS) do
    begin
      case vColIdx of
        0:
          oCol := Result.AddColumn(CS_KANBAN_LABELS[vColIdx], hcPrimary);
        1:
          oCol := Result.AddColumn(CS_KANBAN_LABELS[vColIdx], hcInfo);
        2:
          oCol := Result.AddColumn(CS_KANBAN_LABELS[vColIdx], hcWarning);
      else
        oCol := Result.AddColumn(CS_KANBAN_LABELS[vColIdx], hcSecondary);
      end;
      oCol.ColumnID := CS_KANBAN_COLS[vColIdx];
      oCol.AllowedTargets := CS_KANBAN_TARGETS[vColIdx];
      if vColIdx = 1 then
        oCol.WIPLimit := CS_KANBAN_WIP_LIMIT;
      // the server refuses new tickets straight into Closed
      if vColIdx = 3 then
        oCol.QuickAdd := False;
    end;

    for vI := 0 to High(aRows) do
    begin
      // unknown / legacy status values go to New
      vColIdx := KanbanColumnIndex(aRows[vI].Status);
      if vColIdx < 0 then
        vColIdx := 0;
      oCol := TsgcHTMLKanbanColumn(Result.Columns.Items[vColIdx]);
      FillKanbanCard(oCol.Cards.Add, aRows[vI]);
    end;
  except
    Result.Free;
    raise;
  end;
end;

{ ... truncated, see the full demo at 60.HTML/01.RunTime/09.Helpdesk/sgcHelpdesk_Pages.pas }
```

