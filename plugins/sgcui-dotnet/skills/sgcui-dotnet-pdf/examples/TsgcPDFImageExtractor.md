# TsgcPDFImageExtractor - Example

From the shipped demo `PDF\PDFImageExtract\MainForm.cs`, trimmed to the parts that touch
`TsgcPDFImageExtractor`. Open the demo for the whole program.

```csharp
using System;
using System.Drawing;
using System.Drawing.Imaging;
using System.IO;
using System.Windows.Forms;
using esegece.sgcPDF;

        private TsgcPDFImageExtractor FExtractor;
        private void FormCreate(object Sender, EventArgs e)
        {
            dlgOpen.Filter = "PDF Files|*.pdf|All Files|*.*";
            FExtractor = new TsgcPDFImageExtractor();
            if (FindCmdLineSwitch("selftest"))
            {
                string[] vArgs = Environment.GetCommandLineArgs();
                RunSelfTest(vArgs.Length > 2 ? vArgs[2] : "");
            }
        }
```
