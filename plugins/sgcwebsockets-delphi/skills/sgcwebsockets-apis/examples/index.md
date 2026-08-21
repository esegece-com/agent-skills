# Examples Catalog

Every shipped sgcWebSockets demo, grouped by category. Each entry lists the components it uses (linked to their API page) and the demo `dir` (under `delphi\Demos`).

Total demos: 12

## WebSocket Quick Start

### WebSocket Clients APIs

Multi-protocol WebSocket client showcasing MQTT, STOMP, SignalR, SignalR Core, Socket.IO, Pusher, Discord, and AWS AppSync integrations

Components: TsgcWebSocketClient, TsgcWSPClient_MQTT, TsgcWSPClient_STOMP_RabbitMQ, [TsgcWSAPI_SignalR](../reference/api/TsgcWSAPI_SignalR.md), [TsgcWSAPI_SignalRCore](../reference/api/TsgcWSAPI_SignalRCore.md), [TsgcWSAPI_SocketIO](../reference/api/TsgcWSAPI_SocketIO.md), [TsgcWSAPI_Pusher](../reference/api/TsgcWSAPI_Pusher.md), [TsgcWSAPI_Discord](../reference/api/TsgcWSAPI_Discord.md)

Demo: `01.WebSocket_Quick_Start/02.WebSocket_Clients_APIs`

## WebSocket Protocols

### SignalR Server and Client

Delphi SignalR client connecting to a C# SignalR server with hub messaging and group membership

Components: [TsgcWSAPI_SignalR](../reference/api/TsgcWSAPI_SignalR.md), TsgcWebSocketClient

Demo: `02.WebSocket_Protocols/07.SignalR_Server_and_Client`

## AI

### OpenAI RealTime API

Live audio transcription using the OpenAI RealTime WebSocket API with microphone input and streaming results

Components: [TsgcWSAPI_OpenAI](../reference/api/TsgcWSAPI_OpenAI.md), TsgcWebSocketClient, TsgcAudioRecorderWave

Demo: `15.AI/01.QuickStart/06.RealTime`

## HTTP Protocol

### Google Pub/Sub

Google Cloud Pub/Sub API client with OAuth2 and Service Account (JWT) authentication, supporting topic and subscription management, message publishing, and pull delivery.

Components: [TsgcHTTPGoogleCloud_PubSub_Client](../reference/api/TsgcHTTPGoogleCloud_PubSub_Client.md)

Demo: `20.HTTP_Protocol/03.Google/01.Google_PubSub`

### Google Calendar

Full-featured Google Calendar API client with calendar and event management, ACL control, freebusy queries, sync tokens, and both OAuth2 and Service Account authentication.

Components: [TsgcHTTPGoogleCloud_Calendar_Client](../reference/api/TsgcHTTPGoogleCloud_Calendar_Client.md)

Demo: `20.HTTP_Protocol/03.Google/02.Google_Calendar`

### Google FCM

Google Firebase Cloud Messaging (FCM) client for sending push notifications via the FCM HTTP v1 API with OAuth2 or Service Account authentication.

Components: [TsgcHTTPGoogleCloud_FCM_Client](../reference/api/TsgcHTTPGoogleCloud_FCM_Client.md)

Demo: `20.HTTP_Protocol/03.Google/03.Google_FCM`

### Amazon SQS

Amazon Simple Queue Service (SQS) client demonstrating queue management, message sending/receiving, and attribute configuration using AWS Signature V4 authentication.

Components: [TsgcHTTPAWS_SQS_Client](../reference/api/TsgcHTTPAWS_SQS_Client.md)

Demo: `20.HTTP_Protocol/04.AWS/01.Amazon_SQS`

### WebPush Notifications

Web Push notification server using VAPID authentication, supporting browser subscription management and broadcast notifications to Chrome, Edge, Firefox, and Safari.

Components: [TsgcWSAPIServer_WebPush](../reference/api/TsgcWSAPIServer_WebPush.md), TsgcWebSocketHTTPServer

Demo: `20.HTTP_Protocol/11.WebPush_Notifications`

## GRPC

### Google Cloud Pub/Sub gRPC

Publish and subscribe to messages on Google Cloud Pub/Sub using the native gRPC API with protobuf serialization

Components: TsgcGRPCClient, [TsgcHTTPGoogleCloud_PubSub_Client](../reference/api/TsgcHTTPGoogleCloud_PubSub_Client.md)

Demo: `21.GRPC/10.PubSub`

## Other

### Telegram Client

A full-featured Telegram desktop client using TDLib, supporting user and bot login, chat management, messaging, file sharing, and proxy configuration

Components: [TsgcTDLib_Telegram](../reference/api/TsgcTDLib_Telegram.md)

Demo: `50.Other/01.Telegram_Client`

### RCON Client

Remote Console (RCON) client for sending commands to game servers like Minecraft, Rust, and other Source Engine games

Components: [TsgcLib_RCON](../reference/api/TsgcLib_RCON.md)

Demo: `50.Other/02.RCON`

### WhatsApp Cloud API Client

A WhatsApp Business Cloud API client and webhook server for sending/receiving messages including text, images, documents, contacts, locations, interactive lists, and buttons

Components: [TsgcWhatsApp_Client](../reference/api/TsgcWhatsApp_Client.md)

Demo: `50.Other/05.WhatsApp`

