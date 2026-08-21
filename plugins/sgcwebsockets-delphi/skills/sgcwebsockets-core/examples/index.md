# Examples Catalog

Every shipped sgcWebSockets demo, grouped by category. Each entry lists the components it uses (linked to their API page) and the demo `dir` (under `delphi\Demos`).

Total demos: 64

## WebSocket Quick Start

### Server and Client Chat

A complete WebSocket chat application with server and client, featuring SSL/TLS, authentication, compression, and browser integration

Components: [TsgcWebSocketHTTPServer](../reference/api/TsgcWebSocketHTTPServer.md), [TsgcWebSocketClient](../reference/api/TsgcWebSocketClient.md)

Demo: `01.WebSocket_Quick_Start/01.Server_and_Client_Chat`

### WebSocket Clients APIs

Multi-protocol WebSocket client showcasing MQTT, STOMP, SignalR, SignalR Core, Socket.IO, Pusher, Discord, and AWS AppSync integrations

Components: [TsgcWebSocketClient](../reference/api/TsgcWebSocketClient.md), TsgcWSPClient_MQTT, TsgcWSPClient_STOMP_RabbitMQ, TsgcWSAPI_SignalR, TsgcWSAPI_SignalRCore, TsgcWSAPI_SocketIO, TsgcWSAPI_Pusher, TsgcWSAPI_Discord

Demo: `01.WebSocket_Quick_Start/02.WebSocket_Clients_APIs`

### Real Time Monitor

Server-side monitoring dashboard that pushes simulated CPU, memory, and network metrics to browser clients via the sgc pub/sub protocol

Components: [TsgcWebSocketServer](../reference/api/TsgcWebSocketServer.md), TsgcWSPServer_sgc

Demo: `01.WebSocket_Quick_Start/03.Real_Time_Monitor`

### WebSocket Streams

Binary stream broadcasting demo where the server sends random bitmap images to all connected clients in real time

Components: [TsgcWebSocketHTTPServer](../reference/api/TsgcWebSocketHTTPServer.md), [TsgcWebSocketClient](../reference/api/TsgcWebSocketClient.md)

Demo: `01.WebSocket_Quick_Start/04.WebSocket_Streams`

### Upload File

WebSocket server that receives file uploads from browser clients using fragmented binary messages

Components: [TsgcWebSocketServer](../reference/api/TsgcWebSocketServer.md)

Demo: `01.WebSocket_Quick_Start/05.Upload_File`

### Authentication

WebSocket server demonstrating URL-based authentication with username/password validation

Components: [TsgcWebSocketServer](../reference/api/TsgcWebSocketServer.md)

Demo: `01.WebSocket_Quick_Start/06.Authentication`

### Firemonkey Server and Client

Cross-platform WebSocket chat using FireMonkey (FMX) framework, supporting Windows and Android deployment

Components: [TsgcWebSocketHTTPServer](../reference/api/TsgcWebSocketHTTPServer.md), [TsgcWebSocketClient](../reference/api/TsgcWebSocketClient.md)

Demo: `01.WebSocket_Quick_Start/07.Firemonkey_Server_and_Client`

### Client Test

WebSocket client for testing connections to various public and private WebSocket servers with TLS support

Components: [TsgcWebSocketClient](../reference/api/TsgcWebSocketClient.md)

Demo: `01.WebSocket_Quick_Start/08.Client_Test`

### C++Builder Server and Client

Chat server and client written in C++Builder, demonstrating sgcWebSockets usage from C++ with SSL, authentication, compression, and HTTP/2

Components: [TsgcWebSocketHTTPServer](../reference/api/TsgcWebSocketHTTPServer.md), [TsgcWebSocketClient](../reference/api/TsgcWebSocketClient.md)

Demo: `01.WebSocket_Quick_Start/09.CBuilder_Server_and_Client`

### Library Application

Demonstrates packaging sgcWebSockets server and client into a shared DLL, consumed by separate server and client applications

Components: [TsgcWebSocketServer](../reference/api/TsgcWebSocketServer.md), [TsgcWebSocketClient](../reference/api/TsgcWebSocketClient.md)

Demo: `01.WebSocket_Quick_Start/10.Library_Application`

