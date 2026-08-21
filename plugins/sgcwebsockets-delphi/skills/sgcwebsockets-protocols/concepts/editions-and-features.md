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
| [TsgcWSPClient_Lightstreamer](../reference/api/TsgcWSPClient_Lightstreamer.md) | sgcWebSocket_Protocols |

## Professional

Available in Professional and higher.

| Component | unit |
| --- | --- |
| [TsgcWSPServer_broker](../reference/api/TsgcWSPServer_broker.md) | sgcWebSocket_Protocols |
| [TsgcWSPClient_broker](../reference/api/TsgcWSPClient_broker.md) | sgcWebSocket_Protocols |
| [TsgcWSPServer_sgc](../reference/api/TsgcWSPServer_sgc.md) | sgcWebSocket_Protocols |
| [TsgcWSPClient_sgc](../reference/api/TsgcWSPClient_sgc.md) | sgcWebSocket_Protocols |
| [TsgcWSPServer_Dataset](../reference/api/TsgcWSPServer_Dataset.md) | sgcWebSocket_Protocols |
| [TsgcWSPClient_Dataset](../reference/api/TsgcWSPClient_Dataset.md) | sgcWebSocket_Protocols |
| [TsgcWSPServer_Files](../reference/api/TsgcWSPServer_Files.md) | sgcWebSocket_Protocols |
| [TsgcWSPClient_Files](../reference/api/TsgcWSPClient_Files.md) | sgcWebSocket_Protocols |
| [TsgcWSPServer_Presence](../reference/api/TsgcWSPServer_Presence.md) | sgcWebSocket_Protocols |
| [TsgcWSPClient_Presence](../reference/api/TsgcWSPClient_Presence.md) | sgcWebSocket_Protocols |
| [TsgcWSPServer_WAMP](../reference/api/TsgcWSPServer_WAMP.md) | sgcWebSocket_Protocols |
| [TsgcWSPClient_WAMP](../reference/api/TsgcWSPClient_WAMP.md) | sgcWebSocket_Protocols |

## Enterprise

Available in Enterprise and higher.

| Component | unit |
| --- | --- |
| [TsgcWSPServer_E2EE](../reference/api/TsgcWSPServer_E2EE.md) | sgcWebSocket_Protocols |
| [TsgcWSPClient_E2EE](../reference/api/TsgcWSPClient_E2EE.md) | sgcWebSocket_Protocols |

## All-Access

Available only in the All-Access edition.

_No components at this edition in the current build._

