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
| [TsgcHTMLComponent_StatCard](../reference/api/TsgcHTMLComponent_StatCard.md) | sgcHTML_Component_StatCard |
| [TsgcHTMLComponent_Chart](../reference/api/TsgcHTMLComponent_Chart.md) | sgcHTML_Component_Chart |
| [TsgcHTMLComponent_Gauge](../reference/api/TsgcHTMLComponent_Gauge.md) | sgcHTML_Component_Gauge |
| [TsgcHTMLComponent_ProgressBar](../reference/api/TsgcHTMLComponent_ProgressBar.md) | sgcHTML_Component_ProgressBar |
| [TsgcHTMLComponent_QRCode](../reference/api/TsgcHTMLComponent_QRCode.md) | sgcHTML_Component_QRCode |
| [TsgcHTMLComponent_Barcode](../reference/api/TsgcHTMLComponent_Barcode.md) | sgcHTML_Component_Barcode |
| [TsgcHTMLComponent_Sparkline](../reference/api/TsgcHTMLComponent_Sparkline.md) | sgcHTML_Component_Sparkline |
| [TsgcHTMLComponent_Heatmap](../reference/api/TsgcHTMLComponent_Heatmap.md) | sgcHTML_Component_Heatmap |
| [TsgcHTMLComponent_TreeMap](../reference/api/TsgcHTMLComponent_TreeMap.md) | sgcHTML_Component_TreeMap |
| [TsgcHTMLComponent_CandlestickChart](../reference/api/TsgcHTMLComponent_CandlestickChart.md) | sgcHTML_Component_CandlestickChart |