### Simple Game

Multiplayer game room system using WebSocket subscriptions for room-based messaging between two players

Components: [TsgcWebSocketServer](../reference/api/TsgcWebSocketServer.md), [TsgcWebSocketClient](../reference/api/TsgcWebSocketClient.md)

Demo: `01.WebSocket_Quick_Start/11.Simple_Game`

### Groups

Server-side group management with hierarchical group names and wildcard broadcasting to group members

Components: [TsgcWebSocketHTTPServer](../reference/api/TsgcWebSocketHTTPServer.md), [TsgcWebSocketClient](../reference/api/TsgcWebSocketClient.md)

Demo: `01.WebSocket_Quick_Start/12.Groups`

### Groups Users

Groups with user authentication, custom user data objects, and department-based group assignment

Components: [TsgcWebSocketHTTPServer](../reference/api/TsgcWebSocketHTTPServer.md), [TsgcWebSocketClient](../reference/api/TsgcWebSocketClient.md)

Demo: `01.WebSocket_Quick_Start/14.Groups_Users`

## WebSocket Protocols

### SGC Generic PubSub Protocol

Client/Server demo showcasing the sgc proprietary protocol with publish/subscribe, RPC, notifications, QoS, and transactions

Components: TsgcWSPClient_sgc, TsgcWSPServer_sgc, [TsgcWebSocketClient](../reference/api/TsgcWebSocketClient.md), [TsgcWebSocketHTTPServer](../reference/api/TsgcWebSocketHTTPServer.md)

Demo: `02.WebSocket_Protocols/01.SGC_Generic_PubSub_Protocol`

### Send & Receive Files Protocol

Bidirectional file transfer between client and server with progress tracking, QoS, and broadcast support

Components: TsgcWSPClient_Files, TsgcWSPServer_Files, [TsgcWebSocketClient](../reference/api/TsgcWebSocketClient.md), [TsgcWebSocketServer](../reference/api/TsgcWebSocketServer.md)

Demo: `02.WebSocket_Protocols/02.Send_Receive_Files_Protocol`

### Presence Protocol

Real-time member presence tracking with channels, invitations, and publish/subscribe messaging

Components: TsgcWSPClient_Presence, TsgcWSPServer_Presence, [TsgcWebSocketClient](../reference/api/TsgcWebSocketClient.md), [TsgcWebSocketHTTPServer](../reference/api/TsgcWebSocketHTTPServer.md)

Demo: `02.WebSocket_Protocols/03.Presence_Protocol`

### WAMP Protocol

WebSocket Application Messaging Protocol with PubSub, RPC, progressive calls, and URI prefixes

Components: TsgcWSPClient_WAMP, TsgcWSPServer_WAMP, [TsgcWebSocketClient](../reference/api/TsgcWebSocketClient.md), [TsgcWebSocketHTTPServer](../reference/api/TsgcWebSocketHTTPServer.md)

Demo: `02.WebSocket_Protocols/04.WAMP_Protocol`

### DataSet Quotes Protocol

Real-time stock quotes synchronization between server and clients using the DataSet protocol

Components: TsgcWSPClient_Dataset, TsgcWSPServer_Dataset, [TsgcWebSocketClient](../reference/api/TsgcWebSocketClient.md), [TsgcWebSocketServer](../reference/api/TsgcWebSocketServer.md)

Demo: `02.WebSocket_Protocols/05.DataSet_Quotes_Protocol`

### DataSet Tickets Protocol

Full ticketing CRUD application with bidirectional dataset synchronization, authentication, and browser support

Components: TsgcWSPClient_Dataset, TsgcWSPServer_Dataset, [TsgcWebSocketClient](../reference/api/TsgcWebSocketClient.md), [TsgcWebSocketHTTPServer](../reference/api/TsgcWebSocketHTTPServer.md)

Demo: `02.WebSocket_Protocols/06.Dataset_Tickets_Protocol`

### SignalR Server and Client

Delphi SignalR client connecting to a C# SignalR server with hub messaging and group membership

Components: TsgcWSAPI_SignalR, [TsgcWebSocketClient](../reference/api/TsgcWebSocketClient.md)

Demo: `02.WebSocket_Protocols/07.SignalR_Server_and_Client`

