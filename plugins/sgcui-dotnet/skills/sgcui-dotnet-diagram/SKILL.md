---
name: sgcui-dotnet-diagram
description: Use for the eSeGeCe sgcDiagram controls in C# or .NET (WinForms, WPF, Avalonia): diagram view, shape palette, minimap, the shared diagram document, data and status bindings, and a live WebSocket status source.
compatibility: Requires .NET 8 to 10 or .NET Framework 4.7.2 on Windows for the WinForms and WPF controls, .NET 8 to 10 with Avalonia 12 for the Avalonia controls; the models also target .NET Standard 2.0 and .NET 6. A valid eSeGeCe license is required.
metadata:
  author: eSeGeCe
  version: "2026.11.0"
  product: sgcUI .NET
---

# sgcDiagram .NET

sgcDiagram is a diagram editor and viewer for WinForms, WPF and Avalonia:
flowcharts, org charts, network maps, BPMN, UML and P&ID. A view shows a
`TsgcDiagramDocument` (its `Diagram` property) of nodes and connectors. The
document routes the connectors, keeps the undo history, saves JSON and exports
PNG and SVG, and it works without any UI as well.

## When to use this skill

- Let the user draw flowcharts or org charts from a shape palette
- Build a diagram in code from your own data and lay it out automatically
- Bind a collection with a parent key to an org chart that follows the data
- Show a read-only process or network map
- Save and load diagrams as JSON, export PNG or SVG, print
- Keep large diagrams fast when zoomed out

For charts of numbers load `sgcui-dotnet-charts`. For a diagram inside a
dashboard tile, host the view in a plain tile as described in
`sgcui-dotnet-dashboard`.

## Install

| Package | What it brings |
| --- | --- |
| `esegece.sgcDiagram.WinForms`, `.Wpf`, `.Avalonia` | View, palette and minimap for that host |
| `esegece.sgcDiagram` | The document model, router, layouts and import, without UI |
| `esegece.sgcDiagram.Rendering` | Headless raster export |
| `esegece.sgcDiagram.sgcWebSockets` | Live status source from an sgcWebSockets client (Registered) |

Community ids carry a `.Community` suffix, for example
`esegece.sgcDiagram.WinForms.Community`; the sgcWebSockets bridge is
Registered only. The namespace is `esegece.sgcDiagram`. XAML uses
`xmlns:sgc="https://www.esegece.com/sgcui"`.

## Before you start, ask the developer

Use a structured question tool if your host has one, for example Claude Code's
`AskUserQuestion`. Otherwise ask in chat:

1. **WinForms, WPF or Avalonia?** `TsgcWinFormsDiagramView`,
   `TsgcWpfDiagramView` or `TsgcAvaloniaDiagramView`; the document code is the same.
2. **Editor or viewer?** A viewer sets `ReadOnly = true`; an editor adds a
   palette and usually a minimap.
3. **Who places the nodes?** The user, your code with coordinates, or an
   automatic layout (Registered).
4. **Registered or Community?** Community routes orthogonal connectors as
   simple elbows, allows one layer, and has no layered or tree layouts and no
   data binding (`NodesSource`, `NodesDataSource`).
5. **How large?** Hundreds of nodes need bulk updates; thousands also need
   the plain level of detail when zoomed out.

## Components in this skill

| Component | Use it for |
| --- | --- |
| `TsgcWinFormsDiagramView` / `TsgcWpfDiagramView` / `TsgcAvaloniaDiagramView` | Edits or shows a document, zoom, pan, undo, export, print |
| `TsgcWinFormsDiagramPalette` / `TsgcWpfDiagramPalette` / `TsgcAvaloniaDiagramPalette` | Searchable shape libraries to drag from, `View` names the target |
| `TsgcWinFormsDiagramMinimap` / `TsgcWpfDiagramMinimap` / `TsgcAvaloniaDiagramMinimap` | Overview of the whole diagram |
| `TsgcDiagramDocument`, `TsgcDiagramNode`, `TsgcDiagramConnector` | The model |
| `TsgcDiagramLayeredLayout`, `TsgcDiagramTreeLayout` | Automatic layouts (Registered) |
| `TsgcDiagramDataBinding` | Builds and rebuilds a diagram from rows (Registered) |

## Quickstart, WinForms: a small flowchart

