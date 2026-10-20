# Editions

sgcUI is not a single-edition library. Every product is built from the same source in each edition, and the edition decides which units and features a build compiles. It is a compile time choice in `sgcVer.inc`, not a runtime switch.

- **Registered**: every unit of the products your licence owns, including the sgcWebSockets bridges.
- **Trial**: the same features as Registered, compiled with `SGC_TRIAL`. It shows a trial notice once the release window named in the build has passed.
- **Community**: a free edition, compiled with `SGC_COMMUNITY` (which also turns off `SGC_TRIAL`). It never includes the sgcWebSockets bridges (the `*WS` units and packages), and it leaves out the features listed below.

## Licences

| Licence | Products |
| --- | --- |
| sgcUI Standard | sgcGrid, sgcNavigation, sgcToolbar, sgcEditors |
| sgcUI Professional | Standard plus sgcCharts, sgcDashboard, sgcGauges |
| sgcUI Enterprise | Professional plus sgcPivotGrid, sgcPlanner, sgcDiagram, sgcWizard, sgcMaps, sgcPDF, sgcReports, sgcRichEdit |
| sgcUI All-Access | every sgcUI product |
| Single products | sgcPDF, sgcPlanner, sgcReports, sgcMaps and sgcRichEdit are also sold on their own |

sgcUICore, the shared layer (themes, printing and print preview, validation, the AI provider abstraction), is installed with every product.

## Community edition per product

| Product | Community | Not compiled in Community |
| --- | --- | --- |
| sgcUICore | Yes, installed with the Community products | The sgcUICoreWS bridge with `TsgcUIAIChatProvider`. Printing, print preview, validation and the AI query engines are in every edition. PDF export of the controls needs the sgcUIPDF bridge and a licensed sgcPDF. |
| sgcGrid | Yes | `SGC_GRID_EDIT` off: in-place editing (`StartEdit`, `CommitEdit`, `OnValidate` ...) and every feature that changes data (`PasteFromClipboard`, `Undo`, `Redo`, `InsertRow`, `DeleteSelectedRows`, the sgcEditors cell editors, `WriteBack` and `SyncCursor` of `TsgcGridSource_DataSet`). `SGC_GRID_ADVANCED` off: tree rows, master detail rows, `SaveToXLSX` and Excel mode, cell formatting, sheets, column formulas, server mode, the card view and `TsgcGridDataStore`. No sgcGridWS bridge (feed sources, `TsgcGridAIQuery`). Sorting, filtering, the filter row, the find panel, grouping, summaries, frozen columns, layouts and `TsgcGridAI` are included. |
| sgcEditors | Yes, all 17 controls | `SGC_EDITORS_ADVANCED` off: the 24 data-aware classes (`sgcEditors_Data`, `sgcEditors_VCL_DB` and `sgcEditors_FMX_DB` compile empty), the HSV square and alpha bar of the colour picker, the auto-complete list of the token edit, and the second thumb of the range slider. |
| sgcNavigation | Yes | `SGC_NAVIGATION_ADVANCED` off: the command palette, tab drag reorder, pinned tabs, tear-off, `SaveLayout` and `LoadLayout`, the breadcrumb edit mode and the docking manager. `SGC_NAVIGATION_ACTIONS` off: the `Action` property of `TsgcNavigationItem`. |
| sgcToolbar | Yes | `SGC_TOOLBAR_ADVANCED` off: the overflow menu (`OverflowMenu`), the `Action` property of `TsgcToolbarItem` and the Ribbon (`TsgcVCLRibbon`, `TsgcFMXRibbon`). |
| sgcCharts | Yes, all 13 series | `SGC_CHARTS_FINANCIAL` off: panes, indicator series, volume series, the aggregator, drawing tools, the last value marker and the bid/ask band. `SGC_CHARTS_ADVANCED` off: the chart designer and the advanced members of `TsgcChartTableLink`. No sgcWebSockets bridge. |
| sgcDashboard | Yes | `SGC_DASHBOARD_PERSIST` off: `AllowDrag`, `AllowResize`, `OnLayoutChanged`, the `SaveLayout` and `LoadLayout` methods, `Locked` on the VCL tile. `SGC_DASHBOARD_ADVANCED` off: cross-filtering and the filter bar, the runtime designer (`EditMode`, `AddTile`, `Undo` ...), `LastFilter` and `ApplyFilters` of the AI router. No sgcDashboardWS bridge (`TsgcDashboardSource_WebSocket`, `_MQTT`, `_SSE`). |
| sgcGauges | Yes, six gauge types | `SGC_GAUGES_ADVANCED` off: the VU meter, clock, compass and annunciator, scales and pointers after the first one (kept, not drawn), the 14 segment and dot matrix displays (drawn as 7 segment). No sgcGaugesWS bridge. |
| sgcPivotGrid | Yes | `SGC_PIVOTGRID_ADVANCED` off: calculated fields, show values as, Top N, layout persistence and the pivot chart (units `sgcPivotGrid_Expr`, `sgcPivotGrid_ShowAs`, `sgcPivotGrid_Layout`, `sgcPivotGrid_ChartTable`). |
| sgcPlanner | Yes | `SGC_PLANNER_ADVANCED` off: recurrence, auto-scheduling (`Schedule` and `SetBaseline` raise `EsgcPlannerError`), drawn dependencies, critical path, baselines, the resource Timeline view, swimlanes and WIP limits, `TsgcPlannerICalendar` and `TsgcPlannerMSProject`. |
| sgcDiagram | Yes | `SGC_DIAGRAM_ADVANCED` off: automatic layout (`TsgcDiagramLayeredLayout`, `TsgcDiagramTreeLayout`), obstacle avoiding orthogonal routing, `TsgcDiagramDataBinding`, layers beyond the first, the BPMN, UML, P&ID and Mind map libraries, pools and lanes, mind map mode, draw.io, Visio and GraphML import, live status (`TsgcDiagramStatusBinding`, `TsgcDiagramWSStatusSource`). |
| sgcWizard | Yes | Nothing. Community has the full feature set. |
| sgcMaps | Yes | `SGC_MAPS_OFFLINE` off: the offline pack (tile downloader, MBTiles and PMTiles tile sources, offline geocoder, offline router). |
| sgcReports | Yes, only over a licensed sgcPDF | `SGC_REPORTS_ADVANCED` off: the native end-user designer (`TsgcVCLReportDesigner`, `TsgcFMXReportDesigner`), DOCX export, the Chart and PivotTable bridges and sgcReportsHTML. |
| sgcPDF | No | No Community edition for Delphi and C++Builder. |
| sgcRichEdit | No | No Community edition. Included in sgcUI Enterprise and All-Access, and sold on its own. |

## Code for every edition

A unit that must compile against both Registered and Community includes `sgcVer.inc` and puts code that uses a gated member inside the product's define, for example `{$IFDEF SGC_GRID_EDIT}` or `{$IFDEF SGC_PLANNER_ADVANCED}`. A form that contains a component or sets a property that does not exist in Community does not load in a Community build.

