# TsgcWpfRichEdit - Example

From the shipped demo `RichEdit\EditorWpf\Program.cs`, trimmed to the parts that touch
`TsgcWpfRichEdit`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Globalization;
using System.IO;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Controls.Primitives;
using System.Windows.Input;
using System.Windows.Media;
using System.Windows.Threading;
using esegece.sgcRichEdit;
using esegece.sgcUICore;
using Microsoft.Win32;
using RichEditDemo;
using static esegece.sgcRichEdit.TsgcRichEditCommand;
using static esegece.sgcRichEdit.TsgcRichEditFormat;
using static esegece.sgcRichEdit.sgcRichEdit_Commands;

        private readonly TsgcWpfRichEdit FEditor;
        public TFRMEditor(bool aTest)
        {
            FTest = aTest;
            Title = "sgcRichEdit Editor (WPF)";
            Width = 1280;
            Height = 860;
            WindowStartupLocation = WindowStartupLocation.CenterScreen;

            FEditor = new TsgcWpfRichEdit { DocumentWidth = TRichEditDemo.CS_PAGE_WIDTH };
            FEditor.OnChange += (s) =>
            {
                FStatusDirty = true;
                DoRefreshState();
            };
            FEditor.OnSelectionChange += (s) => DoRefreshState();

            // ---------------------------------------------------------------- menu
            Menu oMenu = new Menu();
            MenuItem mnuFile = new MenuItem { Header = "_File" };
            DoMenu(mnuFile, "_New", "Ctrl+N", DoNew);
            DoMenu(mnuFile, "_Open...", "Ctrl+O", DoOpen);
            DoMenu(mnuFile, "_Save", "Ctrl+S", () => DoSave());
            DoMenu(mnuFile, "Save _As...", "", () => DoSaveAs());
            mnuFile.Items.Add(new Separator());
            DoMenu(mnuFile, "Export _DOCX...", "", () => DoExport(refDOCX));
            DoMenu(mnuFile, "Export _PDF...", "", () => DoExport(refPDF));
            DoMenu(mnuFile, "Export P_NG (first page)...", "", () => DoExport(refAuto));
            mnuFile.Items.Add(new Separator());
            DoMenu(mnuFile, "Print pre_view...", "", () => FEditor.PrintPreview("sgcRichEdit print preview"));
            DoMenu(mnuFile, "_Print", "Ctrl+P", () => FEditor.Print());
            mnuFile.Items.Add(new Separator());
            DoMenu(mnuFile, "Load the _sample", "", () =>
            {
                if (DoCanDiscard())
                    LoadSample();
            });
            DoMenu(mnuFile, "E_xit", "", Close);

            MenuItem mnuHome = new MenuItem { Header = "_Home" };
            foreach (TsgcRichEditCommand vCommand in new[] { recUndo, recRedo, recCut, recCopy, recPaste,
                recPastePlainText, recSelectAll })
                DoCommandMenu(mnuHome, vCommand);
            mnuHome.Items.Add(new Separator());
            DoMenu(mnuHome, "_Find...", "Ctrl+F", () => DoShowFindBar(false));
            DoMenu(mnuHome, "_Replace...", "Ctrl+H", () => DoShowFindBar(true));

            MenuItem mnuInsert = new MenuItem { Header = "_Insert" };
            DoMenu(mnuInsert, sgcRichCommandInfo(recInsertTable).Caption, "", DoInsertTable);
            DoMenu(mnuInsert, sgcRichCommandInfo(recInsertImage).Caption + "...", "", DoInsertImage);
            DoMenu(mnuInsert, sgcRichCommandInfo(recInsertLink).Caption, "", DoInsertLink);
            DoCommandMenu(mnuInsert, recRemoveLink);
            DoCommandMenu(mnuInsert, recPageBreak);
            mnuInsert.Items.Add(new Separator());
            foreach (TsgcRichEditCommand vCommand in new[] { recInsertRowAbove, recInsertRowBelow,
                recInsertColumnBefore, recInsertColumnAfter, recDeleteRow, recDeleteColumn, recDeleteTable,
                recMergeCells, recSplitCell })
                DoCommandMenu(mnuInsert, vCommand);

            MenuItem mnuView = new MenuItem { Header = "_View" };
            DoMenu(mnuView, "Zoom _in", "", () => SetZoom(FEditor.Zoom + 0.1));
            DoMenu(mnuView, "Zoom _out", "", () => SetZoom(FEditor.Zoom - 0.1));
            DoMenu(mnuView, "_100%", "", () => SetZoom(1));
            mnuView.Items.Add(new Separator());
            mnuWidthWindow = DoMenu(mnuView, "_Window width", "", () => DoSetWidth(0));
            mnuWidthPage = DoMenu(mnuView, "_Page width", "", () => DoSetWidth(TRichEditDemo.CS_PAGE_WIDTH));
            mnuView.Items.Add(new Separator());
            mnuDark = DoMenu(mnuView, "_Dark theme", "", () =>
            {
                mnuDark.IsChecked = !mnuDark.IsChecked;
                FEditor.Theme = mnuDark.IsChecked ? TsgcUITheme.utDark : TsgcUITheme.utLight;
            });
            mnuView.Items.Add(new Separator());
            MenuItem mnuSpelling = null;
            mnuSpelling = DoMenu(mnuView, "_Spelling", "", () =>
            {
                mnuSpelling.IsChecked = !mnuSpelling.IsChecked;
                FEditor.ShowSpelling = mnuSpelling.IsChecked;
            });
            DoLoadSpellChecker();
            oMenu.Items.Add(mnuFile);
            oMenu.Items.Add(mnuHome);
            oMenu.Items.Add(mnuInsert);
            oMenu.Items.Add(mnuView);

            // ---------------------------------------------------------------- Home toolbar
            ToolBar tbHome = new ToolBar();
            DoCommandButton(tbHome, recUndo, "Undo");
            DoCommandButton(tbHome, recRedo, "Redo");
            tbHome.Items.Add(new Separator());
            DoCommandButton(tbHome, recCut, "Cut");
            DoCommandButton(tbHome, recCopy, "Copy");
            DoCommandButton(tbHome, recPaste, "Paste");
            tbHome.Items.Add(new Separator());
            cboFont = new ComboBox { IsEditable = true, Width = 150, ToolTip = "Font name",
                ItemsSource = TRichEditDemo.FontNames };
            cboFont.SelectionChanged += (s, e) => DoFontName(cboFont.SelectedItem as string);
            cboFont.PreviewKeyDown += (s, e) =>
            {
                if (e.Key == Key.Enter)
                    DoFontName(cboFont.Text);
            };
            cboSize = new ComboBox { IsEditable = true, Width = 56, ToolTip = "Font size",
                ItemsSource = TRichEditDemo.FontSizes };
            cboSize.SelectionChanged += (s, e) => DoFontSize(cboSize.SelectedItem as string);
            cboSize.PreviewKeyDown += (s, e) =>
            {
                if (e.Key == Key.Enter)
                    DoFontSize(cboSize.Text);
            };
            tbHome.Items.Add(cboFont);
            tbHome.Items.Add(cboSize);
            DoCommandButton(tbHome, recBold, "B").FontWeight = FontWeights.Bold;
            DoCommandButton(tbHome, recItalic, "I").FontStyle = FontStyles.Italic;
            DoCommandButton(tbHome, recUnderline, "U");
            DoCommandButton(tbHome, recStrikeout, "S");
            DoCommandButton(tbHome, recSuperscript, "x" + (char)0x00B2);
            DoCommandButton(tbHome, recSubscript, "x" + (char)0x2082);
            DoColorButton(tbHome, recFontColor, "A");
            DoColorButton(tbHome, recHighlight, "H");
            DoCommandButton(tbHome, recClearFormatting, "Clear");
            tbHome.Items.Add(new Separator());
            DoCommandButton(tbHome, recAlignLeft, "Left");
            DoCommandButton(tbHome, recAlignCenter, "Center");
            DoCommandButton(tbHome, recAlignRight, "Right");
            DoCommandButton(tbHome, recAlignJustify, "Justify");
            DoCommandButton(tbHome, recLeftToRight, "LTR");
            DoCommandButton(tbHome, recRightToLeft, "RTL");
            tbHome.Items.Add(new Separator());
            DoCommandButton(tbHome, recBullets, ((char)0x2022).ToString());
            DoCommandButton(tbHome, recNumbering, "1.");
            DoCommandButton(tbHome, recOutdent, "<<");
            DoCommandButton(tbHome, recIndent, ">>");
            cboSpacing = new ComboBox { Width = 56, ToolTip = "Line spacing", ItemsSource = TRichEditDemo.LineSpacingText };
            cboSpacing.SelectionChanged += (s, e) => DoLineSpacing();
            cboStyle = new ComboBox { Width = 110, ToolTip = "Paragraph style", ItemsSource = TRichEditDemo.Styles };
            cboStyle.SelectionChanged += (s, e
// ... trimmed
```
