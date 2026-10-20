# TsgcReportXLSXExport - Example

From the shipped demo `Reports\LinuxDaemon\JobWatcher.cs`, trimmed to the parts that touch
`TsgcReportXLSXExport`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.IO;
using System.Text.Json;
using System.Threading;
using System.Threading.Channels;
using System.Threading.Tasks;
using esegece.sgcReports;
using Microsoft.Extensions.Hosting;

        private static void DoJob(int aIndex, string aWorking)
        {
            Stopwatch oTimer = Stopwatch.StartNew();
            string vDir = Path.GetDirectoryName(aWorking);
            // name.json.working -> name
            string vBase = Path.Combine(vDir,
                Path.GetFileNameWithoutExtension(Path.GetFileNameWithoutExtension(aWorking)));

            string vDefinition, vData, vSourceName, vRecordsPath, vFormat;
            using (JsonDocument oJob = JsonDocument.Parse(File.ReadAllText(aWorking)))
            {
                vFormat = DoJobValue(oJob.RootElement, "format").ToLowerInvariant();
                vDefinition = DoJobValue(oJob.RootElement, "definition");
                vData = DoJobValue(oJob.RootElement, "data");
                vSourceName = DoJobValue(oJob.RootElement, "source");
                vRecordsPath = DoJobValue(oJob.RootElement, "recordsPath");
            }
            if (vFormat == "")
                vFormat = "pdf";

            string vOutput;
            int vPageCount;
            using (TsgcReport oReport = new TsgcReport())
            using (TsgcReportJSONSource oSource = new TsgcReportJSONSource())
            using (TsgcReportEngine oEngine = new TsgcReportEngine())
            {
                sgcReports_Definition.sgcReportLoadFromJSONFile(oReport, DoResolvePath(vDir, vDefinition));
                oSource.SourceName = vSourceName;
                oSource.RecordsPath = vRecordsPath;
                oSource.FileName = DoResolvePath(vDir, vData);
                // no FontManager: every worker shares sgcReportDefaultFontManager
                oEngine.Report = oReport;
                oEngine.AddDataSource(oSource);
                TsgcReportPreparedPages oPages = oEngine.Prepare();
                try
                {
                    vPageCount = oPages.Count;
                    if (vFormat == "pdf")
                    {
                        vOutput = vBase + ".pdf";
                        using (TsgcReportPDFExport oPDF = new TsgcReportPDFExport())
                            oPDF.SaveToFile(oPages, vOutput);
                    }
                    else if (vFormat == "xlsx" || vFormat == "csv")
                    {
                        vOutput = vBase + "." + vFormat;
                        TsgcReportGridExport oGrid;
                        if (vFormat == "xlsx")
                            oGrid = new TsgcReportXLSXExport();
                        else
                            oGrid = new TsgcReportCSVExport();
                        using (oGrid)
                            oGrid.SaveToFile(oPages, vOutput);
                    }
                    else if (vFormat == "png")
                    {
                        vOutput = vBase + "_%d.png";
                        using (TsgcReportImageExport oImage = new TsgcReportImageExport())
                            oImage.SaveToFiles(oPages, vOutput);
                    }
                    else
                        throw new InvalidOperationException(string.Format("unknown format \"{0}\"", vFormat));
                }
                finally
                {
                    (oPages as IDisposable)?.Dispose();
                }
            }

            DoRename(aWorking, vBase + ".json.done");
            Log(string.Format("[worker {0}] {1} -> {2} ({3} pages, {4} ms)", aIndex, Path.GetFileName(vBase),
                Path.GetFileName(vOutput), vPageCount, oTimer.ElapsedMilliseconds));
        }
```