### MQTT Client

MQTT 3.1.1 client over WebSocket with subscribe, publish, QoS levels, retain, and ping support

Components: TsgcWSPClient_MQTT, [TsgcWebSocketClient](../reference/api/TsgcWebSocketClient.md)

Demo: `02.WebSocket_Protocols/08.MQTT_Client`

### Binance Trade Futures

Binance COIN-M Futures trading demo with REST API orders and WebSocket ticker streaming

Components: TsgcWSAPI_Binance_Futures, [TsgcWebSocketClient](../reference/api/TsgcWebSocketClient.md)

Demo: `02.WebSocket_Protocols/09.Binance_Trade_Futures`

### AMQP 0.9.1 Client

Full-featured AMQP 0.9.1 client with channels, exchanges, queues, publishing, consuming, QoS, and transactions

Components: TsgcWSPClient_AMQP, [TsgcWebSocketClient](../reference/api/TsgcWebSocketClient.md), TsgcTCPClient

Demo: `02.WebSocket_Protocols/10.AMQP_Client`

### AMQP 1.0 Client

AMQP 1.0 client with sessions, sender/receiver links, Azure Service Bus CBS authentication, and message delivery states

Components: TsgcWSPClient_AMQP1, [TsgcWebSocketClient](../reference/api/TsgcWebSocketClient.md)

Demo: `02.WebSocket_Protocols/11.AMQP1_Client`

### E2EE (End-to-End Encryption)

Encrypted direct messaging and group chat with public key exchange, delivery acknowledgments, and user/group management

Components: TsgcWSPClient_E2EE, TsgcWSPServer_E2EE, [TsgcWebSocketClient](../reference/api/TsgcWebSocketClient.md), [TsgcWebSocketHTTPServer](../reference/api/TsgcWebSocketHTTPServer.md)

Demo: `02.WebSocket_Protocols/12.E2EE`

### Kafka Client

Apache Kafka protocol client with producer, consumer, admin, and offset management using the native Kafka wire protocol

Components: TsgcWSPClient_Kafka, [TsgcWebSocketClient](../reference/api/TsgcWebSocketClient.md)

Demo: `02.WebSocket_Protocols/13.Kafka`

## WebSocket High Performance Server

### HTTP.SYS WebSocket Server

High-performance WebSocket chat server using the Windows HTTP Server API (http.sys) kernel-mode driver

Components: [TsgcWebSocketServer_HTTPAPI](../reference/api/TsgcWebSocketServer_HTTPAPI.md)

Demo: `03.WebSocket_High_Performance_Server/01.HTTP_SYS_WebSocket_Server`

### Indy IOCP Server

High-performance WebSocket server using Indy with Windows I/O Completion Ports (IOCP) for scalable asynchronous I/O

Components: [TsgcWebSocketServer](../reference/api/TsgcWebSocketServer.md)

Demo: `03.WebSocket_High_Performance_Server/02.Indy_IOCP_Server`

### Indy EPOLL Server

Console-based WebSocket echo server using Indy with EPOLL I/O handler for high-performance Linux deployments

Components: [TsgcWebSocketHTTPServer](../reference/api/TsgcWebSocketHTTPServer.md)

Demo: `03.WebSocket_High_Performance_Server/03.Indy_EPOLL_Server`

### WebSocket Benchmark Suite

Comprehensive benchmarking tool for measuring WebSocket server throughput, latency, and connection scalability across Indy and HTTPAPI backends

Components: [TsgcWebSocketClient](../reference/api/TsgcWebSocketClient.md), TsgcWSHTTPServer, TsgcWSServer_HTTPAPI

Demo: `03.WebSocket_High_Performance_Server/04.Benchmark`

## WebSocket Other Samples

### KendoUI Grid

Real-time editable data grid using Telerik KendoUI with WebSocket-powered CRUD operations and live push updates

Components: [TsgcWebSocketHTTPServer](../reference/api/TsgcWebSocketHTTPServer.md), TsgcJSON

Demo: `04.WebSocket_Other_Samples/01.KendoUI_Grid`

### SQLite Dataset Synchronization

Real-time dataset synchronization between server and client applications over WebSockets using FireDAC and SQLite

