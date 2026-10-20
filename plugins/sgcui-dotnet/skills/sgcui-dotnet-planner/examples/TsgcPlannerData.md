# TsgcPlannerData - Example

From the shipped demo `Planner\HeadlessRender\Program.cs`, trimmed to the parts that touch
`TsgcPlannerData`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using esegece.sgcPlanner;
using esegece.sgcUICore;

        private static void DoAdd(TsgcPlannerData aData, string aId, string aTitle, DateTime aStart,
            DateTime aFinish, string aStatus, string aResources, string aParent, double aProgress)
        {
            TsgcPlannerItem oItem = aData.AddItem(aId);
            oItem.Title = aTitle;
            oItem.Start = aStart;
            oItem.Finish = aFinish;
            oItem.Status = aStatus;
            oItem.Resources = aResources;
            oItem.ParentId = aParent;
            oItem.Progress = aProgress;
        }

        public static void CreateSampleProject(TsgcPlannerData aData)
        {
            aData.BeginUpdate();
            try
            {
                aData.Clear();
                aData.Statuses.AddStatus("todo", "To do", 0xFF94A3B8);
                aData.Statuses.AddStatus("doing", "In progress", 0xFF2A78D6);
                aData.Statuses.AddStatus("review", "Review", 0xFFD97706);
                aData.Statuses.AddStatus("done", "Done", 0xFF16A34A);
                aData.Resources.AddResource("ana", "Ana Lopez").Color = 0xFF2A78D6;
                aData.Resources.AddResource("ben", "Ben Carter").Color = 0xFFEB6834;
                aData.Resources.AddResource("carla", "Carla Rossi").Color = 0xFF16A34A;
                aData.ProjectStart = CS_BASE_DATE;
                DoAdd(aData, "P1", "Website relaunch", CS_BASE_DATE, CS_BASE_DATE.AddDays(21), "doing", "", "", 0);
                DoAdd(aData, "T1", "Kick-off meeting", DoAt(0, 9, 0), DoAt(0, 10, 30), "done", "ana", "P1", 100);
                DoAdd(aData, "T2", "Collect requirements", CS_BASE_DATE.AddDays(1), CS_BASE_DATE.AddDays(4), "done",
                    "ben", "P1", 100);
                DoAdd(aData, "T3", "Wireframes", CS_BASE_DATE.AddDays(4), CS_BASE_DATE.AddDays(8), "doing", "carla",
                    "P1", 60);
                DoAdd(aData, "T4", "Visual design", CS_BASE_DATE.AddDays(8), CS_BASE_DATE.AddDays(12), "todo", "carla",
                    "P1", 0);
                DoAdd(aData, "T5", "Content migration", CS_BASE_DATE.AddDays(4), CS_BASE_DATE.AddDays(10), "doing",
                    "ben", "P1", 40);
                DoAdd(aData, "T6", "Front-end build", CS_BASE_DATE.AddDays(12), CS_BASE_DATE.AddDays(17), "todo", "ana",
                    "P1", 0);
                DoAdd(aData, "T7", "QA and fixes", CS_BASE_DATE.AddDays(17), CS_BASE_DATE.AddDays(20), "review", "ben",
                    "P1", 0);
                DoAdd(aData, "T8", "Go live", CS_BASE_DATE.AddDays(20), CS_BASE_DATE.AddDays(21), "todo", "ana", "P1", 0);
                DoAdd(aData, "M1", "Design review", DoAt(2, 14, 0), DoAt(2, 15, 0), "review", "carla", "", 0);
                DoAdd(aData, "M2", "Status call", DoAt(3, 11, 0), DoAt(3, 11, 30), "todo", "ana", "", 0);
                aData.Dependencies.AddDependency("T1", "T2");
                aData.Dependencies.AddDependency("T2", "T3");
                aData.Dependencies.AddDependency("T3", "T4");
                aData.Dependencies.AddDependency("T4", "T6");
                aData.Dependencies.AddDependency("T5", "T6");
                aData.Dependencies.AddDependency("T6", "T7");
                aData.Dependencies.AddDependency("T7", "T8");
            }
            finally
            {
                aData.EndUpdate();
            }
        }

        public static int WriteReports(TsgcPlannerData aData, string aOutDir)
        {
            int vResult = 0;
            Directory.CreateDirectory(aOutDir);
            for (int i = 0; i < CS_VIEWS.Length; i++)
                using (TsgcPlannerRenderer oRenderer = new TsgcPlannerRenderer())
                {
                    oRenderer.Data = aData;
                    SetupRenderer(oRenderer, CS_VIEWS[i]);
                    oRenderer.SaveToPNG(Path.Combine(aOutDir, CS_VIEW_NAMES[i] + ".png"));
                    oRenderer.SaveToSVG(Path.Combine(aOutDir, CS_VIEW_NAMES[i] + ".svg"));
                    vResult += 2;
                }
            return vResult;
        }

        private static int RunReport(string aInput, string aOutDir)
        {
            TsgcPlannerData oData = new TsgcPlannerData();
            string vInput = aInput;
            if (string.IsNullOrEmpty(vInput))
            {
                Directory.CreateDirectory(aOutDir);
                vInput = Path.Combine(aOutDir, "project.json");
                CreateSampleProject(oData);
                sgcPlanner_JSON.sgcPlannerJSONSaveToFile(oData, vInput);
                Console.WriteLine("Sample project written to " + vInput);
            }
            sgcPlanner_JSON.sgcPlannerJSONLoadFromFile(oData, vInput);
            Console.WriteLine(string.Format("{0} items, {1} resources, {2} dependencies", oData.Items.Count,
                oData.Resources.Count, oData.Dependencies.Count));
            int vCount = WriteReports(oData, aOutDir);
            Console.WriteLine(string.Format("{0} files written to {1}", vCount, aOutDir));
            return 0;
        }

        private static byte[] DoRenderBytes(TsgcPlannerData aData, TsgcPlannerRendererViewKind aKind,
            TsgcUITheme aTheme, double aScale)
        {
            using (TsgcPlannerRenderer oRenderer = new TsgcPlannerRenderer())
            using (MemoryStream oStream = new MemoryStream())
            {
                oRenderer.Data = aData;
                SetupRenderer(oRenderer, aKind);
                oRenderer.Theme = aTheme;
                oRenderer.Scale = aScale;
                oRenderer.SaveToPNG(oStream);
                return oStream.ToArray();
            }
        }

        private static int RunTest(string aResultFile)
        {
            FTestLines.Clear();
            FTestFailed = 0;
            Func<DateTime> vSaved = sgcPlanner_DateUtils.sgcPlannerNow;
            // Wednesday 7 October 2026 10:30, so "today" and the now line are fixed
            sgcPlanner_DateUtils.sgcPlannerNow = () => DoAt(2, 10, 30);
            try
            {
                TsgcPlannerData oData = new TsgcPlannerData();
                TsgcPlannerData oCopy = new TsgcPlannerData();
                string vDir = Path.Combine(Path.GetDirectoryName(Path.GetFullPath(aResultFile)), "headless_test");
                CreateSampleProject(oData);
                DoCheck("the sample project has 11 items, 3 resources and 7 links", (oData.Items.Count == 11) &&
                    (oData.Resources.Count == 3) && (oData.Dependencies.Count == 7));
                // 1. the report files
                DoCheck("WriteReports writes six files", WriteReports(oData, vDir) == 6);
                bool vAllPNG = true;
                bool vAllSVG = true;
                for (int i = 0; i < CS_VIEWS.Length; i++)
                {
                    byte[] vPNG = DoReadFile(Path.Combine(vDir, CS_VIEW_NAMES[i] + ".png"));
                    byte[] vSVG = DoReadFile(Path.Combine(vDir, CS_VIEW_NAMES[i] + ".svg"));
                    vAllPNG = vAllPNG && DoIsPNG(vPNG) && (DoPNGWidth(vPNG) == CS_REPORT_WIDTH);
                    vAllSVG = vAllSVG && DoTextOf(vSVG, 400).Contains("<svg");
                }
                DoCheck("each view is a PNG of 1200 pixels", vAllPNG);
                DoCheck("each view is an SVG document", vAllSVG);
                // 2. the output depends on the data only
                bool vSame = true;
                for (int i = 0; i < CS_VIEWS.Length; i++)
                {
                    byte[] vPNG = DoRenderBytes(oData, CS_VIEWS[i], TsgcUITheme.utLight, 1);
                    byte[] vOther = DoRenderBytes(oData, CS_VIEWS[i], TsgcUITheme.utLight, 1);
                    vSame = vSame && DoSameBytes(vPNG, vOther) &&
                        DoSameBytes(vPNG, DoReadFile(Path.Combine(vDir, CS_VIEW_NAMES[i] + ".png")));
                }
                DoCheck("the same data renders the same bytes", vSame);
                // 3. a JSON round 
// ... trimmed
```
