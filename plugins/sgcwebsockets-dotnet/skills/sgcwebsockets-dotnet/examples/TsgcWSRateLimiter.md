# TsgcWSRateLimiter - Example

From the shipped demo `04.WebSocket_Other_Samples\14.RateLimiter\RateLimiterDemo\FRMRateLimiterDemo.cs`, trimmed to the parts that touch
`TsgcWSRateLimiter`. Open the demo for the whole program.

```csharp
using System;
using System.Drawing;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        private TsgcWSRateLimiter RateLimiter;
        public FRMRateLimiterDemo()
        {
            InitializeComponent();

            Server = new TsgcWebSocketHTTPServer();
            Client = new TsgcWebSocketClient();
            RateLimiter = new TsgcWSRateLimiter();

            // ... RateLimiter component defaults, mirroring the Delphi .dfm (RateLimiter object)
            RateLimiter.TokenBucket.Enabled = true;
            RateLimiter.TokenBucket.Capacity = 10;
            RateLimiter.TokenBucket.RefillRate = 2;
            RateLimiter.SlidingWindow.WindowSec = 5;
            RateLimiter.SlidingWindow.MaxRequests = 10;
            RateLimiter.FixedWindow.WindowSec = 5;
            RateLimiter.FixedWindow.MaxRequests = 10;
            RateLimiter.Response.Message = "Too Many Requests";
            RateLimiter.OnThrottled += RateLimiterThrottled;
            RateLimiter.OnStateChange += RateLimiterStateChange;

            Server.Port = 5555;
            Server.OnConnect += ServerConnect;
            Server.OnMessage += ServerMessage;
            Server.OnDisconnect += ServerDisconnect;
            Server.OnException += ServerException;

            Client.Host = "localhost";
            Client.Port = 5555;
            Client.OnConnect += ClientConnect;
            Client.OnDisconnect += ClientDisconnect;
        }
```
