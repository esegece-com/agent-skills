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
| [TsgcHTMLDesignSurface](../reference/api/TsgcHTMLDesignSurface.md) | sgcHTMLDesign_Surface |
| [TsgcHTMLDesignServer](../reference/api/TsgcHTMLDesignServer.md) | sgcHTMLDesign_Server_Indy |
| [TsgcHTMLPageBuilder](../reference/api/TsgcHTMLPageBuilder.md) | sgcHTML_Component |
| [TsgcHTMLThemeController](../reference/api/TsgcHTMLThemeController.md) | sgcHTML_Component |
| [TsgcHTMLEngine_Server](../reference/api/TsgcHTMLEngine_Server.md) | sgcHTML_Engine_Server |
| [TsgcHTMLDashboardLayout](../reference/api/TsgcHTMLDashboardLayout.md) | sgcHTML_Component_DashboardLayout |
| [TsgcHTMLThemeBuilder](../reference/api/TsgcHTMLThemeBuilder.md) | sgcHTML_ThemeBuilder |
| [TsgcHTMLComponent_Site](../reference/api/TsgcHTMLComponent_Site.md) | sgcHTML_Component_Site |
| [TsgcHTMX_Engine_Server](../reference/api/TsgcHTMX_Engine_Server.md) | sgcHTMX_Engine_Server |
| [TsgcHTMX_Fragment](../reference/api/TsgcHTMX_Fragment.md) | sgcHTMX_Fragment |
| [TsgcHTMX_Router](../reference/api/TsgcHTMX_Router.md) | sgcHTMX_Router |

