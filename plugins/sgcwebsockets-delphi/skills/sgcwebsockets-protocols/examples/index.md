# Examples Catalog

Every shipped sgcWebSockets demo, grouped by category. Each entry lists the components it uses (linked to their API page) and the demo `dir` (under `delphi\Demos`).

Total demos: 10

## WebSocket Quick Start

### Real Time Monitor

Server-side monitoring dashboard that pushes simulated CPU, memory, and network metrics to browser clients via the sgc pub/sub protocol

Components: TsgcWebSocketServer, [TsgcWSPServer_sgc](../reference/api/TsgcWSPServer_sgc.md)

Demo: `01.WebSocket_Quick_Start/03.Real_Time_Monitor`

## WebSocket Protocols

### SGC Generic PubSub Protocol

Client/Server demo showcasing the sgc proprietary protocol with publish/subscribe, RPC, notifications, QoS, and transactions

Components: [TsgcWSPClient_sgc](../reference/api/TsgcWSPClient_sgc.md), [TsgcWSPServer_sgc](../reference/api/TsgcWSPServer_sgc.md), TsgcWebSocketClient, TsgcWebSocketHTTPServer

Demo: `02.WebSocket_Protocols/01.SGC_Generic_PubSub_Protocol`

### Send & Receive Files Protocol

Bidirectional file transfer between client and server with progress tracking, QoS, and broadcast support

Components: [TsgcWSPClient_Files](../reference/api/TsgcWSPClient_Files.md), [TsgcWSPServer_Files](../reference/api/TsgcWSPServer_Files.md), TsgcWebSocketClient, TsgcWebSocketServer

Demo: `02.WebSocket_Protocols/02.Send_Receive_Files_Protocol`

### Presence Protocol

Real-time member presence tracking with channels, invitations, and publish/subscribe messaging

Components: [TsgcWSPClient_Presence](../reference/api/TsgcWSPClient_Presence.md), [TsgcWSPServer_Presence](../reference/api/TsgcWSPServer_Presence.md), TsgcWebSocketClient, TsgcWebSocketHTTPServer

Demo: `02.WebSocket_Protocols/03.Presence_Protocol`

### WAMP Protocol

WebSocket Application Messaging Protocol with PubSub, RPC, progressive calls, and URI prefixes

Components: [TsgcWSPClient_WAMP](../reference/api/TsgcWSPClient_WAMP.md), [TsgcWSPServer_WAMP](../reference/api/TsgcWSPServer_WAMP.md), TsgcWebSocketClient, TsgcWebSocketHTTPServer

Demo: `02.WebSocket_Protocols/04.WAMP_Protocol`

### DataSet Quotes Protocol

Real-time stock quotes synchronization between server and clients using the DataSet protocol

Components: [TsgcWSPClient_Dataset](../reference/api/TsgcWSPClient_Dataset.md), [TsgcWSPServer_Dataset](../reference/api/TsgcWSPServer_Dataset.md), TsgcWebSocketClient, TsgcWebSocketServer

Demo: `02.WebSocket_Protocols/05.DataSet_Quotes_Protocol`

### DataSet Tickets Protocol

Full ticketing CRUD application with bidirectional dataset synchronization, authentication, and browser support

Components: [TsgcWSPClient_Dataset](../reference/api/TsgcWSPClient_Dataset.md), [TsgcWSPServer_Dataset](../reference/api/TsgcWSPServer_Dataset.md), TsgcWebSocketClient, TsgcWebSocketHTTPServer

Demo: `02.WebSocket_Protocols/06.Dataset_Tickets_Protocol`

### E2EE (End-to-End Encryption)

Encrypted direct messaging and group chat with public key exchange, delivery acknowledgments, and user/group management

Components: [TsgcWSPClient_E2EE](../reference/api/TsgcWSPClient_E2EE.md), [TsgcWSPServer_E2EE](../reference/api/TsgcWSPServer_E2EE.md), TsgcWebSocketClient, TsgcWebSocketHTTPServer

Demo: `02.WebSocket_Protocols/12.E2EE`

## WebSocket Other Samples

### SQLite Dataset Synchronization

Real-time dataset synchronization between server and client applications over WebSockets using FireDAC and SQLite

Components: TsgcWebSocketServer, TsgcWebSocketClient, [TsgcWSPServer_Dataset](../reference/api/TsgcWSPServer_Dataset.md), [TsgcWSPClient_Dataset](../reference/api/TsgcWSPClient_Dataset.md)

Demo: `04.WebSocket_Other_Samples/02.SQLLite`

### DevExtreme Grid

Real-time stock quotes grid using DevExtreme and the sgcWebSockets Dataset protocol with live data updates every 250ms

Components: TsgcWebSocketServer, [TsgcWSPServer_Dataset](../reference/api/TsgcWSPServer_Dataset.md)

Demo: `04.WebSocket_Other_Samples/07.DevExtreme_Grid`

