# TsgcPlannerICalendar - Example

From the shipped demo `Suite\Portfolio\Modules\PmoModReports.cs`, trimmed to the parts that touch
`TsgcPlannerICalendar`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Globalization;
using System.IO;
using System.Threading;
using System.Windows.Forms;
using esegece.sgcPDF;
using esegece.sgcPlanner;
using esegece.sgcReports;
using esegece.sgcToolbar;
using esegece.sgcUICore;
using sgcUIDemo;

        private void DoExportICal()
        {
#if SGC_COMMUNITY
            UIDemo.SetStatus("iCalendar export is part of the Registered sgcPlanner");
#else
            using (SaveFileDialog oDialog = new SaveFileDialog())
            {
                oDialog.Filter = "iCalendar (*.ics)|*.ics";
                oDialog.DefaultExt = "ics";
                oDialog.FileName = "Altamira_Key_Milestones";
                oDialog.OverwritePrompt = true;
                if (oDialog.ShowDialog(this) != DialogResult.OK)
                    return;
                TsgcPlannerData oData = DoGanttData(-1, true);
                TsgcPlannerICalendar oExport = new TsgcPlannerICalendar(this);
                oExport.Data = oData;
                oExport.ExportToFile(oDialog.FileName);
                UIDemo.SetStatus("iCalendar: " + UIDemo.IntStr(oData.Items.Count) + " key milestones written to " +
                    oDialog.FileName);
            }
#endif
        }
```
