# TsgcReportHTTPEndpoint - Example

From the shipped demo `Reports\HTTPServer\Program.cs`, trimmed to the parts that touch
`TsgcReportHTTPEndpoint`. Open the demo for the whole program.

```csharp
using System;
using System.Text;
using System.Threading;
using esegece.sgcPDF;
using esegece.sgcReports;
using esegece.sgcWebSockets;

        private static TsgcReportHTTPEndpoint FEndpoint;
        private static int Main()
        {
            BuildReport();

            // the HTTP server; the application handler serves / and answers 404 elsewhere
            FServer = new TsgcWebSocketHTTPServer();
            FServer.Port = CS_PORT;
            FServer.OnCommandGet += DoCommandGet;

            // the report endpoint; only query parameters that exist in the engine
            // Variables (here Region) reach the report. AutoHook (default) subscribes it
            // to the server events when Server is assigned.
            FEndpoint = new TsgcReportHTTPEndpoint();
            FEndpoint.BasePath = "/reports";
            FEndpoint.OnBeforePrepare = DoBeforePrepare;
            FEndpoint.Server = FServer;
            FEndpoint.RegisterReport("sales", FBuilder.Engine);

            // the sgcHTML page served at /, with the report viewer
            FPage = new TsgcHTMLPageBuilder();
            FPage.Title = "sgcReports viewer";
            FViewer = new TsgcReportHTMLViewer();
            FViewer.Endpoint = FEndpoint;
            FViewer.ReportName = "sales";
            FViewer.PageBuilder = FPage;

            using (ManualResetEvent oStop = new ManualResetEvent(false))
            {
                Console.CancelKeyPress += (s, e) =>
                {
                    e.Cancel = true;
                    oStop.Set();
                };
                AppDomain.CurrentDomain.ProcessExit += (s, e) => oStop.Set();

                FServer.Start();
                Log(string.Format("Server started on http://localhost:{0}/ (Ctrl+C to stop)", CS_PORT));
                oStop.WaitOne();

                FServer.Stop();
                Log("Server stopped");
            }

            FViewer.PageBuilder = null;
            FEndpoint.Dispose();
            FBuilder.Dispose();
            FSales.Dispose();
            return 0;
        }
```
