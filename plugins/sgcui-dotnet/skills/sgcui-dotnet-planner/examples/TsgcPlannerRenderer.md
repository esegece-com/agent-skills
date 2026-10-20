# TsgcPlannerRenderer - Example

From the shipped demo `Planner\HeadlessRender\Program.cs`, trimmed to the parts that touch
`TsgcPlannerRenderer`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using esegece.sgcPlanner;
using esegece.sgcUICore;

            TsgcPlannerRendererViewKind.prvGantt, TsgcPlannerRendererViewKind.prvKanban };
        public static void SetupRenderer(TsgcPlannerRenderer aRenderer, TsgcPlannerRendererViewKind aKind)
        {
            aRenderer.View = aKind;
            aRenderer.Width = CS_REPORT_WIDTH;
            aRenderer.Height = CS_REPORT_HEIGHT;
            switch (aKind)
            {
                case TsgcPlannerRendererViewKind.prvScheduler:
                    // the work week of the project start, from 8:00
                    aRenderer.Date = CS_BASE_DATE;
                    aRenderer.SchedulerOptions.View = TsgcPlannerSchedulerViewKind.psvWorkWeek;
                    aRenderer.SchedulerView.ScrollToTime(DoAt(0, 8, 0));
                    break;
                case TsgcPlannerRendererViewKind.prvGantt:
                    // the whole plan: every row expanded, zoomed to fit the width
                    aRenderer.GanttOptions.TreeWidth = 300;
                    aRenderer.GanttView.ExpandAll();
                    aRenderer.GanttView.ZoomToFit();
                    break;
                case TsgcPlannerRendererViewKind.prvKanban:
                    // one swimlane per person (Registered edition; the Community board has no lanes)
                    aRenderer.KanbanOptions.SwimlaneBy = TsgcPlannerSwimlaneBy.pslResource;
                    break;
            }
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
                // 3. a JSON round trip renders the same pictures
                sgcPlanner_JSON.sgcPlannerJSONSaveToFile(oData, Path.Combine(vDir, "project.json"));
                sgcPlanner_JSON.sgcPlannerJSONLoadFromFile(oCopy, Path.Combine(vDir, "project.json"));
                bool vReload = oCopy.Items.Count == oData.Items.Count;
                for (int i = 0; i < CS_VIEWS.Length; i++)
                    vReload = vReload && DoSameBytes(DoRenderBytes(oData, CS_VIEWS[i], TsgcUITheme.utLight, 1),
                        DoRenderBytes(oCopy, CS_VIEWS[i], TsgcUITheme.utLight, 1));
                DoCheck("a project read back from JSON renders the same pictures", vReload);
                // 4. options
                byte[] vBytes = DoRenderBytes(oData, TsgcPlannerRendererViewKind.prvGantt, TsgcUITheme.utLight, 2);
                DoCheck("Scale 2 doubles the device size", DoPNGWidth(vBytes) == 2 * CS_REPORT_WIDTH);
                vBytes = DoRenderBytes(oData, TsgcPlannerRendererViewKind.prvKanban, TsgcUITheme.utLight, 1);
                byte[] vDark = DoRenderBytes(oData, TsgcPlannerRendererViewKind.prvKanban, TsgcUITheme.utDark, 1);
                DoCheck("the dark theme renders another picture", !DoSameBytes(vBytes, vDark));
                oData.MoveItem("T4", "done", 0);
                byte[] vMoved = DoRenderBytes(oData, TsgcPlannerRendererViewKind.prvKanban, TsgcUITheme.utLight, 1);
                DoCheck("a moved card changes the board", !DoSameBytes(vBytes, vMoved));
                vBytes = DoRenderBytes(oData, TsgcPlannerRendererViewKind.prvGantt, TsgcUITheme.utLight, 1);
                oData.SelectedId = "T3";
                byte[] vSelected = DoRenderBytes(oData, TsgcPlannerRendererViewKind.prvGantt, TsgcUITheme.utLight, 1);
                DoCheck("the selection of the data is drawn", !DoSameBytes(vBytes, vSelected));
            }
            catch (Exception E)
            {
                DoCheck("unexpected " + E.GetType().Name + ": " + E.Message, false);
            }
            finally
            {
                sgcPlanner_DateUtils.sgcPlannerNow = vSaved;
            }
            FTestLines.Add(string.Format("RESULT: {0} checks, {1} failed", FTestLines.Count, FTestFailed));
            File.WriteAllLines(aResultFile, FTestLines.ToArray());
            return FTestFailed;
        }

        private static int RunSnapshot(string aFileName)
        {
            TsgcPlannerData oData = new TsgcPlannerData();
            CreateSampleProject(oData);
            using (TsgcPlannerRenderer oRenderer = new TsgcPlannerRenderer())
            {
                oRenderer.Data = oData;
                SetupRenderer(oRenderer, TsgcPlannerRendererViewKind.prvGantt);
                oRenderer.SaveToPNG(aFileName);
            }
            return 0;
        }
```
