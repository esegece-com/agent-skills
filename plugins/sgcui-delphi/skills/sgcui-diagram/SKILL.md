---
name: sgcui-diagram
description: Use for the eSeGeCe sgcDiagram components in Delphi or C++Builder: diagram view, shape palette, minimap, data and status bindings, and a live WebSocket status source.
compatibility: Requires Delphi 7 to Delphi 13 (FireMonkey from Delphi XE6), or C++Builder 2007 to 13. A valid eSeGeCe license is required.
metadata:
  author: eSeGeCe
  version: "2026.11.0"
  product: sgcUI
---

# sgcDiagram

sgcDiagram is a diagram editor and viewer: flowcharts, org charts, network
maps, BPMN, UML and P&ID. A view shows a `TsgcDiagramDocument` (its `Diagram`
property) of nodes and connectors. The document routes the connectors, keeps
the undo history, saves JSON and exports PNG and SVG, and it works without
any UI as well.

## When to use this skill

- Let the user draw flowcharts or org charts from a shape palette
- Build a diagram in code from your own data and lay it out automatically
- Turn a dataset with a parent key into an org chart that follows the data
- Show a read-only process map or network map with live status colours
- Save and load diagrams as JSON, export PNG or SVG, print
- Import draw.io, Visio or GraphML files

For charts of numbers load `sgcui-charts`. For a diagram inside a dashboard
tile, host the view in a tile as described in `sgcui-dashboard`.

## Install and uses clause

The components are on the SGC Diagram palette page:

```pascal
uses
  sgcDiagram_Types, sgcDiagram_Model, sgcDiagram_VCL;
```

`sgcDiagram_Types` gives you the shapes (`dgsProcess`, `dgsDecision`,
`dgsTerminator`, `dgsRoundRect`, ...) and connector values,
`sgcDiagram_Model` the document, nodes and connectors. FireMonkey uses
`sgcDiagram_FMX`. Automatic layouts are in `sgcDiagram_Layout`, data binding
in `sgcDiagram_Data` (both Registered). The live status source for
sgcWebSockets is in the separate sgcDiagramWS package.

## Before you start, ask the developer

If your host offers a structured question tool, for example Claude Code's
`AskUserQuestion`, use it. Otherwise ask in chat before writing code:

1. **Editor or viewer?** A viewer sets `ReadOnly := True`; an editor adds a
   palette and usually a minimap.
2. **Who places the nodes?** The user, your code with coordinates, or an
   automatic layout (Registered).
3. **Registered or Community?** Community routes orthogonal connectors as
   simple elbows, allows one layer, and has no layouts, data binding, BPMN,
   UML, P&ID or mind map libraries, imports or live status.
4. **How large?** Hundreds of nodes need bulk updates; thousands also need a
   lighter level of detail when zoomed out.
5. **VCL or FireMonkey?** FireMonkey needs Delphi XE6 or later. Mobile has no
   drag from the palette: tap an item, then tap the view.

## Components in this skill

| Component | Use it for |
| --- | --- |
| `TsgcVCLDiagramView` / `TsgcFMXDiagramView` | Edits or shows a document, zoom, pan, export, print |
| `TsgcVCLDiagramPalette` / `TsgcFMXDiagramPalette` | Searchable shape libraries to drag from |
| `TsgcVCLDiagramMinimap` / `TsgcFMXDiagramMinimap` | Overview of the whole diagram |
| `TsgcDiagramDataBinding` | Builds and rebuilds a diagram from a dataset (Registered) |
| `TsgcDiagramStatusBinding` | Paints live values and rules over nodes (Registered) |
| `TsgcDiagramWSStatusSource` | Feeds the status binding from an sgcWebSockets client |

The model classes are `TsgcDiagramDocument`, `TsgcDiagramNode` and
`TsgcDiagramConnector`; the layouts are `TsgcDiagramLayeredLayout` and
`TsgcDiagramTreeLayout`.

## Quickstart, a small flowchart

```pascal
procedure TFormMain.CreateDiagram;
var
  oStart, oCheck, oDone: TsgcDiagramNode;
begin
  FPalette := TsgcVCLDiagramPalette.Create(Self);
  FPalette.Parent := Self;
  FPalette.Align := alLeft;
  FPalette.Width := 180;
  FView := TsgcVCLDiagramView.Create(Self);
  FView.Parent := Self;
  FView.Align := alClient;
  FPalette.View := FView;

  // three nodes and two connectors, one undo step
  FView.Diagram.BeginTransaction('Create');
  try
    oStart := FView.Diagram.AddNode(dgsTerminator, 40, 40, 140, 50, 'Start');
    oCheck := FView.Diagram.AddNode(dgsDecision, 30, 140, 160, 90, 'Valid?');
    oDone := FView.Diagram.AddNode(dgsProcess, 40, 290, 140, 60, 'Save');
    FView.Diagram.AddConnector(oStart, oCheck);
    FView.Diagram.AddConnector(oCheck, oDone).Labels.Add.Text := 'Yes';
  finally
    FView.Diagram.EndTransaction;
  end;
  FView.ZoomToFit;
end;
```

