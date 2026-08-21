# Examples Catalog

Every shipped sgcWebSockets demo, grouped by category. Each entry lists the components it uses (linked to their API page) and the demo `dir` (under `delphi\Demos`).

Total demos: 7

## WebSocket Quick Start

### WebSocket Clients APIs

Multi-protocol WebSocket client showcasing MQTT, STOMP, SignalR, SignalR Core, Socket.IO, Pusher, Discord, and AWS AppSync integrations

Components: TsgcWebSocketClient, [TsgcWSPClient_MQTT](../reference/api/TsgcWSPClient_MQTT.md), [TsgcWSPClient_STOMP_RabbitMQ](../reference/api/TsgcWSPClient_STOMP_RabbitMQ.md), TsgcWSAPI_SignalR, TsgcWSAPI_SignalRCore, TsgcWSAPI_SocketIO, TsgcWSAPI_Pusher, TsgcWSAPI_Discord

Demo: `01.WebSocket_Quick_Start/02.WebSocket_Clients_APIs`

## WebSocket Protocols

### MQTT Client

MQTT 3.1.1 client over WebSocket with subscribe, publish, QoS levels, retain, and ping support

Components: [TsgcWSPClient_MQTT](../reference/api/TsgcWSPClient_MQTT.md), TsgcWebSocketClient

Demo: `02.WebSocket_Protocols/08.MQTT_Client`

### AMQP 0.9.1 Client

Full-featured AMQP 0.9.1 client with channels, exchanges, queues, publishing, consuming, QoS, and transactions

Components: [TsgcWSPClient_AMQP](../reference/api/TsgcWSPClient_AMQP.md), TsgcWebSocketClient, TsgcTCPClient

Demo: `02.WebSocket_Protocols/10.AMQP_Client`

### AMQP 1.0 Client

AMQP 1.0 client with sessions, sender/receiver links, Azure Service Bus CBS authentication, and message delivery states

Components: [TsgcWSPClient_AMQP1](../reference/api/TsgcWSPClient_AMQP1.md), TsgcWebSocketClient

Demo: `02.WebSocket_Protocols/11.AMQP1_Client`

### Kafka Client

Apache Kafka protocol client with producer, consumer, admin, and offset management using the native Kafka wire protocol

Components: [TsgcWSPClient_Kafka](../reference/api/TsgcWSPClient_Kafka.md), TsgcWebSocketClient

Demo: `02.WebSocket_Protocols/13.Kafka`

## WebSocket Other Samples

### FMX MQTT Client

Cross-platform FireMonkey MQTT client with subscribe, publish, and unsubscribe support using the MQTT 3.1.1 protocol

Components: TsgcWebSocketClient, [TsgcWSPClient_MQTT](../reference/api/TsgcWSPClient_MQTT.md)

Demo: `04.WebSocket_Other_Samples/06.FMX_MQTT_Client`

### MQTT Console

Console-based MQTT client that connects to a RabbitMQ broker via WebSocket transport, subscribes to a topic, and prints received messages

Components: TsgcWebSocketClient, [TsgcWSPClient_MQTT](../reference/api/TsgcWSPClient_MQTT.md)

Demo: `04.WebSocket_Other_Samples/09.MQTT_Console`

