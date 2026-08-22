# TsgcWSPClient_WAMP - Example

From the shipped demo `02.WebSocket_Protocols\04.WAMP_Protocol\WAMP\FRMWAMP.cs`, trimmed to the parts that touch
`TsgcWSPClient_WAMP`. Open the demo for the whole program.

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

        private TsgcWSPClient_WAMP WSPWAMP;
        public FRMWAMP()
        {
            InitializeComponent();

            WSClient = new TsgcWebSocketClient();
            WSPWAMP = new TsgcWSPClient_WAMP();
            WSPWAMP.Client = WSClient;

            WSClient.OnException += WSClientException;

            WSPWAMP.OnConnect += WSPWAMPConnect;
            WSPWAMP.OnDisconnect += WSPWAMPDisconnect;
            WSPWAMP.OnMessage += WSPWAMPMessage;
            WSPWAMP.OnError += WSPWAMPError;
            WSPWAMP.OnCallResult += WSPWAMPCallResult;
            WSPWAMP.OnCallError += WSPWAMPCallError;
            WSPWAMP.OnCallProgressResult += WSPWAMPCallProgressResult;
            WSPWAMP.OnEvent += WSPWAMPEvent;
            WSPWAMP.OnWelcome += WSPWAMPWelcome;

            btnStart.Click += btnStartClick;
            btnStop.Click += btnStopClick;
            btnSubscribe.Click += btnSubscribeClick;
            btnUnsubscribe.Click += btnUnsubscribeClick;
            btnPrefix.Click += btnPrefixClick;
            btnCall.Click += btnCallClick;
            btnPublish.Click += btnPublishClick;
            btnProgressCall.Click += btnProgressCallClick;
            btnCancelCall.Click += btnCancelCallClick;
        }
```
