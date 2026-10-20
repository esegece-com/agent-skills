# TsgcPDFViewerControl - Example

From the shipped demo `PDF\MigrateFromPdfiumViewer\MainForm.cs`, trimmed to the parts that touch
`TsgcPDFViewerControl`. Open the demo for the whole program.

```csharp
using System;
using System.Drawing;
using System.Drawing.Imaging;
using System.Drawing.Printing;
using System.IO;
using System.Windows.Forms;
using esegece.sgcPDF;

        private TsgcPDFViewerControl FViewer;
        private void FormCreate()
        {
            FOutputDir = IncludeTrailingPathDelimiter(Path.Combine(AppContext.BaseDirectory, "output"));
            FViewer = new TsgcPDFViewerControl();
            FViewer.Parent = pnlViewer;
            FViewer.Dock = DockStyle.Fill;
            // PdfiumViewer: PdfRenderer.DisplayRectangleChanged / polling PdfRenderer.Page -> OnPageChange
            FViewer.OnPageChange = DoPageChange;
            // PdfiumViewer: none, PdfiumViewer renders form fields but cannot edit them.
            // sgcPDF: the user types into text fields and toggles check boxes in the viewer
            FViewer.FormFilling = true;
            FViewer.OnFieldChange = DoFieldChange;
            // PdfiumViewer: none. sgcPDF: AnnotationTool adds notes, highlights, shapes, ink
            // and stamps with the mouse; AnnotationEditing moves, resizes and deletes them
            FViewer.AnnotationAuthor = "sgcPDF demo";
        }

        internal void OpenFile(string AFileName)
        {
            // PdfiumViewer: pdfViewer1.Document = PdfDocument.Load(AFileName)
            // sgcPDF: the viewer loads and owns the document; to share a document you load
            // yourself, assign it: FViewer.Document = vDoc (you dispose it)
            FViewer.LoadFromFile(AFileName);
            // PdfiumViewer: PdfViewer.ZoomMode = PdfViewerZoomMode.FitWidth
            FViewer.ZoomMode = TsgcPDFViewerZoomMode.zmFitWidth;
            // PdfiumViewer: PdfDocument.PageCount -> TsgcPDFViewerControl.PageCount
            // (or TsgcPDFDocument.PageCount(), a method)
            Log("Opened " + Path.GetFileName(AFileName) + ", " + sgcPDF_RTL.IntToStr(FViewer.PageCount) + " pages");
            DoPageChange(FViewer);
        }

        internal void RotateLeft()
        {
            // PdfiumViewer: PdfRenderer.RotateLeft() -> TsgcPDFViewerControl.RotateLeft()
            // (ViewRotation turns the view only, the document is not changed)
            FViewer.RotateLeft();
        }

        internal void RotateRight()
        {
            // PdfiumViewer: PdfRenderer.RotateRight() -> TsgcPDFViewerControl.RotateRight()
            FViewer.RotateRight();
        }

        internal void SetZoomPercent(double APercent)
        {
            // PdfiumViewer: PdfRenderer.Zoom is a factor (1.0 = 100%);
            // TsgcPDFViewerControl.Zoom is a percentage (100 = 100%) and sets ZoomMode to zmCustom
            FViewer.Zoom = APercent;
        }

        private void btnPrintClick(object Sender, EventArgs E)
        {
            // PdfiumViewer: using (PrintDocument d = PdfDocument.CreatePrintDocument())
            //   { PrintDialog dlg = new PrintDialog(); dlg.Document = d; if (dlg.ShowDialog() == OK) d.Print(); }
            // sgcPDF: TsgcPDFViewerControl.CreatePrintDocument() returns the same kind of
            // System.Drawing.Printing.PrintDocument, so the PdfiumViewer code stays as it is. It honours
            // the page range (all, some pages, current page), copies and collate of its PrinterSettings.
            // A shorter way: FViewer.PrintDialog(title) shows the dialog and prints in one call, and
            // FViewer.Print(from, to, title) prints without a dialog (0-based pages, -1 = last page).
            if (FViewer.PageCount == 0)
                return;
            using (PrintDocument vDoc = FViewer.CreatePrintDocument())
            using (PrintDialog vDialog = new PrintDialog())
            {
                vDoc.DocumentName = "PdfiumViewer migration sample";
                vDialog.Document = vDoc;
                vDialog.AllowSomePages = true;
                vDialog.AllowCurrentPage = true;
                vDialog.UseEXDialog = true;
                vDoc.PrinterSettings.MinimumPage = 1;
                vDoc.PrinterSettings.MaximumPage = FViewer.PageCount;
                vDoc.PrinterSettings.FromPage = 1;
                vDoc.PrinterSettings.ToPage = FViewer.PageCount;
                if (vDialog.ShowDialog(this) == DialogResult.OK)
                    vDoc.Print();
            }
        }

        private void btnPrintPreviewClick(object Sender, EventArgs E)
        {
            // PdfiumViewer: PrintPreviewDialog with PdfDocument.CreatePrintDocument()
            // sgcPDF: the same with TsgcPDFViewerControl.CreatePrintDocument()
            if (FViewer.PageCount == 0)
                return;
            using (PrintDocument vDoc = FViewer.CreatePrintDocument())
            using (PrintPreviewDialog vPreview = new PrintPreviewDialog())
            {
                vPreview.Document = vDoc;
                vPreview.Width = 900;
                vPreview.Height = 700;
                vPreview.ShowDialog(this);
            }
        }

        internal string ExtractText(int APageIndex)
        {
            // PdfiumViewer: PdfDocument.GetPdfText(page) returns the plain text of a page.
            // sgcPDF: TsgcPDFDocument.ExtractTextW(page) is the same plain text, and
            // TsgcPDFViewerControl.PageText(page) returns a TsgcPDFTextExtractor with the
            // characters and their positions (GetTextWithPositions); the user can also select
            // text with the mouse and copy it (SelectedText, CopyToClipboard)
            string vText = FViewer.Document.ExtractTextW(APageIndex);
            Log("Text of page " + sgcPDF_RTL.IntToStr(APageIndex + 1) + ": " + vText.Trim());
            TsgcPDFTextExtractor vExtractor = FViewer.PageText(APageIndex);
            if (vExtractor != null)
                Log("Characters with positions: " + sgcPDF_RTL.IntToStr(vExtractor.GetCharCount()));
            return vText;
        }
```