Components: [TsgcWebSocketServer](../reference/api/TsgcWebSocketServer.md), [TsgcWebSocketClient](../reference/api/TsgcWebSocketClient.md), TsgcWSPServer_Dataset, TsgcWSPClient_Dataset

Demo: `04.WebSocket_Other_Samples/02.SQLLite`

### Load Balancer Server

WebSocket load balancer that distributes client connections across 3 backend servers with SSL/TLS, HTTP/2, and broadcast support

Components: [TsgcWebSocketLoadBalancerServer](../reference/api/TsgcWebSocketLoadBalancerServer.md), [TsgcWebSocketHTTPServer](../reference/api/TsgcWebSocketHTTPServer.md), [TsgcWebSocketClient](../reference/api/TsgcWebSocketClient.md)

Demo: `04.WebSocket_Other_Samples/03.LoadBalancer_Server`

### Server-Sent Events

WebSocket server with SSE fallback that broadcasts the current server time to all connected browser clients every 500ms

Components: [TsgcWebSocketHTTPServer](../reference/api/TsgcWebSocketHTTPServer.md)

Demo: `04.WebSocket_Other_Samples/04.ServerSentEvents`

### Proxy Server

WebSocket proxy server that bridges browser WebSocket connections to a backend TCP echo server

Components: [TsgcWebSocketProxyServer](../reference/api/TsgcWebSocketProxyServer.md), TIdECHOServer

Demo: `04.WebSocket_Other_Samples/05.Proxy_Server`

### FMX MQTT Client

Cross-platform FireMonkey MQTT client with subscribe, publish, and unsubscribe support using the MQTT 3.1.1 protocol

Components: [TsgcWebSocketClient](../reference/api/TsgcWebSocketClient.md), TsgcWSPClient_MQTT

Demo: `04.WebSocket_Other_Samples/06.FMX_MQTT_Client`

### DevExtreme Grid

Real-time stock quotes grid using DevExtreme and the sgcWebSockets Dataset protocol with live data updates every 250ms

Components: [TsgcWebSocketServer](../reference/api/TsgcWebSocketServer.md), TsgcWSPServer_Dataset

Demo: `04.WebSocket_Other_Samples/07.DevExtreme_Grid`

### Binance Console

Console application that streams real-time BNB/BTC ticker data from the Binance WebSocket API

Components: [TsgcWebSocketClient](../reference/api/TsgcWebSocketClient.md), TsgcWSAPI_Binance

Demo: `04.WebSocket_Other_Samples/08.Binance_Console`

### MQTT Console

Console-based MQTT client that connects to a RabbitMQ broker via WebSocket transport, subscribes to a topic, and prints received messages

Components: [TsgcWebSocketClient](../reference/api/TsgcWebSocketClient.md), TsgcWSPClient_MQTT

Demo: `04.WebSocket_Other_Samples/09.MQTT_Console`

### Stream Video

HTTP video streaming server that serves MP4 files to browser clients with support for range requests and progressive playback

Components: [TsgcWebSocketHTTPServer](../reference/api/TsgcWebSocketHTTPServer.md)

Demo: `04.WebSocket_Other_Samples/10.StreamVideo`

### Users

User-to-user messaging system with named user registration and targeted message delivery over WebSockets

Components: [TsgcWebSocketHTTPServer](../reference/api/TsgcWebSocketHTTPServer.md), [TsgcWebSocketClient](../reference/api/TsgcWebSocketClient.md), TsgcJSON, TsgcQueueCommon

Demo: `04.WebSocket_Other_Samples/11.Users`

### Forward HTTP

HTTP request forwarding (reverse proxy) that conditionally routes requests from a front-end server to a back-end server

Components: [TsgcWebSocketHTTPServer](../reference/api/TsgcWebSocketHTTPServer.md)

Demo: `04.WebSocket_Other_Samples/12.Forward_HTTP`

### Firewall Demo

Comprehensive WebSocket firewall with IP filtering, content inspection, GeoIP blocking, threat scoring, and custom rule engine

Components: [TsgcWebSocketHTTPServer](../reference/api/TsgcWebSocketHTTPServer.md), [TsgcWebSocketFirewall](../reference/api/TsgcWebSocketFirewall.md)

