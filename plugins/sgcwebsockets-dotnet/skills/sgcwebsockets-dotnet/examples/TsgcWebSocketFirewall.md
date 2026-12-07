# TsgcWebSocketFirewall - Example

From the shipped demo `04.WebSocket_Other_Samples\13.Firewall\FirewallDemo\FRMFirewallDemo.cs`, trimmed to the parts that touch
`TsgcWebSocketFirewall`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.IO;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        private TsgcWebSocketFirewall Firewall;
        public FRMFirewallDemo()
        {
            InitializeComponent();

            WSServer = new TsgcWebSocketHTTPServer();
            Firewall = new TsgcWebSocketFirewall();

            WSServer.OnConnect += WSServer_Connect;
            WSServer.OnMessage += WSServer_Message;
            WSServer.OnDisconnect += WSServer_Disconnect;
            WSServer.OnError += WSServer_Error;
            WSServer.OnException += WSServer_Exception;

            Firewall.OnFiltered += Firewall_Filtered;
            Firewall.OnViolation += Firewall_Violation;
            Firewall.OnThreatScoreChanged += Firewall_ThreatScoreChanged;
            Firewall.OnBotDetected += Firewall_BotDetected;

            FBlockedCount = 0;
            FConnectionCount = 0;
            WSServer.Firewall = Firewall;
            PageControl1.SelectedIndex = 0;
            cmbRuleAction.SelectedIndex = 0;
            DoLog("Firewall demo ready. Configure settings and click Start.");
            DoLog("The firewall is automatically integrated with the server.");
        }
```
