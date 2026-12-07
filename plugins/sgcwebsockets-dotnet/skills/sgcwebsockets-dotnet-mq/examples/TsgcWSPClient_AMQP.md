# TsgcWSPClient_AMQP - Example

From the shipped demo `02.WebSocket_Protocols\10.AMQP_Client\AMQP\FRMAMQP.cs`, trimmed to the parts that touch
`TsgcWSPClient_AMQP`. Open the demo for the whole program.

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

        private TsgcWSPClient_AMQP AMQP;
        public FRMAMQP()
        {
            InitializeComponent();
            chkGetMessageNoWait.Checked = false;
            chkGetMessageNoWait.Enabled = false;
            chkGetMessageNoWait.Text = "No Wait (not supported by basic.get)";

            WSClient = new TsgcWebSocketClient();
            WSClient.NotifyEvents = TwsNotifyEvent.neAsynchronous;
            WSClient.OnDisconnect += TransportDisconnected;
            WSClient.Host = "www.esegece.com";
            WSClient.Port = 5672;
            WSClient.Options.Parameters = "/ws";
            WSClient.HeartBeat.Enabled = true;
            WSClient.HeartBeat.Interval = 30;
            WSClient.Specifications.RFC6455 = false;

            AMQP = new TsgcWSPClient_AMQP();
            AMQP.Client = WSClient;

            WSClient.OnException += WSClientException;

            AMQP.OnAMQPConnect += AMQPAMQPConnect;
            AMQP.OnAMQPDisconnect += AMQPAMQPDisconnect;
            AMQP.OnAMQPException += AMQPAMQPException;
            AMQP.OnAMQPHeartBeat += AMQPAMQPHeartBeat;
            AMQP.OnAMQPAuthentication += AMQPAMQPAuthentication;
            AMQP.OnAMQPChannelOpen += AMQPAMQPChannelOpen;
            AMQP.OnAMQPChannelClose += AMQPAMQPChannelClose;
            AMQP.OnAMQPExchangeDeclare += AMQPAMQPExchangeDeclare;
            AMQP.OnAMQPExchangeDelete += AMQPAMQPExchangeDelete;
            AMQP.OnAMQPQueueDeclare += AMQPAMQPQueueDeclare;
            AMQP.OnAMQPQueueBind += AMQPAMQPQueueBind;
            AMQP.OnAMQPQueueUnBind += AMQPAMQPQueueUnBind;
            AMQP.OnAMQPQueuePurge += AMQPAMQPQueuePurge;
            AMQP.OnAMQPQueueDelete += AMQPAMQPQueueDelete;
            AMQP.OnAMQPBasicQoS += AMQPAMQPBasicQoS;
            AMQP.OnAMQPBasicConsume += AMQPAMQPBasicConsume;
            AMQP.OnAMQPBasicCancelConsume += AMQPAMQPBasicCancelConsume;
            AMQP.OnAMQPBasicReturn += AMQPAMQPBasicReturn;
            AMQP.OnAMQPBasicDeliver += AMQPAMQPBasicDeliver;
            AMQP.OnAMQPBasicGetOk += AMQPAMQPBasicGetOk;
            AMQP.OnAMQPBasicGetEmpty += AMQPAMQPBasicGetEmpty;
            AMQP.OnAMQPBasicRecoverOk += AMQPAMQPBasicRecoverOk;
            AMQP.OnAMQPTransactionOk += AMQPAMQPTransactionOk;

            btnStart.Click += btnStartClick;
            btnStop.Click += btnStopClick;
            btnChannelOpen.Click += btnChannelOpenClick;
            btnExchangeDeclare.Click += btnExchangeDeclareClick;
            btnQueueDeclare.Click += btnQueueDeclareClick;
            btnQueueBind.Click += btnQueueBindClick;
            btnQueueUnBind.Click += btnQueueUnBindClick;
            btnQueuePurge.Click += btnQueuePurgeClick;
            btnPublishMessage.Click += btnPublishMessageClick;
            btnGetMessage.Click += btnGetMessageClick;
            btnAckMessage.Click += btnAckMessageClick;
            btnRejectMessage.Click += btnRejectMessageClick;
            btnRecoverMessage.Click += btnRecoverMessageClick;
            btnRecoverAsyncMessage.Click += btnRecoverAsyncMessageClick;
            btnConsume.Click += btnConsumeClick;
            btnCancelConsume.Click += btnCancelConsumeClick;
            btnSetQoS.Click += btnSetQoSClick;
            btnSelectTransaction.Click += btnSelectTransactionClick;
            btnCommitTransaction.Click += btnCommitTransactionClick;
            btnRollbackTransaction.Click += btnRollbackTransactionClick;

            listChannels.Click += listChannelsClick;
            listExchanges.Click += listExchangesClick;
            listQueues.Click += listQueuesClick;

            mnuChannelClose.Click += ChannelClose1Click;
            mnuChannelEnable.Click += ChannelEnable1Click;
            mnuChannelDisable.Click += ChannelDisable1Click;
            mnuDeleteExchange.Click += DeleteExchange1Click;
            mnuDeleteQueue.Click += DeleteQueue1Click;
        }
```
