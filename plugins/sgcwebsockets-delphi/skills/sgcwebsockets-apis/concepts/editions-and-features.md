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
| [TsgcWSAPI_Discord](../reference/api/TsgcWSAPI_Discord.md) | sgcWebSocket_APIs |
| [TsgcLib_RCON](../reference/api/TsgcLib_RCON.md) | sgcLibs |
| [TsgcHTTPAWS_SQS_Client](../reference/api/TsgcHTTPAWS_SQS_Client.md) | sgcHTTP |
| [TsgcHTTPGoogleCloud_PubSub_Client](../reference/api/TsgcHTTPGoogleCloud_PubSub_Client.md) | sgcHTTP |
| [TsgcHTTPGoogleCloud_Calendar_Client](../reference/api/TsgcHTTPGoogleCloud_Calendar_Client.md) | sgcHTTP |
| [TsgcHTTPGoogleCloud_FCM_Client](../reference/api/TsgcHTTPGoogleCloud_FCM_Client.md) | sgcHTTP |
| [TsgcTDLib_Telegram](../reference/api/TsgcTDLib_Telegram.md) | sgcLibs |
| [TsgcWhatsApp_Client](../reference/api/TsgcWhatsApp_Client.md) | sgcLibs |
| [TsgcWSAPI_Pusher](../reference/api/TsgcWSAPI_Pusher.md) | sgcWebSocket_APIs |
| [TsgcWSAPI_SignalR](../reference/api/TsgcWSAPI_SignalR.md) | sgcWebSocket_APIs |
| [TsgcWSAPI_SignalRCore](../reference/api/TsgcWSAPI_SignalRCore.md) | sgcWebSocket_APIs |
| [TsgcWSAPI_SocketIO](../reference/api/TsgcWSAPI_SocketIO.md) | sgcWebSocket_APIs |
| [TsgcWSAPI_OpenAI](../reference/api/TsgcWSAPI_OpenAI.md) | sgcWebSocket_APIs |

## Professional

Available in Professional and higher.

_No components at this edition in the current build._

## Enterprise

Available in Enterprise and higher.

| Component | unit |
| --- | --- |
| [TsgcWSAPIServer_WebPush](../reference/api/TsgcWSAPIServer_WebPush.md) | sgcWebSocket_Server_APIs |
| [TsgcWebPush_Client](../reference/api/TsgcWebPush_Client.md) | sgcHTTP |

## All-Access

Available only in the All-Access edition.

_No components at this edition in the current build._

