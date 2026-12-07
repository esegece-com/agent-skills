# TsgcWebSocketHTTPServer - Example

From the shipped demo `04.WebSocket_Other_Samples\03.LoadBalancer_Server\LoadBalancer\FRMLoadBalancer.cs`, trimmed to the parts that touch
`TsgcWebSocketHTTPServer`. Open the demo for the whole program.

```csharp
using System;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        private TsgcWebSocketHTTPServer Server1;
        private TsgcWebSocketHTTPServer Server2;
        private TsgcWebSocketHTTPServer Server3;
        private TsgcWebSocketHTTPServer NewBackend(string aName)
        {
            TsgcWebSocketHTTPServer server = new TsgcWebSocketHTTPServer();
            server.OnConnect += (Connection) =>
                server.WriteData(Connection.Guid, "Connected to " + aName);
            server.OnMessage += (Connection, Text) =>
            {
                if (Text.StartsWith("broadcast", StringComparison.OrdinalIgnoreCase))
                    server.Broadcast("Response " + aName + ": " + Text.Substring(10));
                else
                    server.WriteData(Connection.Guid, "Response " + aName + ": " + Text);
            };
            return server;
        }

        private void ConfigureBackend(TsgcWebSocketHTTPServer aServer, string aGuid)
        {
            aServer.LoadBalancer.Enabled = true;
            aServer.LoadBalancer.Host = "127.0.0.1";
            aServer.LoadBalancer.Port = LB.Port;
            aServer.LoadBalancer.Guid = aGuid;
            aServer.LoadBalancer.Bindings.Clear();
            aServer.LoadBalancer.Bindings.Add("ws://127.0.0.1:" + aServer.Port);
        }

        private void btnStartServersClick(object sender, EventArgs e)
        {
            int port;
            if (!int.TryParse(txtPort.Text, out port) || port < 1 || port > 65535)
            {
                DoLog("Enter a load balancer port from 1 to 65535.");
                return;
            }

            LB.Port = port;
            LB.Active = true;
            DoLog("#Load Balancer started on port " + LB.Port.ToString());

            // The backends listen on their own ports and register with the load
            // balancer; in the Delphi demo the backend ports are configured on the
            // TsgcWebSocketHTTPServer components.
            Server1.Port = 5511;
            Server2.Port = 5512;
            Server3.Port = 5513;
            ConfigureBackend(Server1, "server-1");
            ConfigureBackend(Server2, "server-2");
            ConfigureBackend(Server3, "server-3");
            Server1.Active = true;
            Server2.Active = true;
            Server3.Active = true;
            DoLog("#Backend servers started (5511, 5512, 5513)");
        }
```
