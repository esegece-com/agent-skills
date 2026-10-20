# TsgcPDFThumbnailView - Example

From the shipped demo `PDF\PDFViewerControl\MainForm.cs`, trimmed to the parts that touch
`TsgcPDFThumbnailView`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.Drawing.Printing;
using System.IO;
using System.Windows.Forms;
using esegece.sgcPDF;

        private TsgcPDFThumbnailView FThumbnails;
        private void FormCreate()
        {
            FViewer = new TsgcPDFViewerControl();
            FViewer.Parent = pnlViewer;
            FViewer.Dock = DockStyle.Fill;
            FViewer.OnPageChange = DoPageChange;
            FViewer.OnZoomChange = DoZoomChange;
            FViewer.OnLinkClick = DoLinkClick;
            FViewer.FormFilling = true;
            FViewer.OnFieldChange = DoFieldChange;
            // interactive annotations: the tools of the "Tool" combo box add new ones,
            // "Edit annotations" selects, moves, resizes and deletes them
            FViewer.AnnotationAuthor = edtAuthor.Text;
            FViewer.OnAnnotationSelect = DoAnnotationSelect;
            FViewer.OnAnnotationAdd = DoAnnotationAdd;
            FViewer.OnAnnotationChange = DoAnnotationChange;
            FViewer.OnAnnotationDelete = DoAnnotationDelete;
            FViewer.OnPageMouseMove = DoPageMouseMove;
            FViewer.OnMeasure = DoMeasure;

            FThumbnails = new TsgcPDFThumbnailView();
            FThumbnails.Parent = tabThumbnails;
            FThumbnails.Dock = DockStyle.Fill;
            FThumbnails.Viewer = FViewer;

            FOutline = new TsgcPDFOutlineView();
            FOutline.Parent = tabBookmarks;
            FOutline.Dock = DockStyle.Fill;
            FOutline.Viewer = FViewer;

            // the annotations as a comment list, grouped by page, with their replies;
            // a click selects the annotation in the viewer
            FComments = new TsgcPDFCommentsView();
            FComments.Parent = tabComments;
            FComments.Dock = DockStyle.Fill;
            FComments.GroupByPage = true;
            FComments.ShowReplies = true;
            FComments.Viewer = FViewer;

            FUpdating = true;
            try
            {
                cboPageBox.SelectedIndex = (int)FViewer.PageBox;
                cboMeasureUnit.SelectedIndex = (int)FViewer.MeasureUnit;
                cboTool.SelectedIndex = 0;
                cboZoomMode.SelectedIndex = 1;
                cboViewMode.SelectedIndex = 1;
            }
            finally
            {
                FUpdating = false;
            }
            UpdateStatus();
            UpdateMatches();
            string[] vArgs = Environment.GetCommandLineArgs();
            if ((vArgs.Length > 1) && File.Exists(vArgs[1]))
                OpenFile(vArgs[1]);
        }
```