Demo: `04.WebSocket_Other_Samples/13.Firewall`

## AI

### OpenAI RealTime API

Live audio transcription using the OpenAI RealTime WebSocket API with microphone input and streaming results

Components: TsgcWSAPI_OpenAI, [TsgcWebSocketClient](../reference/api/TsgcWebSocketClient.md), TsgcAudioRecorderWave

Demo: `15.AI/01.QuickStart/06.RealTime`

### MCP Server

Model Context Protocol server exposing Tools, Prompts, and Resources over HTTP/SSE with authentication support

Components: TsgcWSAPIServer_MCP, [TsgcWebSocketHTTPServer](../reference/api/TsgcWebSocketHTTPServer.md)

Demo: `15.AI/03.MCP/01.MCP_Server`

## HTTP Protocol

### HTTP/2 Server and Client

A complete HTTP/2 server and client demonstrating request/response, performance comparison with HTTP/1.1, latency testing, and httpbin.org API integration.

Components: [TsgcWebSocketHTTPServer](../reference/api/TsgcWebSocketHTTPServer.md), TsgcHTTP2Client

Demo: `20.HTTP_Protocol/01.HTTP2_Server_And_Client`

### OAuth2 Authentication

OAuth2 client and server demonstrating authorization code flow, PKCE, client credentials, token refresh, and DPoP (RFC 9449) with multiple provider presets.

Components: TsgcHTTP_OAuth2_Client, TsgcHTTP_OAuth2_Server, [TsgcWebSocketHTTPServer](../reference/api/TsgcWebSocketHTTPServer.md)

Demo: `20.HTTP_Protocol/02.OAuth2_Authentication`

### JWT Authentication

JSON Web Token (JWT) server and client demonstrating token-based WebSocket authentication with configurable algorithms, issuer, expiration, and validity windows.

Components: TsgcHTTP_JWT_Server, TsgcHTTP_JWT_Client, [TsgcWebSocketHTTPServer](../reference/api/TsgcWebSocketHTTPServer.md), [TsgcWebSocketClient](../reference/api/TsgcWebSocketClient.md)

Demo: `20.HTTP_Protocol/05.JWT`

### HTTP Post Big File

HTTP server demonstrating large file upload via browser POST, using file-stream persistence to handle big uploads without exhausting memory.

Components: [TsgcWebSocketHTTPServer](../reference/api/TsgcWebSocketHTTPServer.md)

Demo: `20.HTTP_Protocol/06.HTTP_Post_Big_File`

### OAuth2 Server Provider

HTTP server acting as an OAuth2 resource server, integrating Azure AD as the identity provider to protect private endpoints with token-based access control.

Components: TsgcHTTP_OAuth2_Server_Provider, [TsgcWebSocketHTTPServer](../reference/api/TsgcWebSocketHTTPServer.md)

Demo: `20.HTTP_Protocol/08.OAuth2_ServerProvider`

### WebPush Notifications

Web Push notification server using VAPID authentication, supporting browser subscription management and broadcast notifications to Chrome, Edge, Firefox, and Safari.

Components: TsgcWSAPIServer_WebPush, [TsgcWebSocketHTTPServer](../reference/api/TsgcWebSocketHTTPServer.md)

Demo: `20.HTTP_Protocol/11.WebPush_Notifications`

### WebAuthn

WebAuthn/FIDO2 passwordless authentication server with passkey registration, authentication, and FIDO Metadata Service (MDS) integration.

Components: TsgcWSAPIServer_WebAuthn, [TsgcWebSocketHTTPServer](../reference/api/TsgcWebSocketHTTPServer.md)

Demo: `20.HTTP_Protocol/12.WebAuthn`

### HTTP/2 Large File Transfer

HTTP/2 server and client for transferring large files (1+ GB) with both synchronous and asynchronous download modes, progress tracking, and speed measurement.

Components: [TsgcWebSocketHTTPServer](../reference/api/TsgcWebSocketHTTPServer.md), TsgcHTTP2Client

Demo: `20.HTTP_Protocol/13.HTTP2_LargeFile_Transfer`

### OpenAPI Server (Spec-First)

