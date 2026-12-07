# TsgcAIOCRTesseract - Example

From the shipped demo `15.AI\02.Applications\08.DocumentExtraction\DocumentExtraction\FRMDocumentExtraction.cs`, trimmed to the parts that touch
`TsgcAIOCRTesseract`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Globalization;
using System.IO;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        private TsgcAIOCRTesseract FTesseract;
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
```
