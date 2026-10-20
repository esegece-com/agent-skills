# TsgcPlannerMSProject - Example

From the shipped demo `Suite\Portfolio\Modules\PmoModGantt.cs`, trimmed to the parts that touch
`TsgcPlannerMSProject`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.Drawing.Drawing2D;
using System.Globalization;
using System.IO;
using System.Windows.Forms;
using esegece.sgcDashboard;
using esegece.sgcEditors;
using esegece.sgcGauges;
using esegece.sgcPlanner;
using esegece.sgcUICore;
using sgcUIDemo;

        private void DoImportMSProject()
        {
#if SGC_COMMUNITY
            UIDemo.SetStatus("MS Project XML import needs the sgcPlanner Registered edition");
#else
            using (OpenFileDialog oDialog = new OpenFileDialog())
            {
                oDialog.Filter = "MS Project XML (*.xml)|*.xml";
                oDialog.InitialDirectory = AppDomain.CurrentDomain.BaseDirectory;
                if (oDialog.ShowDialog(this) != DialogResult.OK)
                    return;
                TsgcPlannerMSProject oMSP = new TsgcPlannerMSProject(this);
                oMSP.Data = Pmo.Data.Planner;
                oMSP.ImportMode = TsgcPlannerMSProjectImportMode.pmiReplace;
                oMSP.ImportFromFile(oDialog.FileName);
                FGantt.ExpandAll();
                DoFitTimeScale(FGantt);
                UIDemo.SetStatus("Imported " + Path.GetFileName(oDialog.FileName) + ": " +
                    UIDemo.IntStr(Pmo.Data.Planner.Items.Count) + " items, " + UIDemo.IntStr(oMSP.WarningCount) +
                    " warnings");
            }
#endif
        }

        private void DoExportMSProject()
        {
#if SGC_COMMUNITY
            UIDemo.SetStatus("MS Project XML export needs the sgcPlanner Registered edition");
#else
            using (SaveFileDialog oDialog = new SaveFileDialog())
            {
                oDialog.Filter = "MS Project XML (*.xml)|*.xml";
                oDialog.DefaultExt = "xml";
                oDialog.FileName = "Altamira_Portfolio.xml";
                if (oDialog.ShowDialog(this) != DialogResult.OK)
                    return;
                TsgcPlannerMSProject oMSP = new TsgcPlannerMSProject(this);
                oMSP.Data = Pmo.Data.Planner;
                oMSP.ExportToFile(oDialog.FileName);
                UIDemo.SetStatus("Exported the portfolio to " + Path.GetFileName(oDialog.FileName));
            }
#endif
        }
```
