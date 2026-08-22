# TsgcWSPClient_sgc - Example

From the shipped demo `02.WebSocket_Protocols\01.SGC_Generic_PubSub_Protocol\ClientPubSub\FRMClientPubSub.cs`, trimmed to the parts that touch
`TsgcWSPClient_sgc`. Open the demo for the whole program.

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

        private TsgcWSPClient_sgc WSPPROTOCOL;
        public FRMClientPubSub()
        {
            InitializeComponent();

            WSClient = new TsgcWebSocketClient();
            WSPPROTOCOL = new TsgcWSPClient_sgc();
            WSPPROTOCOL.Client = WSClient;

            WSClient.OnException += WSClientException;

            WSPPROTOCOL.OnConnect += WSPPROTOCOLConnect;
            WSPPROTOCOL.OnDisconnect += WSPPROTOCOLDisconnect;
            WSPPROTOCOL.OnMessage += WSPPROTOCOLMessage;
            WSPPROTOCOL.OnError += WSPPROTOCOLError;
            WSPPROTOCOL.OnSubscription += WSPPROTOCOLSubscription;
            WSPPROTOCOL.OnUnSubscription += WSPPROTOCOLUnSubscription;
            WSPPROTOCOL.OnRPCResult += WSPPROTOCOLRPCResult;
            WSPPROTOCOL.OnRPCError += WSPPROTOCOLRPCError;
            WSPPROTOCOL.OnEvent += WSPPROTOCOLEvent;
            WSPPROTOCOL.OnAcknowledgment += WSPPROTOCOLAcknowledgment;
            WSPPROTOCOL.OnSession += WSPPROTOCOLSession;

            btnStart.Click += btnStartClick;
            btnStop.Click += btnStopClick;
            btnSubscribe.Click += btnSubscribeClick;
            btnUnsubscribe.Click += btnUnsubscribeClick;
            btnUnSubscribeAll.Click += btnUnSubscribeAllClick;
            btnNotify.Click += btnNotifyClick;
            btnRPC.Click += btnRPCClick;
            btnPublish.Click += btnPublishClick;
            btnGetSession.Click += btnGetSessionClick;
            btnStartTransaction.Click += btnStartTransactionClick;
            btnCommit.Click += btnCommitClick;
            btnRollBack.Click += btnRollBackClick;

            cboQoSLevel.Items.AddRange(new object[] { "QoSLevel0", "QoSLevel1", "QoSLevel2" });
            cboQoSLevel.SelectedIndex = 0;
            cboQueueLevel.Items.AddRange(new object[] { "queueLevel0", "queueLevel1", "queueLevel2" });
            cboQueueLevel.SelectedIndex = 0;
        }
```
