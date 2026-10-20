# TsgcPDFTextOutliner - Example

From the shipped demo `PDF\PDFTextOutlines\MainForm.cs`, trimmed to the parts that touch
`TsgcPDFTextOutliner`. Open the demo for the whole program.

```csharp
using System;
using System.Drawing;
using System.IO;
using System.Windows.Forms;
using esegece.sgcPDF;

        private void ConvertToOutlines(string aFileName)
        {
            TsgcPDFTextOutliner oOutliner = new TsgcPDFTextOutliner();
            // replaces every glyph by its outline and removes the fonts no longer used
            oOutliner.Apply(FInputFile, aFileName);
            FOutputFile = aFileName;
            Log("Outlined PDF saved to " + aFileName);
            Log(sgcPDF_RTL.Format("  converted glyphs %d, substituted glyphs %d, skipped glyphs %d, " +
                "removed glyphs %d, removed fonts %d", oOutliner.ConvertedGlyphs,
                oOutliner.SubstitutedGlyphs, oOutliner.SkippedGlyphs, oOutliner.RemovedGlyphs,
                oOutliner.RemovedFonts));
            TsgcStringList vLog = oOutliner.GetLog();
            for (int i = 0; i < vLog.Count; i++)
                Log("  " + vLog[i]);
            Log(sgcPDF_RTL.Format("  input %d bytes, output %d bytes",
                (int)new FileInfo(FInputFile).Length, (int)new FileInfo(aFileName).Length));
            FViewerOut.LoadFromFile(aFileName);
        }
```
