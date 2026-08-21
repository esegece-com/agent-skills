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
| [TsgcHTMLComponent_NavBar](../reference/api/TsgcHTMLComponent_NavBar.md) | sgcHTML_Component_NavBar |
| [TsgcHTMLComponent_Sidebar](../reference/api/TsgcHTMLComponent_Sidebar.md) | sgcHTML_Component_Sidebar |
| [TsgcHTMLComponent_Pagination](../reference/api/TsgcHTMLComponent_Pagination.md) | sgcHTML_Component_Pagination |
| [TsgcHTMLComponent_Tabs](../reference/api/TsgcHTMLComponent_Tabs.md) | sgcHTML_Component_Tabs |
| [TsgcHTMLComponent_Breadcrumb](../reference/api/TsgcHTMLComponent_Breadcrumb.md) | sgcHTML_Component_Breadcrumb |
| [TsgcHTMLComponent_Accordion](../reference/api/TsgcHTMLComponent_Accordion.md) | sgcHTML_Component_Accordion |
| [TsgcHTMLComponent_Offcanvas](../reference/api/TsgcHTMLComponent_Offcanvas.md) | sgcHTML_Component_Offcanvas |
| [TsgcHTMLComponent_Dropdown](../reference/api/TsgcHTMLComponent_Dropdown.md) | sgcHTML_Component_Dropdown |
| [TsgcHTMLComponent_ButtonGroup](../reference/api/TsgcHTMLComponent_ButtonGroup.md) | sgcHTML_Component_ButtonGroup |
| [TsgcHTMLComponent_Stepper](../reference/api/TsgcHTMLComponent_Stepper.md) | sgcHTML_Component_Stepper |
| [TsgcHTMLComponent_Toolbar](../reference/api/TsgcHTMLComponent_Toolbar.md) | sgcHTML_Component_Toolbar |
| [TsgcHTMLComponent_Panel](../reference/api/TsgcHTMLComponent_Panel.md) | sgcHTML_Component_Panel |
| [TsgcHTMLComponent_ListGroup](../reference/api/TsgcHTMLComponent_ListGroup.md) | sgcHTML_Component_ListGroup |
| [TsgcHTMLComponent_ContextMenu](../reference/api/TsgcHTMLComponent_ContextMenu.md) | sgcHTML_Component_ContextMenu |
| [TsgcHTMLComponent_Splitter](../reference/api/TsgcHTMLComponent_Splitter.md) | sgcHTML_Component_Splitter |

