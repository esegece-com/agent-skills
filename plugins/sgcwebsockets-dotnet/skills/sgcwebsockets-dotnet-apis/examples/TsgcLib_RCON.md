# TsgcLib_RCON - Example

From the shipped demo `50.Other\02.RCON\RCON\FRMRCON.cs`, trimmed to the parts that touch
`TsgcLib_RCON`. Open the demo for the whole program.

```csharp
using System;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        private TsgcLib_RCON RCON;
        public FRMRCON()
        {
            InitializeComponent();

            RCON = new TsgcLib_RCON();
            RCON.OnConnect += RCONConnect;
            RCON.OnDisconnect += RCONDisconnect;
            RCON.OnAuthenticate += RCONAuthenticate;
            RCON.OnResponse += RCONResponse;
            RCON.OnException += RCONException;

            btnConnect.Click += btnConnectClick;
            btnDisconnect.Click += btnDisconnectClick;
            btnExecCommand.Click += btnExecCommandClick;
        }
```