On FireMonkey the code is the same with `TsgcFMXDiagramPalette`,
`TsgcFMXDiagramView`, the unit `sgcDiagram_FMX` and
`Align := TAlignLayout.Client`. A pinch zooms, a finger on a node drags it.

## Building a large diagram in code

Route once at the end instead of after every connector:

```pascal
procedure TFormMain.BuildNetwork(aCount: Integer);
var
  i: Integer;
  oHub, oHost: TsgcDiagramNode;
begin
  // no route per connector: one RouteAll at the end
  FView.Diagram.Routing.AutoRoute := False;
  FView.Diagram.BeginUpdate;
  try
    oHub := FView.Diagram.AddNode(dgsProcess, 0, 0, 160, 60, 'Core switch');
    for i := 1 to aCount do
    begin
      oHost := FView.Diagram.AddNode(dgsProcess, (i mod 20) * 200,
        (i div 20 + 1) * 120, 160, 60, Format('Host %d', [i]));
      FView.Diagram.AddConnector(oHub, oHost);
    end;
  finally
    FView.Diagram.EndUpdate;
  end;
  FView.Diagram.Routing.AutoRoute := True;
  FView.Diagram.RouteAll;
  FView.ZoomToFit;
end;
```

To let the library place the nodes (Registered), run a layout on the
document:

```pascal
function TFormMain.ArrangeFlowchart: Integer;
var
  oLayout: TsgcDiagramLayeredLayout;
begin
  oLayout := TsgcDiagramLayeredLayout.Create(FView.Diagram);
  try
    oLayout.Direction := dglLeftToRight;
    oLayout.LayerSpacing := 80;
    oLayout.NodeSpacing := 40;
    oLayout.Execute;
    Result := oLayout.Crossings;
  finally
    oLayout.Free;
  end;
end;
```

Save with `FView.Diagram.SaveToFile('network.json');`, load with
`FView.Diagram.LoadFromFile('network.json');`, and export with
`FView.SaveToPNG('network.png', 2);` (the second argument is the scale) or
`FView.SaveToSVG('network.svg');`. A diagram file is the same in every
edition.

## Things that catch people out

- A change made in code outside `BeginTransaction`/`EndTransaction` clears
  the undo and redo stacks. Wrap code changes in a transaction to keep them
  undoable.
- Routes are computed at the outermost `EndUpdate`, and only while
  `Routing.AutoRoute` is True. An unclosed `BeginUpdate` leaves connectors
  without a route.
- After a drag, routes far from the pointer finish in idle slices while
  `Diagram.RoutePending` is True. Call `FView.Diagram.FlushRoutes;` before you
  read connector points or export from code.
- Large diagrams zoomed out: recent builds add `FView.PlainDetail := True;`
  with `FView.PlainDetailTextSize := 6;`, which paints nodes as plain boxes and
  connectors as thin lines when the node text would be smaller than that many
  pixels. It is off by default and never affects export or print. Check that
  your build has it before you use it.
- In Community, `Layers.Add` raises `EsgcDiagramError` when a layer already
  exists, and `sgcDiagram_Layout` and `sgcDiagram_Data` compile to empty
  units, so the layout and binding classes are missing.
- Node and connector Ids are unique in a document. Setting a duplicate Id
  raises `EsgcDiagramError`.
- The clipboard is internal to the application; it does not exchange
  diagrams with other programs.
- On a selected node the resize handles cover the side ports. Click empty
  space first, or set the connector tool, to draw a connector.
- A `TsgcDiagramDataBinding` rebuild clears the undo history, and edits made
  in the view are not written back to the dataset. On Delphi 10.2 and later a
  console application or service must call `CheckSynchronize` for the rebuild.

## Routing

- **Find a component**: `reference/components-index.md` lists every component and its `unit`, grouped by module.
- **Uses clause**: add the component's `unit:` value (shown on its API page) to your `uses` clause. Nothing compiles without it.
- **API detail**: `reference/api/<Component>.md` has the Properties, Events and Methods, each in both Delphi and C++Builder form. Where the help documents a component, the page also opens with an `Overview` section (what it is and how to set it up) and ends with `Method details` (parameters, return value, remarks and examples for each documented method).
- **Option / enum / event types**: property and event types link to `reference/types/<TypeName>.md`, which documents the sub-properties of option classes, the values of enums, and the parameter list of event handlers.
- **Examples**: `examples/index.md` is the full demo catalog; `examples/<Component>.md` is a focused, real usage snippet.
- **Concepts**: `concepts/overview.md` (getting started + uses-clause rule).
- **Version history**: `reference/history.md` lists what changed in each sgcUI release.

Only public and published members are documented. Method bodies, private fields and protected members are intentionally not included.

