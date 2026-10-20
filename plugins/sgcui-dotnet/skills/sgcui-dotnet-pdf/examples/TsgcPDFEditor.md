# TsgcPDFEditor - Example

From the shipped demo `PDF\PDFEditor\MainForm.cs`, trimmed to the parts that touch
`TsgcPDFEditor`. Open the demo for the whole program.

```csharp
using System;
using System.Drawing;
using System.Windows.Forms;
using esegece.sgcPDF;

        private TsgcPDFEditor FEditor;
        private void FormCreate()
        {
            FEditor = new TsgcPDFEditor();
            FFileLoaded = false;
            dlgOpen.Filter = "PDF Files|*.pdf|All Files|*.*";
            dlgSave.Filter = "PDF Files|*.pdf|All Files|*.*";
            dlgSave.DefaultExt = "pdf";
            edtWatermarkText.Text = "CONFIDENTIAL";
            UpdateButtons();
        }
```
