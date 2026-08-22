# TsgcWSPClient_Presence - Example

From the shipped demo `02.WebSocket_Protocols\03.Presence_Protocol\ClientPresence\FRMClientPresence.cs`, trimmed to the parts that touch
`TsgcWSPClient_Presence`. Open the demo for the whole program.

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

        private TsgcWSPClient_Presence PresenceClient;
        public FRMClientPresence()
        {
            InitializeComponent();

            Client = new TsgcWebSocketClient();
            PresenceClient = new TsgcWSPClient_Presence();
            PresenceClient.Client = Client;

            PresenceClient.OnConnect += PresenceClientConnect;
            PresenceClient.OnDisconnect += PresenceClientDisconnect;
            PresenceClient.OnError += PresenceClientError;
            // TODO: Not available in current API
            // PresenceClient.OnNewMember += PresenceClientNewMember;
            // PresenceClient.OnRemoveMember += PresenceClientRemoveMember;
            // PresenceClient.OnNewChannelMember += PresenceClientNewChannelMember;
            // PresenceClient.OnRemoveChannelMember += PresenceClientRemoveChannelMember;
            // PresenceClient.OnPublishMsg += PresenceClientPublishMsg;
            // PresenceClient.OnGetMembers += PresenceClientGetMembers;
            // PresenceClient.OnErrorMemberChannel += PresenceClientErrorMemberChannel;
            // PresenceClient.OnErrorPublishMsg += PresenceClientErrorPublishMsg;
            // PresenceClient.OnChannelInvitation += PresenceClientChannelInvitation;
            // PresenceClient.OnChannelInvitationResponse += PresenceClientChannelInvitationResponse;

            btnConnect.Click += btnConnectClick;
            btnDisconnect.Click += btnDisconnectClick;
            btnPublish.Click += btnPublishClick;
            btnSubscribe.Click += btnSubscribeClick;
            btnUnsubscribe.Click += btnUnsubscribeClick;
            btnGetMembers.Click += btnGetMembersClick;
            btnInvite.Click += btnInviteClick;
            cboChannels.SelectedIndexChanged += cboChannelsChange;

            cboMembers.Items.AddRange(new object[] { "THOMAS", "JAMES", "JACK", "DANIEL", "MATTHEW", "RYAN", "JOSHUA", "LUKE", "SAMUEL", "JORDAN", "ADAM", "MICHAEL", "ALEXANDER", "CHRISTOPHER", "BENJAMIN" });
            cboChannels.Items.AddRange(new object[] { "General", "Topic 1", "Topic 2", "Topic 3" });

            Random rnd = new Random();
            cboMembers.SelectedIndex = rnd.Next(0, cboMembers.Items.Count);
            cboChannels.SelectedIndex = 0;
        }
```
