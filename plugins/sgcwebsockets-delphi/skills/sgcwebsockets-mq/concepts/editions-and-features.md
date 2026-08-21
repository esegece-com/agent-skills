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
| [TsgcWSPClient_MQTT](../reference/api/TsgcWSPClient_MQTT.md) | sgcWebSocket_Protocols |
| [TsgcWSPClient_STOMP](../reference/api/TsgcWSPClient_STOMP.md) | sgcWebSocket_Protocols |
| [TsgcWSPClient_STOMP_RabbitMQ](../reference/api/TsgcWSPClient_STOMP_RabbitMQ.md) | sgcWebSocket_Protocols |
| [TsgcWSPClient_STOMP_ActiveMQ](../reference/api/TsgcWSPClient_STOMP_ActiveMQ.md) | sgcWebSocket_Protocols |
| [TsgcWSPClient_WAMP2](../reference/api/TsgcWSPClient_WAMP2.md) | sgcWebSocket_Protocols |
| [TsgcWSPClient_AMQP](../reference/api/TsgcWSPClient_AMQP.md) | sgcWebSocket_Protocols |
| [TsgcWSPClient_AMQP1](../reference/api/TsgcWSPClient_AMQP1.md) | sgcWebSocket_Protocols |
| [TsgcWSPClient_Kafka](../reference/api/TsgcWSPClient_Kafka.md) | sgcWebSocket_Protocols |

## Professional

Available in Professional and higher.

_No components at this edition in the current build._

## Enterprise

Available in Enterprise and higher.

_No components at this edition in the current build._

## All-Access

Available only in the All-Access edition.

_No components at this edition in the current build._

