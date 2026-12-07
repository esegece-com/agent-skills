# TsgcICEClient - Example

From the shipped demo `35.P2P\04.ICE\ICEClient\FRMICEClient.cs`, trimmed to the parts that touch
`TsgcICEClient`. Open the demo for the whole program.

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

        TsgcICEClient ice_client;
        public FRMICEClient()
        {
            InitializeComponent();

            cboICEClient.SelectedIndex = 0;

            // ... TURN server used to gather the relay candidates
            turn_client = new TsgcTURNClient();
            turn_client.Host = "www.esegece.com";
            turn_client.Port = 3478;
            turn_client.Transport = TsgcSTUNTransport.stunUDP;
            turn_client.NotifyEvents = TwsNotifyEvent.neNoSync;
            turn_client.RetransmissionOptions.Enabled = true;
            turn_client.RetransmissionOptions.MaxRetries = 7;
            turn_client.RetransmissionOptions.RTO = 500;
            turn_client.STUNOptions.Fingerprint = false;
            turn_client.STUNOptions.Software = false;
            turn_client.STUNOptions.Authentication.Credentials = TsgcStunCredentials.stauNone;
            turn_client.TURNOptions.Fingerprint = true;
            turn_client.TURNOptions.Software = false;
            turn_client.TURNOptions.Authentication.Credentials = TsgcStunCredentials.stauLongTermCredential;
            turn_client.TURNOptions.Authentication.Username = "sgc";
            turn_client.TURNOptions.Authentication.Password = "secret";
            turn_client.TURNOptions.Allocation.Lifetime = 600;
            turn_client.TURNOptions.AutoRefresh.Enabled = true;
            turn_client.TURNOptions.AutoRefresh.Allocations.Enabled = true;
            turn_client.TURNOptions.AutoRefresh.Permissions.Enabled = true;
            turn_client.TURNOptions.AutoRefresh.Channels.Enabled = true;

            // ... ICE agent
            ice_client = new TsgcICEClient();
            ice_client.TURNClient = turn_client;
            ice_client.ICEOptions.CheckList.MaxCandidatePairs = 100;
            ice_client.ICEOptions.GatherCandidates.STUN = true;
            ice_client.ICEOptions.GatherCandidates.TURN = true;
            // NOTE: the managed ICE events are delegate fields (not C# events), the
            // same single-handler shape the Delphi properties have
            ice_client.OnICECandidate = OnICECandidateEvent;
            ice_client.OnICECandidateError = OnICECandidateErrorEvent;
            ice_client.OnICECandidatePairNominated = OnICECandidatePairNominatedEvent;
            ice_client.OnICECandidatePairFailed = OnICECandidatePairFailedEvent;
            ice_client.OnICEReceiveBindingRequest = OnICEReceiveBindingRequestEvent;
            ice_client.OnICEException = OnICEExceptionEvent;

            // ... signaling channel, it only relays the SDP and the candidates
            ws_client = new TsgcWebSocketClient();
            ws_client.Host = "127.0.0.1";
            ws_client.Port = 5555;
            ws_client.NotifyEvents = TwsNotifyEvent.neAsynchronous;
            ws_client.Options.Parameters = "/";
            ws_client.OnConnect += OnWSConnectEvent;
            ws_client.OnMessage += OnWSMessageEvent;
        }
```
