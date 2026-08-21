# Examples Catalog

Every shipped sgcWebSockets demo, grouped by category. Each entry lists the components it uses (linked to their API page) and the demo `dir` (under `delphi\Demos`).

Total demos: 19

## WebSocket Protocols

### AMQP 0.9.1 Client

Full-featured AMQP 0.9.1 client with channels, exchanges, queues, publishing, consuming, QoS, and transactions

Components: TsgcWSPClient_AMQP, TsgcWebSocketClient, [TsgcTCPClient](../reference/api/TsgcTCPClient.md)

Demo: `02.WebSocket_Protocols/10.AMQP_Client`

## HTTP Protocol

### HTTP/2 Server and Client

A complete HTTP/2 server and client demonstrating request/response, performance comparison with HTTP/1.1, latency testing, and httpbin.org API integration.

Components: TsgcWebSocketHTTPServer, [TsgcHTTP2Client](../reference/api/TsgcHTTP2Client.md)

Demo: `20.HTTP_Protocol/01.HTTP2_Server_And_Client`

### Apple Push Notifications

Send Apple Push Notifications (APNs) via HTTP/2 using either certificate-based or token-based (JWT ES256) authentication with SChannel TLS.

Components: [TsgcHTTP2Client](../reference/api/TsgcHTTP2Client.md), TsgcHTTP_JWT_Client

Demo: `20.HTTP_Protocol/07.Apple_Push_Notifications`

### HTTP/2 Large File Transfer

HTTP/2 server and client for transferring large files (1+ GB) with both synchronous and asynchronous download modes, progress tracking, and speed measurement.

Components: TsgcWebSocketHTTPServer, [TsgcHTTP2Client](../reference/api/TsgcHTTP2Client.md)

Demo: `20.HTTP_Protocol/13.HTTP2_LargeFile_Transfer`

### Benchmark HTTP/2 vs HTTP/3

Performance benchmarking tool comparing HTTP/2 (TCP+TLS) and HTTP/3 (QUIC) with configurable iterations, high-resolution timing, and detailed statistical output.

Components: [TsgcHTTP2Client](../reference/api/TsgcHTTP2Client.md), [TsgcHTTP3Client](../reference/api/TsgcHTTP3Client.md)

Demo: `20.HTTP_Protocol/14.Benchmark_HTTP2_vs_HTTP3`

## GRPC

### gRPC Client

Comprehensive gRPC client demonstrating all four RPC patterns, interceptors, retry policies, load balancing, health checks, reflection, and telemetry

Components: [TsgcGRPCClient](../reference/api/TsgcGRPCClient.md), [TsgcHTTP2Client](../reference/api/TsgcHTTP2Client.md)

Demo: `21.GRPC/01.GRPC_Client`

### Google Cloud Pub/Sub gRPC

Publish and subscribe to messages on Google Cloud Pub/Sub using the native gRPC API with protobuf serialization

Components: [TsgcGRPCClient](../reference/api/TsgcGRPCClient.md), TsgcHTTPGoogleCloud_PubSub_Client

Demo: `21.GRPC/10.PubSub`

### Google Cloud Speech-to-Text gRPC

Transcribe audio files stored in Google Cloud Storage using the Speech-to-Text v1 gRPC API

Components: [TsgcGRPCClient](../reference/api/TsgcGRPCClient.md), [TsgcHTTP2Client](../reference/api/TsgcHTTP2Client.md)

Demo: `21.GRPC/11.Speech_to_Text`

### Google Cloud Translation gRPC

Translate text, detect languages, and list supported languages using the Cloud Translation v3 gRPC API

Components: [TsgcGRPCClient](../reference/api/TsgcGRPCClient.md), [TsgcHTTP2Client](../reference/api/TsgcHTTP2Client.md)

Demo: `21.GRPC/12.Translation`

### Google Cloud Vision gRPC

Analyze images with the Cloud Vision API to detect labels, landmarks, logos, text, faces, and more via gRPC

Components: [TsgcGRPCClient](../reference/api/TsgcGRPCClient.md), [TsgcHTTP2Client](../reference/api/TsgcHTTP2Client.md)

Demo: `21.GRPC/13.Vision`

### Google Cloud Natural Language gRPC

Analyze text for sentiment, entities, and content classification using the Natural Language v1 gRPC API

Components: [TsgcGRPCClient](../reference/api/TsgcGRPCClient.md), [TsgcHTTP2Client](../reference/api/TsgcHTTP2Client.md)

Demo: `21.GRPC/14.Natural_Language`

### Google Cloud Storage gRPC

Manage buckets and objects in Google Cloud Storage using the Storage v2 gRPC API

Components: [TsgcGRPCClient](../reference/api/TsgcGRPCClient.md), [TsgcHTTP2Client](../reference/api/TsgcHTTP2Client.md)

Demo: `21.GRPC/15.Cloud_Storage`

### Google Cloud BigQuery Storage gRPC

Read large datasets from BigQuery tables using the high-throughput BigQuery Storage Read API via gRPC streaming

Components: [TsgcGRPCClient](../reference/api/TsgcGRPCClient.md), [TsgcHTTP2Client](../reference/api/TsgcHTTP2Client.md)

Demo: `21.GRPC/16.BigQuery`

### Google Vertex AI gRPC

Generate content using Google Gemini models through the Vertex AI PredictionService gRPC API

Components: [TsgcGRPCClient](../reference/api/TsgcGRPCClient.md), [TsgcHTTP2Client](../reference/api/TsgcHTTP2Client.md)

Demo: `21.GRPC/17.Vertex_AI`

## QUIC Protocol

### HTTP/3 Client

High-level HTTP/3 client supporting GET, POST, PUT, and DELETE requests over the QUIC transport with Alt-Svc discovery

Components: [TsgcHTTP3Client](../reference/api/TsgcHTTP3Client.md)

Demo: `22.QUIC_Protocol/03.HTTP3_Client`

### HTTP/3 Server

HTTP/3 web server built on QUIC that handles GET and POST requests with HTML and JSON responses

Components: [TsgcHTTP3Server](../reference/api/TsgcHTTP3Server.md)

Demo: `22.QUIC_Protocol/04.HTTP3_Server`

## P2P

### UDP Server & Client

Basic UDP communication with optional DTLS encryption, demonstrating the foundation for P2P networking

Components: [TsgcUDPServer](../reference/api/TsgcUDPServer.md), [TsgcUDPClient](../reference/api/TsgcUDPClient.md)

Demo: `35.P2P/01.UDP_Server_Client`

## Other

### WebView2 Browser

A full-featured web browser built with the sgcWebView2 component, demonstrating navigation, JavaScript execution, cookies, printing, downloads, virtual hosts, and comprehensive event logging

Components: [TsgcWebView2](../reference/api/TsgcWebView2.md)

Demo: `50.Other/06.WebView2_Browser`

### WebView2 Browser

A full-featured web browser built with the sgcWebView2 component, demonstrating navigation, JavaScript execution, cookies, printing, downloads, virtual hosts, and comprehensive event logging

Components: [TsgcWebView2](../reference/api/TsgcWebView2.md)

Demo: `50.Other/WebView2_Browser`

