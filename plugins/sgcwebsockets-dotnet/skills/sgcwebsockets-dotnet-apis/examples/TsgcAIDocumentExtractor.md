# TsgcAIDocumentExtractor - Example

From the shipped demo `15.AI\02.Applications\08.DocumentExtraction\DocumentExtraction\FRMDocumentExtraction.cs`, trimmed to the parts that touch
`TsgcAIDocumentExtractor`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Globalization;
using System.IO;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        private TsgcAIDocumentExtractor FExtractor;
        private TsgcAIDocumentExtractor GetExtractor()
        {
            if (FExtractor == null)
            {
                FChat = new TsgcAIChat();
                FTesseract = new TsgcAIOCRTesseract();
                FWindowsOCR = new TsgcAIOCRWindows();
                FExtractor = new TsgcAIDocumentExtractor();
                FExtractor.AIChat = FChat;
                FExtractor.OnExtracted += OnExtractedEvent;
                FExtractor.OnLowConfidence += OnLowConfidenceEvent;
                FExtractor.OnOCRFallback += OnOCRFallbackEvent;
            }
            return FExtractor;
        }

        private void cbPreset_SelectedIndexChanged(object sender, EventArgs e)
        {
            // a built in preset fills the schema box, so it can be copied and adapted
            // as a Custom schema. Custom keeps the current text
            if (GetPreset() != TsgcAIDocumentPreset.dpCustom)
                memoSchema.Text = TsgcAIDocumentExtractor.GetPresetSchema(GetPreset())
                    .Replace("\r\n", "\n").Replace("\n", Environment.NewLine);
        }
```
