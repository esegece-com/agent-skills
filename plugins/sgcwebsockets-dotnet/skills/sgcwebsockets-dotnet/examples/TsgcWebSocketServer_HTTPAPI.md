# TsgcWebSocketServer_HTTPAPI - Example

From the shipped demo `03.WebSocket_High_Performance_Server\06.Benchmark_HTTPAPI_vs_IOCP\BenchServer_HTTPAPI.cs`, trimmed to the parts that touch
`TsgcWebSocketServer_HTTPAPI`. Open the demo for the whole program.

```csharp
using System;
using System.IO;
using esegece.sgcWebSockets;

        private TsgcWebSocketServer_HTTPAPI FServer;
        public TsgcBenchServerHTTPAPI(string aHost, int aPort, int aThreadPoolSize,
            bool aAsynchronous, bool aHighPerf)
        {
            FHost = aHost;
            FPort = aPort;
            FThreadPoolSize = aThreadPoolSize;
            FAsynchronous = aAsynchronous;
            FHighPerf = aHighPerf;

            FFixedPayload = new string('x', 1024);

            FServer = new TsgcWebSocketServer_HTTPAPI();
            FServer.Host = FHost;
            FServer.Port = FPort;
            FServer.BindingOptions.ConfigureSSLCertificate = false;
            FServer.ThreadPoolSize = FThreadPoolSize;
            FServer.Asynchronous = FAsynchronous;
            if (FHighPerf)
                FServer.FineTune.OperatingMode = TsgcHTTPAPIOperatingMode.ompHighPerf;
            else
                FServer.FineTune.OperatingMode = TsgcHTTPAPIOperatingMode.ompClassic;
            FServer.OnCommandGet += HandleHttpRequest;
            FServer.OnMessage += HandleWsMessage;
            FServer.OnBinary += HandleWsBinary;
        }
```