```csharp
using System.Windows.Forms;
using esegece.sgcDiagram;

namespace Sample
{
    public class DiagramForm : Form
    {
        private readonly TsgcWinFormsDiagramView FView;

        public DiagramForm()
        {
            Width = 1000;
            Height = 700;
            FView = new TsgcWinFormsDiagramView { Dock = DockStyle.Fill };
            TsgcWinFormsDiagramPalette oPalette = new TsgcWinFormsDiagramPalette { Dock = DockStyle.Left, Width = 180 };
            Controls.Add(FView);
            Controls.Add(oPalette);
            if (oPalette.Items.Count == 0)
                oPalette.LoadDefaultItems();
            oPalette.View = FView;

            // one routing pass at EndUpdate
            TsgcDiagramDocument oDoc = FView.Diagram;
            oDoc.BeginUpdate();
            try
            {
                TsgcDiagramNode oStart = oDoc.AddNode(TsgcDiagramShape.dgsTerminator, 0, 0, 120, 44, "Start");
                TsgcDiagramNode oCheck = oDoc.AddNode(TsgcDiagramShape.dgsDecision, 0, 100, 150, 80, "In stock?");
                TsgcDiagramNode oShip = oDoc.AddNode(TsgcDiagramShape.dgsProcess, 0, 240, 150, 56, "Ship order");
                TsgcDiagramNode oOrder = oDoc.AddNode(TsgcDiagramShape.dgsProcess, 220, 240, 150, 56, "Order stock");
                oDoc.AddConnector(oStart, oCheck);
                oDoc.AddConnector(oCheck, oShip).Labels.Add().Text = "Yes";
                oDoc.AddConnector(oCheck, oOrder).Labels.Add().Text = "No";
                oDoc.AddConnector(oOrder, oShip);
            }
            finally
            {
                oDoc.EndUpdate();
            }
            FView.ZoomToFit();
        }
    }
}
```

Undo and redo are `FView.Undo()` and `FView.Redo()`; save and load with
`FView.Diagram.SaveToFile(vFile)` and `LoadFromFile(vFile)`, export with
`FView.SaveToPNG(vFile)` and `FView.SaveToSVG(vFile)`.

## Quickstart, WPF

```xml
<Window x:Class="Sample.DiagramWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:sgc="https://www.esegece.com/sgcui"
        Title="Flowchart" Width="1000" Height="700">
    <DockPanel>
        <sgc:TsgcWpfDiagramPalette x:Name="Palette" DockPanel.Dock="Left" Width="180" />
        <sgc:TsgcWpfDiagramMinimap x:Name="Minimap" DockPanel.Dock="Right" Width="200" />
        <sgc:TsgcWpfDiagramView x:Name="View" ShowGrid="True" />
    </DockPanel>
</Window>
```

```csharp
using System.Windows;
using esegece.sgcDiagram;

namespace Sample
{
    public partial class DiagramWindow : Window
    {
        public DiagramWindow()
        {
            InitializeComponent();
            if (Palette.Items.Count == 0)
                Palette.LoadDefaultItems();
            Palette.View = View;
            Minimap.View = View;
            TsgcDiagramNode oA = View.Diagram.AddNode(TsgcDiagramShape.dgsProcess, 0, 0, 150, 56, "Receive");
            TsgcDiagramNode oB = View.Diagram.AddNode(TsgcDiagramShape.dgsProcess, 0, 120, 150, 56, "Approve");
            View.Diagram.AddConnector(oA, oB);
        }
    }
}
```

## Quickstart, Avalonia

```xml
<Window xmlns="https://github.com/avaloniaui"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:sgc="https://www.esegece.com/sgcui"
        x:Class="Sample.DiagramAvaloniaWindow"
        Title="Flowchart" Width="1000" Height="700">
    <DockPanel>
        <sgc:TsgcAvaloniaDiagramPalette x:Name="Palette" DockPanel.Dock="Left" Width="180" />
        <sgc:TsgcAvaloniaDiagramView x:Name="View" />
    </DockPanel>
</Window>
```

```csharp
using Avalonia.Controls;
using esegece.sgcDiagram;

namespace Sample
{
    public partial class DiagramAvaloniaWindow : Window
    {
        public DiagramAvaloniaWindow()
        {
            InitializeComponent();
            if (Palette.Items.Count == 0)
                Palette.LoadDefaultItems();
            Palette.View = View;
            TsgcDiagramNode oA = View.Diagram.AddNode(TsgcDiagramShape.dgsTerminator, 0, 0, 120, 44, "Start");
            TsgcDiagramNode oB = View.Diagram.AddNode(TsgcDiagramShape.dgsProcess, 0, 100, 150, 56, "Work");
            View.Diagram.AddConnector(oA, oB);
        }
    }
}
```

