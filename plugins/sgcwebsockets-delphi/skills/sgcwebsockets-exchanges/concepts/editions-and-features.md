# Editions and Features

Components grouped by the minimum sgcWebSockets edition that includes them. Each edition is a superset of the ones above it: Standard < Professional < Enterprise < All-Access. A component listed under an edition is available in that edition and every higher one (All-Access components are the exception: they ship only in All-Access). Editions are derived from the library's `sgcVer.inc`.

## Indy dependency

sgcWebSockets is built on Indy, and which Indy it uses depends on the edition:

- **Standard** and **Professional** editions use the **standard Indy version that ships with Delphi**. Indy is included with Delphi and must be available in your IDE as usual.
- **Enterprise** and **All-Access** editions include and use **eSeGeCe's own custom Indy version**, bundled with the library and selected by the `SGC_CUSTOM_INDY` define. No separate Indy installation is needed for these editions.

This matters when resolving the `Id*` / `sgcId*` units in your `uses` clause and when troubleshooting Indy-related build issues: confirm which Indy your edition links against before changing Indy settings.

## Standard

Available in Standard and higher.

| Component | unit |
| --- | --- |
| [TsgcWSAPI_Bitfinex](../reference/api/TsgcWSAPI_Bitfinex.md) | sgcWebSocket_APIs |
| [TsgcWSAPI_Binance](../reference/api/TsgcWSAPI_Binance.md) | sgcWebSocket_APIs |
| [TsgcWSAPI_Binance_Futures](../reference/api/TsgcWSAPI_Binance_Futures.md) | sgcWebSocket_APIs |
| [TsgcWSAPI_Bitstamp](../reference/api/TsgcWSAPI_Bitstamp.md) | sgcWebSocket_APIs |
| [TsgcWSAPI_Huobi](../reference/api/TsgcWSAPI_Huobi.md) | sgcWebSocket_APIs |
| [TsgcWSAPI_Cex](../reference/api/TsgcWSAPI_Cex.md) | sgcWebSocket_APIs |
| [TsgcWSAPI_CexPlus](../reference/api/TsgcWSAPI_CexPlus.md) | sgcWebSocket_APIs |
| [TsgcWSAPI_Bitmex](../reference/api/TsgcWSAPI_Bitmex.md) | sgcWebSocket_APIs |
| [TsgcWSAPI_Kraken](../reference/api/TsgcWSAPI_Kraken.md) | sgcWebSocket_APIs |
| [TsgcWSAPI_Kraken_V2](../reference/api/TsgcWSAPI_Kraken_V2.md) | sgcWebSocket_APIs |
| [TsgcWSAPI_Kraken_Futures](../reference/api/TsgcWSAPI_Kraken_Futures.md) | sgcWebSocket_APIs |
| [TsgcWSAPI_Coinbase](../reference/api/TsgcWSAPI_Coinbase.md) | sgcWebSocket_APIs |
| [TsgcWSAPI_ThreeCommas](../reference/api/TsgcWSAPI_ThreeCommas.md) | sgcWebSocket_APIs |
| [TsgcWSAPI_Kucoin](../reference/api/TsgcWSAPI_Kucoin.md) | sgcWebSocket_APIs |
| [TsgcWSAPI_Kucoin_Futures](../reference/api/TsgcWSAPI_Kucoin_Futures.md) | sgcWebSocket_APIs |
| [TsgcWSAPI_OKX](../reference/api/TsgcWSAPI_OKX.md) | sgcWebSocket_APIs |
| [TsgcWSAPI_XTB](../reference/api/TsgcWSAPI_XTB.md) | sgcWebSocket_APIs |
| [TsgcWSAPI_Bybit](../reference/api/TsgcWSAPI_Bybit.md) | sgcWebSocket_APIs |
| [TsgcWSAPI_MEXC](../reference/api/TsgcWSAPI_MEXC.md) | sgcWebSocket_APIs |
| [TsgcWSAPI_MEXC_Futures](../reference/api/TsgcWSAPI_MEXC_Futures.md) | sgcWebSocket_APIs |
| [TsgcWSAPI_Bitget](../reference/api/TsgcWSAPI_Bitget.md) | sgcWebSocket_APIs |
| [TsgcWSAPI_GateIO](../reference/api/TsgcWSAPI_GateIO.md) | sgcWebSocket_APIs |
| [TsgcWSAPI_Deribit](../reference/api/TsgcWSAPI_Deribit.md) | sgcWebSocket_APIs |
| [TsgcWSAPI_CryptoCom](../reference/api/TsgcWSAPI_CryptoCom.md) | sgcWebSocket_APIs |
| [TsgcWSAPI_HTX](../reference/api/TsgcWSAPI_HTX.md) | sgcWebSocket_APIs |
| [TsgcWSAPI_Forex](../reference/api/TsgcWSAPI_Forex.md) | sgcWebSocket_APIs |

## Professional

Available in Professional and higher.

| Component | unit |
| --- | --- |
| [TsgcHTTP_Cryptohopper](../reference/api/TsgcHTTP_Cryptohopper.md) | sgcLibs |

## Enterprise

Available in Enterprise and higher.

_No components at this edition in the current build._

## All-Access

Available only in the All-Access edition.

_No components at this edition in the current build._

