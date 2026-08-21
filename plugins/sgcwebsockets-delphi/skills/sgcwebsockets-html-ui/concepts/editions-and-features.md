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
| [TsgcHTMLComponent_Spinner](../reference/api/TsgcHTMLComponent_Spinner.md) | sgcHTML_Component_Spinner |
| [TsgcHTMLComponent_Modal](../reference/api/TsgcHTMLComponent_Modal.md) | sgcHTML_Component_Modal |
| [TsgcHTMLComponent_Toast](../reference/api/TsgcHTMLComponent_Toast.md) | sgcHTML_Component_Toast |
| [TsgcHTMLComponent_Avatar](../reference/api/TsgcHTMLComponent_Avatar.md) | sgcHTML_Component_Avatar |
| [TsgcHTMLComponent_Popover](../reference/api/TsgcHTMLComponent_Popover.md) | sgcHTML_Component_Popover |
| [TsgcHTMLComponent_Placeholder](../reference/api/TsgcHTMLComponent_Placeholder.md) | sgcHTML_Component_Placeholder |
| [TsgcHTMLComponent_Image](../reference/api/TsgcHTMLComponent_Image.md) | sgcHTML_Component_Image |
| [TsgcHTMLComponent_Video](../reference/api/TsgcHTMLComponent_Video.md) | sgcHTML_Component_Video |
| [TsgcHTMLComponent_Carousel](../reference/api/TsgcHTMLComponent_Carousel.md) | sgcHTML_Component_Carousel |
| [TsgcHTMLComponent_Notification](../reference/api/TsgcHTMLComponent_Notification.md) | sgcHTML_Component_Notification |
| [TsgcHTMLComponent_Snackbar](../reference/api/TsgcHTMLComponent_Snackbar.md) | sgcHTML_Component_Snackbar |
| [TsgcHTMLComponent_Badge](../reference/api/TsgcHTMLComponent_Badge.md) | sgcHTML_Component_Badge |
| [TsgcHTMLComponent_Chip](../reference/api/TsgcHTMLComponent_Chip.md) | sgcHTML_Component_Badge |