## A large diagram from your data

`NodesSource` and `LinksSource` (WPF and Avalonia) or `NodesDataSource` and
`LinksDataSource` (WinForms) build the diagram from collections and rebuild it
when the data changes (Registered). The binding is one way: edits in the view
are not written back. Shape, node size and layout are set on `DataBinding`:

```csharp
using System.Collections.ObjectModel;
using esegece.sgcDiagram;

namespace Sample
{
    public class TEmployee
    {
        public string Id { get; set; }
        public string Name { get; set; }
        public string ManagerId { get; set; }
    }

    public static class OrgChartSetup
    {
        public static void Bind(TsgcWpfDiagramView aView, ObservableCollection<TEmployee> aStaff)
        {
            aView.ReadOnly = true;
            aView.NodeKeyMember = nameof(TEmployee.Id);
            aView.NodeLabelMember = nameof(TEmployee.Name);
            aView.NodeParentMember = nameof(TEmployee.ManagerId);
            aView.DataBinding.Layout = TsgcDiagramBindingLayout.dgbTree;
            aView.DataBinding.Direction = TsgcDiagramDirection.dglTopToBottom;
            aView.DataBinding.NodeShape = TsgcDiagramShape.dgsRoundRect;
            // a lighter level of detail for thousands of nodes, the view only
            aView.PlainDetail = true;
            aView.PlainDetailTextSize = 6;
            aView.NodesSource = aStaff; // builds the diagram now, rebuilds on changes
        }
    }
}
```

`PlainDetail` (false by default) and `PlainDetailTextSize` (6 by default) are
on the three views: while the node text at the current zoom would be smaller
than that many pixels (at 96 PPI), the view paints nodes as plain boxes and
connectors as plain lines, without text, arrows or labels. Exports and print
always draw the full detail. They are new in the current build; check that
your package version has them. For diagrams built in code, a layout runs on
the document: `new TsgcDiagramLayeredLayout(View.Diagram)` with `Direction`,
`LayerSpacing` and `NodeSpacing`, then `Execute()` (Registered).

## Things that catch people out

- A change made in code outside `BeginTransaction`/`EndTransaction` clears
  the undo and redo stacks. Wrap code changes in a transaction to keep them
  undoable.
- Routes are computed at the outermost `EndUpdate`. An unclosed
  `BeginUpdate` leaves connectors without a route.
- After a drag, routes far from the pointer finish in idle slices while
  `Diagram.RoutePending` is true. Call `Diagram.FlushRoutes()` before you read
  connector points or export from code.
- In Community, the layout and data binding classes and the binding members
  of the views do not exist, and a second layer raises `EsgcDiagramError`.
- Node and connector Ids are unique in a document. Setting a duplicate Id
  raises `EsgcDiagramError`.
- A data binding rebuild clears the undo history.
- Change bound collections on the UI thread (WinForms `BeginInvoke`, WPF
  `Dispatcher.BeginInvoke`, Avalonia `Dispatcher.UIThread.Post`).
- The clipboard is internal to the application; it does not exchange
  diagrams with other programs.

## Routing

- **API detail**: `reference/api/<Component>.md` has the properties, events and methods, each with its C# signature and, where the help documents it, a description. A documented component also has an `## Overview` section and a `## Method details` section with each method's parameters, return value, remarks and C# example.
- **Option / enum / delegate types**: property and event types link to `reference/types/<TypeName>.md`.
- **Examples**: `examples/<Component>.md` is a trimmed snippet from the shipped demo; `examples/index.md` maps every component to its demo.
- **Getting started**: `concepts/overview.md` covers the packages, the namespaces, the host naming rule and XAML.

## What is documented

Public instance properties, events and methods declared anywhere in the
library's own class chain. Members inherited from the .NET base classes are
left out, as are internals, so a page shows the surface a caller writes
against and nothing else.

If a component you need is not here, read `concepts/coverage.md` in the
`sgcui-dotnet` skill before assuming a different name for it.
The .NET assemblies carry fewer components than the Delphi library, and saying
so is more useful than guessing an API that does not exist.
