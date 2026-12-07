# TsgcWSAPIKeyManager - Example

From the shipped demo `04.WebSocket_Other_Samples\16.APIKeyManager\APIKeyManagerDemo\FRMAPIKeyManagerDemo.cs`, trimmed to the parts that touch
`TsgcWSAPIKeyManager`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        private TsgcWSAPIKeyManager APIKeyManager;
        public FRMAPIKeyManagerDemo()
        {
            InitializeComponent();

            FKeyCache = new Dictionary<string, string>();

            Server = new TsgcWebSocketHTTPServer();
            Client = new TsgcWebSocketClient();
            APIKeyManager = new TsgcWSAPIKeyManager();

            // ... APIKeyManager component defaults, mirroring the Delphi .dfm (APIKeyManager object)
            APIKeyManager.Generation.KeyPrefix = "sgc_live_";
            APIKeyManager.Generation.Charset = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789";
            APIKeyManager.Hashing.Salt = "{48DF5E75-DA0A-4D27-80EA-8983A4F27EE3}";
            APIKeyManager.Validation.HeaderName = "X-API-Key";
            APIKeyManager.Validation.QueryParamName = "api_key";
            APIKeyManager.OnKeyIssued += APIKeyManagerKeyIssued;
            APIKeyManager.OnKeyValidated += APIKeyManagerKeyValidated;
            APIKeyManager.OnKeyRevoked += APIKeyManagerKeyRevoked;
            APIKeyManager.OnKeyRotated += APIKeyManagerKeyRotated;

            Server.Port = 5555;
            Server.OnConnect += ServerConnect;
            Server.OnDisconnect += ServerDisconnect;

            Client.Host = "127.0.0.1";
            Client.Port = 5555;
            Client.OnConnect += ClientConnect;
            Client.OnDisconnect += ClientDisconnect;
            Client.OnError += ClientError;
            Client.OnHandshake += ClientHandshake;

            PageControl1.SelectedIndex = 0;
            // ... attach the API key manager to the HTTP server (server property wiring)
            Server.APIKeyManager = APIKeyManager;
            DoLog("Demo ready. Server.APIKeyManager := APIKeyManager (attached).");
            DoLog("Server auto-validates API keys via Server.APIKeyManager := APIKeyManager.");
            DoLog("Start the server, issue a key, then try the Connect buttons.");
        }
```
