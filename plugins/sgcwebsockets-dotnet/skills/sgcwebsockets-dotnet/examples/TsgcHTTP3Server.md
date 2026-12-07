# TsgcHTTP3Server - Example

From the shipped demo `22.QUIC_Protocol\04.HTTP3_Server\HTTP3Server\FRMHTTP3Server.cs`, trimmed to the parts that touch
`TsgcHTTP3Server`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Drawing;
using System.Globalization;
using System.IO;
using System.Linq;
using System.Security.Cryptography.X509Certificates;
using System.Text;
using System.Threading;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        private readonly TsgcHTTP3Server FServer;
        public FRMHTTP3Server()
        {
            InitializeComponent();

            FServer = new TsgcHTTP3Server();
            FServer.OnH3Request += OnH3Request;
            FServer.OnH3Connect += OnH3Connect;
            FServer.OnH3Disconnect += OnH3Disconnect;
            FServer.OnStartup += OnStartup;
            FServer.OnShutdown += OnShutdown;

            // Mirror the Delphi FormCreate defaults.
            txtHost.Text = "0.0.0.0";
            txtPort.Text = "4433";
            txtCertFile.Text = "server.crt";
            txtKeyFile.Text = "server.key";

            DoLog("HTTP/3 Server Ready");
            DoLog("Generate cert: openssl req -x509 -newkey rsa:2048 -nodes -days 825" +
                " -keyout server.key -out server.crt" +
                " -subj \"/CN=localhost\"" +
                " -addext \"subjectAltName=DNS:localhost,IP:127.0.0.1\"");
        }
```
