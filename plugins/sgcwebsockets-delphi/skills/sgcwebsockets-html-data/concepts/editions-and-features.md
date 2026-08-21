# Editions and Features

Components grouped by the minimum sgcWebSockets edition that includes them. Each edition is a superset of the ones above it: Standard < Professional < Enterprise < All-Access. A component listed under an edition is available in that edition and every higher one (All-Access components are the exception: they ship only in All-Access). Editions are derived from the library's `sgcVer.inc`.

## Indy dependency

sgcWebSockets is built on Indy, and which Indy it uses depends on the edition:

- **Standard** and **Professional** editions use the **standard Indy version that ships with Delphi**. Indy is included with Delphi and must be available in your IDE as usual.
- **Enterprise** and **All-Access** editions include and use **eSeGeCe's own custom Indy version**, bundled with the library and selected by the `SGC_CUSTOM_INDY` define. No separate Indy installation is needed for these editions.

This matters when resolving the `Id*` / `sgcId*` units in your `uses` clause and when troubleshooting Indy-related build issues: confirm which Indy your edition links against before changing Indy settings.

## Standard

Available in Standard and higher.

_No components at this edition in the current build._

## Professional

Available in Professional and higher.

_No components at this edition in the current build._

## Enterprise

Available in Enterprise and higher.

_No components at this edition in the current build._

## All-Access

Available only in the All-Access edition.

| Component | unit |
| --- | --- |
| [TsgcHTMLComponent_Timeline](../reference/api/TsgcHTMLComponent_Timeline.md) | sgcHTML_Component_Timeline |
| [TsgcHTMLComponent_DataTable](../reference/api/TsgcHTMLComponent_DataTable.md) | sgcHTML_Component_DataTable |
| [TsgcHTMLComponent_TreeView](../reference/api/TsgcHTMLComponent_TreeView.md) | sgcHTML_Component_TreeView |
| [TsgcHTMLComponent_Calendar](../reference/api/TsgcHTMLComponent_Calendar.md) | sgcHTML_Component_Calendar |
| [TsgcHTMLComponent_Grid](../reference/api/TsgcHTMLComponent_Grid.md) | sgcHTML_Component_Grid |
| [TsgcHTMLComponent_Map](../reference/api/TsgcHTMLComponent_Map.md) | sgcHTML_Component_Map |
| [TsgcHTMLComponent_KanbanBoard](../reference/api/TsgcHTMLComponent_KanbanBoard.md) | sgcHTML_Component_KanbanBoard |
| [TsgcHTMLComponent_Scheduler](../reference/api/TsgcHTMLComponent_Scheduler.md) | sgcHTML_Component_Scheduler |
| [TsgcHTMLComponent_Gantt](../reference/api/TsgcHTMLComponent_Gantt.md) | sgcHTML_Component_Gantt |
| [TsgcHTMLComponent_Diagram](../reference/api/TsgcHTMLComponent_Diagram.md) | sgcHTML_Component_Diagram |
| [TsgcHTMLComponent_PivotTable](../reference/api/TsgcHTMLComponent_PivotTable.md) | sgcHTML_Component_PivotTable |
| [TsgcHTMLComponent_TreeGrid](../reference/api/TsgcHTMLComponent_TreeGrid.md) | sgcHTML_Component_TreeGrid |
| [TsgcHTMLComponent_Presence](../reference/api/TsgcHTMLComponent_Presence.md) | sgcHTML_Component_Presence |
| [TsgcHTMLComponent_ActivityFeed](../reference/api/TsgcHTMLComponent_ActivityFeed.md) | sgcHTML_Component_ActivityFeed |
| [TsgcHTMLComponent_AuditTrail](../reference/api/TsgcHTMLComponent_AuditTrail.md) | sgcHTML_Component_ActivityFeed |
| [TsgcHTMLComponent_JobProgress](../reference/api/TsgcHTMLComponent_JobProgress.md) | sgcHTML_Component_JobProgress |
| [TsgcHTMLComponent_LogViewer](../reference/api/TsgcHTMLComponent_LogViewer.md) | sgcHTML_Component_LogViewer |
| [TsgcHTMLComponent_PDFViewer](../reference/api/TsgcHTMLComponent_PDFViewer.md) | sgcHTML_Component_PDFViewer |