OpenAPI 3.0 server loading a Petstore specification file, with automatic routing, request validation, Swagger UI, and CORS support.

Components: TsgcWSServer_API_OpenAPI, [TsgcWebSocketHTTPServer](../reference/api/TsgcWebSocketHTTPServer.md)

Demo: `20.HTTP_Protocol/15.OpenAPI_Server_SpecFirst`

### OpenAPI Server (Code-First)

Code-first OpenAPI server using Delphi RTTI attributes to define API contracts, automatically generating the OpenAPI 3.0 spec from annotated service classes.

Components: TsgcWSServer_API_OpenAPI, TsgcOpenAPICodeFirstScanner, [TsgcWebSocketHTTPServer](../reference/api/TsgcWebSocketHTTPServer.md)

Demo: `20.HTTP_Protocol/16.OpenAPI_Server_CodeFirst`

## Mobile

### Mobile WebSocket Client

A cross-platform FireMonkey WebSocket chat client for mobile devices (Android, iOS) and desktop

Components: [TsgcWebSocketClient](../reference/api/TsgcWebSocketClient.md)

Demo: `25.Mobile/01.Mobile Client`

### Android Notification Service

An Android background service that maintains a WebSocket connection and delivers incoming messages as local notifications

Components: [TsgcWebSocketClient](../reference/api/TsgcWebSocketClient.md), TNotificationCenter

Demo: `25.Mobile/02.Android_Service`

## WebRTC Protocol

### AppRTC Video Chat Server

WebSocket-based signaling server implementing the AppRTC protocol for browser-to-browser video chat

Components: [TsgcWebSocketHTTPServer](../reference/api/TsgcWebSocketHTTPServer.md), TsgcWSPServer_AppRTC

Demo: `30.WebRTC_Protocol/01.AppRTC`

### WebRTC Video Server

WebSocket signaling server with the WebRTC protocol for channel-based peer-to-peer video communication

Components: [TsgcWebSocketHTTPServer](../reference/api/TsgcWebSocketHTTPServer.md), TsgcWSPServer_WebRTC

Demo: `30.WebRTC_Protocol/03.WebRTC`

### RTCMultiConnection Server

Multi-party WebRTC server supporting video conferencing, screen sharing, video broadcasting, and audio conferencing via Socket.IO signaling

Components: [TsgcWebSocketHTTPServer](../reference/api/TsgcWebSocketHTTPServer.md), TsgcWSAPIServer_RTCMultiConnection

Demo: `30.WebRTC_Protocol/04.RTCMultiConnection`

## P2P

### ICE Client & Signaling Server

Interactive Connectivity Establishment (RFC 8445) - gather, exchange, and test ICE candidates to find the best P2P connection path

Components: TsgcICEClient, TsgcTURNClient, [TsgcWebSocketClient](../reference/api/TsgcWebSocketClient.md), [TsgcWebSocketServer](../reference/api/TsgcWebSocketServer.md)

Demo: `35.P2P/04.ICE`

### RTCPeerConnection

High-level P2P connection component with integrated WebSocket signaling, ICE negotiation, optional DTLS, and text messaging

Components: TsgcRTCPeerConnection, TsgcWSPServer_RTCPeerConnection, [TsgcWebSocketServer](../reference/api/TsgcWebSocketServer.md)

Demo: `35.P2P/05.RTCPeerConnection`

### WebRTC Conference Server

Signaling server with rooms, members, chat relay and SDP/ICE relay, plus an embedded STUN/TURN server for the multi-party WebRTC conference demo

Components: [TsgcWebSocketHTTPServer](../reference/api/TsgcWebSocketHTTPServer.md), TsgcTURNServer, TsgcJSON

Demo: `35.P2P/09.WebRTC_Conference/Server`

### WebRTC Conference Client

Multi-party WebRTC conference with no browser: rooms, group chat over data channels, file transfer, audio, camera video and screen sharing

Components: TsgcRTCPeerConnection, TsgcRTCDataChannel, TsgcRTCTrack, [TsgcWebSocketClient](../reference/api/TsgcWebSocketClient.md), TsgcScreenCapture_Win, TsgcWindowCapture_Win

Demo: `35.P2P/09.WebRTC_Conference/Client`

