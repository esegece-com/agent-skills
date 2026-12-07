# TsgcWSAPI_SocketIO - Example

From the shipped demo `01.WebSocket_Quick_Start\08.Client_Test\WebSocketClient\FRMWebSocketClient.cs`, trimmed to the parts that touch
`TsgcWSAPI_SocketIO`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Text.Json;
using System.IO;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        TsgcWSAPI_SocketIO socketio;
        private void DoServerSocketIO()
        {
            DoClear();

            if (socketio == null)
            {
                socketio = new TsgcWSAPI_SocketIO();
                socketio.Client = client;
            }
            socketio.Client = client;

            txtParameters.Text = "/";
            chkTLS.Checked = true;
            chkOverWebSocket.Checked = true;

            txtHost.Text = "socketio-chat-h9jt.herokuapp.com";
            txtPort.Text = "443";
            txtParameters.Text = "/";
        }
```
