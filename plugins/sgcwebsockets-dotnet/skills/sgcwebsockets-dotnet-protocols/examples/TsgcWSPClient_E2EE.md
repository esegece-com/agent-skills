# TsgcWSPClient_E2EE - Example

From the shipped demo `02.WebSocket_Protocols\12.E2EE\ClientE2EE\FRMClientE2EE.cs`, trimmed to the parts that touch
`TsgcWSPClient_E2EE`. Open the demo for the whole program.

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

        private TsgcWSPClient_E2EE E2EE;
        public FRMClientE2EE()
        {
            InitializeComponent();

            rng = new Random();

            WSClient = new TsgcWebSocketClient();
            WSClient.Host = "127.0.0.1";
            WSClient.Port = 5414;
            WSClient.Options.Parameters = "/";

            E2EE = new TsgcWSPClient_E2EE();
            E2EE.Client = WSClient;

            WSClient.OnException += WSClientException;

            E2EE.OnConnect += E2EEConnect;
            E2EE.OnDisconnect += E2EEDisconnect;
            E2EE.OnE2EEError += E2EEE2EEError;
            E2EE.OnE2EEMessageText += E2EEE2EEMessageText;
            E2EE.OnE2EEMessageAck += E2EEE2EEMessageAck;
            E2EE.OnE2EEUserCreated += E2EEE2EEUserCreated;
            E2EE.OnE2EEUserDeleted += E2EEE2EEUserDeleted;
            E2EE.OnE2EEGroupMessageText += E2EEE2EEGroupMessageText;
            E2EE.OnE2EEGroupCreated += E2EEE2EEGroupCreated;
            E2EE.OnE2EEGroupDeleted += E2EEE2EEGroupDeleted;
            E2EE.OnE2EEGroupJoin += E2EEE2EEGroupJoin;
            E2EE.OnE2EEGroupLeave += E2EEE2EEGroupLeave;
            E2EE.OnE2EEGroupMemberJoin += E2EEE2EEGroupMemberJoin;
            E2EE.OnE2EEGroupMemberLeave += E2EEE2EEGroupMemberLeave;

            btnStart.Click += btnStartClick;
            btnStop.Click += btnStopClick;
            btnSendDirectMessage.Click += btnSendDirectMessageClick;
            btnSendGroupMessage.Click += btnSendGroupMessageClick;
            btnCreateGroup.Click += btnCreateGroupClick;
            btnDeleteGroup.Click += btnDeleteGroupClick;
            btnJoinGroup.Click += btnJoinGroupClick;
            btnLeaveGroup.Click += btnLeaveGroupClick;
            txtGroupName.TextChanged += txtGroupNameChange;

            txtUserId.Text = GetRandomUserId();
            E2EE.E2EE_Options.UserId = txtUserId.Text;
        }
```
