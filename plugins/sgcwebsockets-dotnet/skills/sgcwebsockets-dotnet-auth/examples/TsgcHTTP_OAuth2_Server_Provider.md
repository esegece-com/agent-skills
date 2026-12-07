# TsgcHTTP_OAuth2_Server_Provider - Example

From the shipped demo `20.HTTP_Protocol\08.OAuth2_ServerProvider\OAuth2_ServerProvider\FRMOAuth2Server.cs`, trimmed to the parts that touch
`TsgcHTTP_OAuth2_Server_Provider`. Open the demo for the whole program.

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

        TsgcHTTP_OAuth2_Server_Provider OAuth2Provider;
        public FRMOAuth2Server()
        {
            InitializeComponent();

            WSServer = new TsgcWebSocketHTTPServer();
            WSServer.OnStartup += WSServerStartup;
            WSServer.OnShutdown += WSServerShutdown;
            WSServer.OnConnect += WSServerConnect;
            WSServer.OnDisconnect += WSServerDisconnect;
            WSServer.OnError += WSServerError;
            WSServer.OnMessage += WSServerMessage;
            WSServer.OnCommandGet += WSServerCommandGet;

            OAuth2Provider = new TsgcHTTP_OAuth2_Server_Provider();
            OAuth2Provider.OnOAuth2IsPrivateEndpoint += OAuth2ProviderOAuth2IsPrivateEndpoint;
            OAuth2Provider.OnOAuth2ProviderTokenUnknown += OAuth2ProviderOAuth2ProviderTokenUnknown;
            OAuth2Provider.OnOAuth2ProviderTokenValid += OAuth2ProviderOAuth2ProviderTokenValid;
        }
```
