# TsgcWebSocketClient - Example

From the shipped demo `04.WebSocket_Other_Samples\11.Users\UsersClient\FRMUsersClient.cs`, trimmed to the parts that touch
`TsgcWebSocketClient`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Windows.Forms;
using System.Text.Json;
using esegece.sgcWebSockets;

        TsgcWebSocketClient client;
        public FRMUsersClient()
        {
            InitializeComponent();

            Random rnd = new Random();
            txtUser.Text = "User" + rnd.Next(1, 8888888).ToString();

            client = new TsgcWebSocketClient();
            client.Host = "127.0.0.1";
            client.Port = 5544;
            client.OnConnect += client_Connect;
            client.OnMessage += client_Message;
            client.OnDisconnect += client_Disconnect;
        }
```
