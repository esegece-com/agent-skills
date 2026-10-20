# TsgcWpfReportDesigner - Example

From the shipped demo `Reports\ReportDesignerWpf\Program.cs`, trimmed to the parts that touch
`TsgcWpfReportDesigner`. Open the demo for the whole program.

```csharp
using System;
using System.Diagnostics;
using System.IO;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Threading;
using esegece.sgcReports;
using ReportDesignerSample;

        private readonly TsgcWpfReportDesigner FDesigner;
        public TFRMReportDesignerWpf(string aTestFile)
        {
            FTestFile = aTestFile;
            Title = "sgcReports Report Designer (WPF)";
            Width = 1280;
            Height = 820;
            WindowStartupLocation = WindowStartupLocation.CenterScreen;

            FSample = new TInvoiceSample();

            pnlTop = new StackPanel { Orientation = Orientation.Horizontal };
            DoButton("New", btnNewClick);
            DoButton("Open...", btnOpenClick);
            DoButton("Save...", btnSaveClick);
            DoButton("Sample", btnSampleClick);
            DoButton("Preview", btnPreviewClick);
            DoButton("Export PDF", (s, e) => DoExport("PDF"));
            DoButton("Export DOCX", (s, e) => DoExport("DOCX"));
            DoButton("Export HTML", (s, e) => DoExport("HTML"));
            memoLog = new TextBox
            {
                Height = 70,
                IsReadOnly = true,
                TextWrapping = TextWrapping.NoWrap,
                VerticalScrollBarVisibility = ScrollBarVisibility.Auto
            };

            // the designer edits FSample.Engine.Report; its data sources fill the data
            // tree and the inspector choices and are registered with the engine
            FDesigner = new TsgcWpfReportDesigner();
            FDesigner.Engine = FSample.Engine;
            FDesigner.AddDataSource(FSample.Lines);
            FDesigner.AddDataSource(FSample.Sales);

            DockPanel pnlMain = new DockPanel();
            DockPanel.SetDock(pnlTop, Dock.Top);
            DockPanel.SetDock(memoLog, Dock.Bottom);
            pnlMain.Children.Add(pnlTop);
            pnlMain.Children.Add(memoLog);
            pnlMain.Children.Add(FDesigner);
            Content = pnlMain;

            Log("Sample invoice loaded from " + FSample.LoadSample(FDesigner));

            ContentRendered += (s, e) => Dispatcher.BeginInvoke(DispatcherPriority.ApplicationIdle, new Action(DoShown));
            if (FTestFile != null)
            {
                WindowStartupLocation = WindowStartupLocation.Manual;
                Left = -32000;
                Top = -32000;
                ShowInTaskbar = false;
            }
            // the designer goes before the engine and the report it edits
            Closed += (s, e) => FDesigner.Dispose();
        }
```
