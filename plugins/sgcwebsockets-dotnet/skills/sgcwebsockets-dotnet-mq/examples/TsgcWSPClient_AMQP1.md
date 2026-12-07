# TsgcWSPClient_AMQP1 - Example

From the shipped demo `02.WebSocket_Protocols\11.AMQP1_Client\AMQP1\FRMAMQP1.cs`, trimmed to the parts that touch
`TsgcWSPClient_AMQP1`. Open the demo for the whole program.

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
            using Form inputForm = new Form();

        private TsgcWSPClient_AMQP1 AMQP1;
        public FRMAMQP1()
        {
            InitializeComponent();
            btnAzureJWT.Enabled = false;
            btnAzureJWT.Text = "Azure JWT (unavailable in this port)";

            WSClient = new TsgcWebSocketClient();
            WSClient.NotifyEvents = TwsNotifyEvent.neAsynchronous;
            WSClient.OnDisconnect += TransportDisconnected;
            WSClient.Host = "www.esegece.com";
            WSClient.Port = 5672;
            WSClient.Options.Parameters = "/ws";
            WSClient.HeartBeat.Enabled = true;
            WSClient.HeartBeat.Interval = 30;

            AMQP1 = new TsgcWSPClient_AMQP1();
            AMQP1.Client = WSClient;

            WSClient.OnException += WSClientException;

            AMQP1.OnAMQPConnect += AMQP1AMQPConnect;
            AMQP1.OnAMQPDisconnect += AMQP1AMQPDisconnect;
            AMQP1.OnAMQPException += AMQP1AMQPException;
            AMQP1.OnAMQPClose += AMQP1AMQPClose;
            AMQP1.OnAMQPSASLAuthentication += AMQP1AMQPSASLAuthentication;
            AMQP1.OnAMQPSessionOpen += AMQP1AMQPSessionOpen;
            AMQP1.OnAMQPSessionClose += AMQP1AMQPSessionClose;
            AMQP1.OnAMQPLinkOpen += AMQP1AMQPLinkOpen;
            AMQP1.OnAMQPLinkClose += AMQP1AMQPLinkClose;
            AMQP1.OnAMQPMessage += AMQP1AMQPMessage;
            AMQP1.OnAMQPMessageSent += AMQP1AMQPMessageSent;
            AMQP1.OnAMQPMessageSentAck += AMQP1AMQPMessageSentAck;
            AMQP1.OnAMQPBeforeReadFrame += AMQP1AMQPBeforeReadFrame;
            AMQP1.OnAMQPBeforeWriteFrame += AMQP1AMQPBeforeWriteFrame;

            btnStart.Click += btnStartClick;
            btnStop.Click += btnStopClick;
            btnSessionOpen.Click += btnSessionOpenClick;
            btnNewSenderLink.Click += btnNewSenderLinkClick;
            btnNewReceiverLink.Click += btnNewReceiverLinkClick;
            btnSendMessage.Click += btnSendMessageClick;
            btnGetMessage.Click += btnGetMessageClick;
            btnAzureSasToken.Click += btnAzureSasTokenClick;
            btnAzureJWT.Click += btnAzureJWTClick;

            listSessions.Click += listSessionsClick;
            listSenderLinks.Click += listSenderLinksClick;
            listReceiverLinks.Click += listReceiverLinksClick;

            mnuSessionClose.Click += SessionClose1Click;
            mnuCloseSenderLink.Click += CloseSenderLink1Click;
            mnuCloseReceiverLink.Click += CloseReceiverLink1Click;

            cboServer.SelectedIndexChanged += cboServerChange;

            cboServer.Items.AddRange(new object[] {
                "esegece RabbitMQ (AMQPS)",
                "Azure (AMQPS)",
                "Azure (AMQP over WSS)"
            });
            cboServer.SelectedIndex = 0;

            cboLinkReadMode.Items.AddRange(new object[] { "Auto", "Manual" });
            cboLinkReadMode.SelectedIndex = 0;

            cboLinkSendMode.Items.AddRange(new object[] { "Unsettled", "Settled", "Mixed" });
            cboLinkSendMode.SelectedIndex = 2;

            // Generate random source/target for demo
            string vAddress = DateTime.Now.ToString("yyyyMMssHHmmss");
            txtSenderSource.Text = vAddress;
            txtReceiverTarget.Text = vAddress;
        }
```
