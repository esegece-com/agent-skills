# TsgcWebSocketLoadBalancerServer - Example

From the shipped demo `04.WebSocket_Other_Samples\03.LoadBalancer_Server\LoadBalancer\FRMLoadBalancer.cs`, trimmed to the parts that touch
`TsgcWebSocketLoadBalancerServer`. Open the demo for the whole program.

```csharp
using System;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        private TsgcWebSocketLoadBalancerServer LB;
        public FRMLoadBalancer()
        {
            InitializeComponent();

            LB = new TsgcWebSocketLoadBalancerServer();
            LB.OnServerConnect += LBServerConnect;
            LB.OnServerDisconnect += LBServerDisconnect;
            LB.OnServerReady += LBServerReady;
            LB.OnClientConnect += LBClientConnect;
            LB.OnClientDisconnect += LBClientDisconnect;

            Server1 = NewBackend("Server 1");
            Server2 = NewBackend("Server 2");
            Server3 = NewBackend("Server 3");

            btnStartServers.Click += btnStartServersClick;
            btnStopServers.Click += btnStopServersClick;
            btnServer1.Click += (s, e) => Server1.Active = !Server1.Active;
            btnServer2.Click += (s, e) => Server2.Active = !Server2.Active;
            btnServer3.Click += (s, e) => Server3.Active = !Server3.Active;
        }
```
