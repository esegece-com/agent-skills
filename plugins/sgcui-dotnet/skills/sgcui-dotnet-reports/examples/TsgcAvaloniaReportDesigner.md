# TsgcAvaloniaReportDesigner - Example

From the shipped demo `Reports\ReportDesignerAvalonia\Program.cs`, trimmed to the parts that touch
`TsgcAvaloniaReportDesigner`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.IO;
using System.Threading;
using System.Threading.Tasks;
using Avalonia;
using Avalonia.Controls;
using Avalonia.Controls.ApplicationLifetimes;
using Avalonia.Interactivity;
using Avalonia.Layout;
using Avalonia.Platform.Storage;
using Avalonia.Themes.Fluent;
using Avalonia.Threading;
using esegece.sgcReports;
using ReportDesignerSample;

        private readonly TsgcAvaloniaReportDesigner FDesigner;
        public TFRMReportDesignerAvalonia(string aTestFile)
        {
            FTestFile = aTestFile;
            Title = "sgcReports Report Designer (Avalonia)";
            Width = 1280;
            Height = 820;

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
            memoLog = new TextBox { Height = 70, IsReadOnly = true, AcceptsReturn = true };

            // the designer edits FSample.Engine.Report; its data sources fill the data
            // tree and the inspector choices and are registered with the engine
            FDesigner = new TsgcAvaloniaReportDesigner();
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

            Opened += (s, e) => Dispatcher.UIThread.Post(DoShown, DispatcherPriority.Background);
            if (FTestFile != null)
            {
                WindowStartupLocation = WindowStartupLocation.Manual;
                Position = new PixelPoint(-32000, -32000);
                ShowInTaskbar = false;
            }
            else
                WindowStartupLocation = WindowStartupLocation.CenterScreen;
            // the designer goes before the engine and the report it edits
            Closed += (s, e) => FDesigner.Dispose();
        }
```
