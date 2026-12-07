# TsgcReportHTTPEndpoint - Example

From the shipped demo `Reports\HTTPServer\Program.cs`, trimmed to the parts that touch
`TsgcReportHTTPEndpoint`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Globalization;
using System.Net.Http;
using System.Text;
using System.Threading;
using esegece.sgcPDF;
using esegece.sgcReports;
using esegece.sgcWebSockets;

        private static TsgcReportHTTPEndpoint FEndpoint;
        private static int Main(string[] args)
        {
            bool vTest = Array.IndexOf(args, "--test") >= 0;
            FQuiet = vTest;
            BuildReport();
            BuildRegionReport();

            // the HTTP server; the application handler serves /, the Bootstrap files the page
            // links and /favicon.ico (204), and answers 404 elsewhere
            FServer = new TsgcWebSocketHTTPServer();
            FServer.Port = CS_PORT;
            FServer.OnCommandGet += DoCommandGet;

            // the report endpoint; the param.<Name> report parameters reach the report
            // after OnBeforePrepare. AutoHook (default) subscribes it to the server
            // events when Server is assigned.
            FEndpoint = new TsgcReportHTTPEndpoint();
            FEndpoint.BasePath = "/reports";
            FEndpoint.OnBeforePrepare = DoBeforePrepare;
            FEndpoint.Server = FServer;
            FEndpoint.RegisterReport("sales", FBuilder.Engine);
            // the target of the report:region links of the sales report
            FEndpoint.RegisterReport("region", FRegionBuilder.Engine);

            // the sgcHTML page served at /, with the interactive report viewer: drill
            // down, sortable columns, drill through with Back and the parameter panel
            // at the start side
            FPage = new TsgcHTMLPageBuilder();
            FPage.Title = "sgcReports viewer";
            FViewer = new TsgcReportHTMLViewer();
            FViewer.Endpoint = FEndpoint;
            FViewer.ReportName = "sales";
            FViewer.Interactive = true;
            FViewer.ParametersPosition = TsgcReportHTMLViewerParametersPosition.rvppStart;
            FViewer.PageBuilder = FPage;

            int vResult = 0;
            if (vTest)
                vResult = DoRunTest();
            else
            {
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
            }

            FViewer.PageBuilder = null;
            FEndpoint.Dispose();
            FRegionBuilder.Dispose();
            FBuilder.Dispose();
            FRegionSales.Dispose();
            FSales.Dispose();
            return vResult;
        }
```
