# TsgcWSPClient_Files - Example

From the shipped demo `02.WebSocket_Protocols\02.Send_Receive_Files_Protocol\ClientFiles\FRMClientFiles.cs`, trimmed to the parts that touch
`TsgcWSPClient_Files`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Windows.Forms;
using System.IO;
using esegece.sgcWebSockets;
            using var dialog = new FolderBrowserDialog { SelectedPath = client_files.Files.SaveDirectory };

        TsgcWSPClient_Files client_files;
        public FRMClientFiles()
        {
            InitializeComponent();

            client = new TsgcWebSocketClient();
            client.NotifyEvents = TwsNotifyEvent.neAsynchronous;
            client_files = new TsgcWSPClient_Files();
            client_files.Client = client;
            client_files.Files.QoS.Level = TwsQoS.qosLevel2;
            client_files.Files.SaveDirectory = Path.Combine(Application.StartupPath, "received");
            Directory.CreateDirectory(client_files.Files.SaveDirectory);
            txtSaveDir.Text = client_files.Files.SaveDirectory;
            txtSaveDir.ReadOnly = true;

            client_files.OnConnect += OnConnectEvent;
            client_files.OnDisconnect += OnDisconnectEvent;
            client_files.OnException += OnExceptionEvent;
            client_files.OnError += OnErrorEvent;
            client_files.OnMessage += OnMessageEvent;

            client_files.OnFileReceivedError += OnFileReceivedErrorEvent;
            client_files.OnFileReceived += OnFileReceivedEvent;
            client_files.OnFileReceivedFragment += OnFileReceivedFragmentEvent;
            client_files.OnFileReceivedAuthorization += OnFileReceivedAuthorizationEvent;
            client_files.OnFileSentAcknowledgment += OnFileSentAcknowledgmentEvent;
            client_files.OnFileSentError += OnFileSentErrorEvent;
            client_files.OnFileSent += OnFileSentEvent;
            client_files.OnFileBeforeSent += OnFileBeforeSentEvent;
            client_files.OnFileSentFragmentRequest += OnFileSentFragmentRequestEvent;

        }
```
