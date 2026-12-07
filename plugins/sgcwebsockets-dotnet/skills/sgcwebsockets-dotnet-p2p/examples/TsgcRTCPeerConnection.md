# TsgcRTCPeerConnection - Example

From the shipped demo `35.P2P\05.RTCPeerConnection\RTCPeerConnection\FRMRTCPeerConnection.cs`, trimmed to the parts that touch
`TsgcRTCPeerConnection`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        TsgcRTCPeerConnection sgcRTCPeerConnection;
        public FRMRTCPeerConnection()
        {
            InitializeComponent();

            sgcRTCPeerConnection = new TsgcRTCPeerConnection();
            sgcRTCPeerConnection.OnRTCWebSocketConnect += OnRTCWebSocketConnectEvent;
            sgcRTCPeerConnection.OnRTCWebSocketDisconnect += OnRTCWebSocketDisconnectEvent;
            sgcRTCPeerConnection.OnRTCWebSocketRemoteDisconnect += OnRTCWebSocketRemoteDisconnectEvent;
            sgcRTCPeerConnection.OnRTCLocalCandidate += OnRTCLocalCandidateEvent;
            sgcRTCPeerConnection.OnRTCLocalDescription += OnRTCLocalDescriptionEvent;
            sgcRTCPeerConnection.OnRTCRemoteCandidate += OnRTCRemoteCandidateEvent;
            sgcRTCPeerConnection.OnRTCRemoteDescription += OnRTCRemoteDescriptionEvent;
            sgcRTCPeerConnection.OnRTCCandidatePairNominated += OnRTCCandidatePairNominatedEvent;
            sgcRTCPeerConnection.OnRTCCandidatePairFailed += OnRTCCandidatePairFailedEvent;
            sgcRTCPeerConnection.OnRTCConnect += OnRTCConnectEvent;
            sgcRTCPeerConnection.OnRTCMessage += OnRTCMessageEvent;
            sgcRTCPeerConnection.OnRTCException += OnRTCExceptionEvent;
        }
```
