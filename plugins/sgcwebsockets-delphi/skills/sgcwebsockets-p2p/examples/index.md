# Examples Catalog

Every shipped sgcWebSockets demo, grouped by category. Each entry lists the components it uses (linked to their API page) and the demo `dir` (under `delphi\Demos`).

Total demos: 10

## WebRTC Protocol

### WebRTC Video Server

WebSocket signaling server with the WebRTC protocol for channel-based peer-to-peer video communication

Components: TsgcWebSocketHTTPServer, [TsgcWSPServer_WebRTC](../reference/api/TsgcWSPServer_WebRTC.md)

Demo: `30.WebRTC_Protocol/03.WebRTC`

## P2P

### STUN Server & Client

Session Traversal Utilities for NAT (RFC 5389) - discover public IP addresses and NAT types for P2P connectivity

Components: [TsgcSTUNServer](../reference/api/TsgcSTUNServer.md), [TsgcSTUNClient](../reference/api/TsgcSTUNClient.md)

Demo: `35.P2P/02.STUN`

### TURN Server & Client

Traversal Using Relays around NAT (RFC 5766) - relay server for P2P connectivity when direct connections fail

Components: [TsgcTURNServer](../reference/api/TsgcTURNServer.md), [TsgcTURNClient](../reference/api/TsgcTURNClient.md)

Demo: `35.P2P/03.TURN`

### ICE Client & Signaling Server

Interactive Connectivity Establishment (RFC 8445) - gather, exchange, and test ICE candidates to find the best P2P connection path

Components: [TsgcICEClient](../reference/api/TsgcICEClient.md), [TsgcTURNClient](../reference/api/TsgcTURNClient.md), TsgcWebSocketClient, TsgcWebSocketServer

Demo: `35.P2P/04.ICE`

### RTCPeerConnection

High-level P2P connection component with integrated WebSocket signaling, ICE negotiation, optional DTLS, and text messaging

Components: [TsgcRTCPeerConnection](../reference/api/TsgcRTCPeerConnection.md), [TsgcWSPServer_RTCPeerConnection](../reference/api/TsgcWSPServer_RTCPeerConnection.md), TsgcWebSocketServer

Demo: `35.P2P/05.RTCPeerConnection`

### WebRTC DataChannel

Bidirectional data channels over SCTP for sending text and binary data through peer-to-peer connections

Components: [TsgcRTCPeerConnection](../reference/api/TsgcRTCPeerConnection.md), TsgcSCTP_Association, TsgcRTCDataChannel_Manager, TsgcRTCDataChannel

Demo: `35.P2P/06.DataChannel`

### WebRTC Audio Call

Peer-to-peer voice calling with Opus codec, microphone capture, speaker playback, and real-time audio level monitoring

Components: [TsgcRTCPeerConnection](../reference/api/TsgcRTCPeerConnection.md), TsgcRTC_AudioSession, TsgcAudioCapture_Win, TsgcAudioRenderer_Win

Demo: `35.P2P/07.AudioCall`

### WebRTC Video Call

Full peer-to-peer video and audio calling with Opus audio, VP8 video, local/remote video preview, and real-time audio level monitoring

Components: [TsgcRTCPeerConnection](../reference/api/TsgcRTCPeerConnection.md), TsgcRTC_AudioSession, TsgcRTC_VideoSession, TsgcAudioCapture_Win, TsgcAudioRenderer_Win, TsgcVideoCapture_Win, TsgcVideoRenderer_Win

Demo: `35.P2P/08.VideoCall`

### WebRTC Conference Server

Signaling server with rooms, members, chat relay and SDP/ICE relay, plus an embedded STUN/TURN server for the multi-party WebRTC conference demo

Components: TsgcWebSocketHTTPServer, [TsgcTURNServer](../reference/api/TsgcTURNServer.md), TsgcJSON

Demo: `35.P2P/09.WebRTC_Conference/Server`

### WebRTC Conference Client

Multi-party WebRTC conference with no browser: rooms, group chat over data channels, file transfer, audio, camera video and screen sharing

Components: [TsgcRTCPeerConnection](../reference/api/TsgcRTCPeerConnection.md), TsgcRTCDataChannel, TsgcRTCTrack, TsgcWebSocketClient, TsgcScreenCapture_Win, TsgcWindowCapture_Win

Demo: `35.P2P/09.WebRTC_Conference/Client`

