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
| [TsgcSTUNClient](../reference/api/TsgcSTUNClient.md) | sgcP2P |

## Professional

Available in Professional and higher.

| Component | unit |
| --- | --- |
| [TsgcSTUNServer](../reference/api/TsgcSTUNServer.md) | sgcP2P |
| [TsgcWSPServer_WebRTC](../reference/api/TsgcWSPServer_WebRTC.md) | sgcWebSocket_Protocols |

## Enterprise

Available in Enterprise and higher.

| Component | unit |
| --- | --- |
| [TsgcTURNClient](../reference/api/TsgcTURNClient.md) | sgcP2P |
| [TsgcTURNServer](../reference/api/TsgcTURNServer.md) | sgcP2P |
| [TsgcICEClient](../reference/api/TsgcICEClient.md) | sgcP2P |
| [TsgcRTCPeerConnection](../reference/api/TsgcRTCPeerConnection.md) | sgcP2P |
| [TsgcWSPServer_RTCPeerConnection](../reference/api/TsgcWSPServer_RTCPeerConnection.md) | sgcWebSocket_Protocols |

## All-Access

Available only in the All-Access edition.

_No components at this edition in the current build._

