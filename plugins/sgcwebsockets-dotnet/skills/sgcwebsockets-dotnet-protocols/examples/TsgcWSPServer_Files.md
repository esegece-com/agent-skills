# TsgcWSPServer_Files - Example

From the shipped demo `02.WebSocket_Protocols\02.Send_Receive_Files_Protocol\ServerFiles\FRMServerFiles.cs`, trimmed to the parts that touch
`TsgcWSPServer_Files`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Windows.Forms;
using System.Diagnostics;
using System.IO;
using esegece.sgcWebSockets;
            using var dialog = new FolderBrowserDialog { SelectedPath = server_files.Files.SaveDirectory };

        TsgcWSPServer_Files server_files;
        public FRMServerFiles()
        {
            InitializeComponent();

            server = new TsgcWebSocketServer();
            server.NotifyEvents = TwsNotifyEvent.neAsynchronous;
            server.OnStartup += OnStartupEvent;
            server.OnShutdown += OnShutdownEvent;

            server_files = new TsgcWSPServer_Files();
            server_files.Server = server;
            server_files.Files.QoS.Level = TwsQoS.qosLevel2;
            server_files.Files.SaveDirectory = Path.Combine(Application.StartupPath, "received");
            Directory.CreateDirectory(server_files.Files.SaveDirectory);
            txtSaveDir.Text = server_files.Files.SaveDirectory;
            txtSaveDir.ReadOnly = true;

            server_files.OnConnect += OnConnectEvent;
            server_files.OnDisconnect += OnDisconnectEvent;
            server_files.OnException += OnExceptionEvent;
            server_files.OnError += OnErrorEvent;
            server_files.OnMessage += OnMessageEvent;

            server_files.OnFileReceivedError += OnFileReceivedErrorEvent;
            server_files.OnFileReceived += OnFileReceivedEvent;
            server_files.OnFileReceivedFragment += OnFileReceivedFragmentEvent;
            server_files.OnFileReceivedAuthorization += OnFileReceivedAuthorizationEvent;
            server_files.OnFileSentAcknowledgment += OnFileSentAcknowledgmentEvent;
            server_files.OnFileSentError += OnFileSentErrorEvent;
            server_files.OnFileSent += OnFileSentEvent;
            server_files.OnFileBeforeSent += OnFileBeforeSentEvent;
            server_files.OnFileSentFragmentRequest += OnFileSentFragmentRequestEvent;

            btnStart_Click(null, null);
        }
```
