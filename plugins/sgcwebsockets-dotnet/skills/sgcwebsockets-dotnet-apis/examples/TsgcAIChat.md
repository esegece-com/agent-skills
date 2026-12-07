# TsgcAIChat - Example

From the shipped demo `15.AI\02.Applications\08.DocumentExtraction\DocumentExtraction\FRMDocumentExtraction.cs`, trimmed to the parts that touch
`TsgcAIChat`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Globalization;
using System.IO;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        private TsgcAIChat FChat;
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

        private void DoConfigure()
        {
            GetExtractor();
            // chat
            FChat.Provider = (TsgcAIChatProvider)cbProvider.SelectedIndex;
            FChat.ChatOptions.ApiKey = edApiKey.Text;
            FChat.ChatOptions.Model = edModel.Text;
            // extraction
            FExtractor.Preset = GetPreset();
            FExtractor.Schema.Clear();
            if (FExtractor.Preset == TsgcAIDocumentPreset.dpCustom)
                FExtractor.Schema.AddRange(memoSchema.Lines);
            FExtractor.IncludeConfidence = true;
            FExtractor.MinConfidence = GetMinConfidence();
            FExtractor.ValidationRetries = 1;
            // show invalid data instead of raising an exception
            FExtractor.RaiseOnInvalid = false;
            // local OCR
            FExtractor.OCRMode = (TsgcAIDocumentOCRMode)cbOCRMode.SelectedIndex;
            if (FExtractor.OCRMode == TsgcAIDocumentOCRMode.domNone)
                FExtractor.OCR = null;
            else if (cbOCREngine.SelectedIndex == 1)
            {
                // native Windows OCR (Windows 10+), BCP-47 language or empty
                FWindowsOCR.Language = edLanguage.Text.Trim();
                FExtractor.OCR = FWindowsOCR;
                if (!FWindowsOCR.IsAvailable())
                    DoLog("Windows OCR is not available, check the language (BCP-47 tag like en-US, or empty) " +
                        "and that its OCR language pack is installed");
            }
            else
            {
                FTesseract.ExecutablePath = edTesseractPath.Text;
                FTesseract.Language = edLanguage.Text;
                FExtractor.OCR = FTesseract;
                if (!FTesseract.IsAvailable())
                    DoLog("Tesseract not found, check the executable path");
            }
        }
```
