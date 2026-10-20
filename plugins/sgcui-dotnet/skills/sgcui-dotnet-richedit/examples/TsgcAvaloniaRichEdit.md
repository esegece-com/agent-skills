# TsgcAvaloniaRichEdit - Example

From the shipped demo `RichEdit\EditorAvalonia\Program.cs`, trimmed to the parts that touch
`TsgcAvaloniaRichEdit`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Globalization;
using System.IO;
using System.Threading.Tasks;
using Avalonia;
using Avalonia.Controls;
using Avalonia.Controls.ApplicationLifetimes;
using Avalonia.Controls.Primitives;
using Avalonia.Input;
using Avalonia.Interactivity;
using Avalonia.Layout;
using Avalonia.Media;
using Avalonia.Platform.Storage;
using Avalonia.Themes.Fluent;
using Avalonia.Threading;
using esegece.sgcRichEdit;
using esegece.sgcUICore;
using RichEditDemo;
using static esegece.sgcRichEdit.TsgcRichEditCommand;
using static esegece.sgcRichEdit.TsgcRichEditFormat;
using static esegece.sgcRichEdit.sgcRichEdit_Commands;

        private readonly TsgcAvaloniaRichEdit FEditor;
        public TFRMEditor(bool aTest)
        {
            FTest = aTest;
            Title = "sgcRichEdit Editor (Avalonia)";
            Width = 1280;
            Height = 860;
            WindowStartupLocation = WindowStartupLocation.CenterScreen;

            FEditor = new TsgcAvaloniaRichEdit { DocumentWidth = TRichEditDemo.CS_PAGE_WIDTH };
            FEditor.OnChange = (s) =>
            {
                FStatusDirty = true;
                DoRefreshState();
            };
            FEditor.OnSelectionChange = (s) => DoRefreshState();

            // ---------------------------------------------------------------- menu
            Menu oMenu = new Menu();
            MenuItem mnuFile = new MenuItem { Header = "_File" };
            DoMenu(mnuFile, "_New", "Ctrl+N", () => DoNew());
            DoMenu(mnuFile, "_Open...", "Ctrl+O", () => DoOpen());
            DoMenu(mnuFile, "_Save", "Ctrl+S", () => { _ = DoSave(); });
            DoMenu(mnuFile, "Save _As...", "", () => { _ = DoSaveAs(); });
            mnuFile.Items.Add(new Separator());
            DoMenu(mnuFile, "Export _DOCX...", "", () => DoExport(refDOCX));
            DoMenu(mnuFile, "Export _PDF...", "", () => DoExport(refPDF));
            DoMenu(mnuFile, "Export P_NG (first page)...", "", () => DoExport(refAuto));
            mnuFile.Items.Add(new Separator());
            DoMenu(mnuFile, "Print pre_view...", "", () => FEditor.PrintPreview());
            DoMenu(mnuFile, "_Print...", "Ctrl+P", () => FEditor.Print(true));
            mnuFile.Items.Add(new Separator());
            DoMenu(mnuFile, "Load the _sample", "", async () =>
            {
                if (await DoCanDiscard())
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
            DoMenu(mnuInsert, sgcRichCommandInfo(recInsertImage).Caption + "...", "", () => DoInsertImage());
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
                RequestedThemeVariant = mnuDark.IsChecked ? Avalonia.Styling.ThemeVariant.Dark :
                    Avalonia.Styling.ThemeVariant.Light;
            });
            mnuWidthWindow.ToggleType = MenuItemToggleType.CheckBox;
            mnuWidthPage.ToggleType = MenuItemToggleType.CheckBox;
            mnuDark.ToggleType = MenuItemToggleType.CheckBox;
            oMenu.Items.Add(mnuFile);
            oMenu.Items.Add(mnuHome);
            oMenu.Items.Add(mnuInsert);
            oMenu.Items.Add(mnuView);

            // ---------------------------------------------------------------- Home row
            WrapPanel pnlHome = DoBar();
            DoCommandButton(pnlHome, recUndo, "Undo");
            DoCommandButton(pnlHome, recRedo, "Redo");
            DoSeparator(pnlHome);
            DoCommandButton(pnlHome, recCut, "Cut");
            DoCommandButton(pnlHome, recCopy, "Copy");
            DoCommandButton(pnlHome, recPaste, "Paste");
            DoSeparator(pnlHome);
            cboFont = DoCombo(pnlHome, TRichEditDemo.FontNames, 150, "Font name");
            cboFont.SelectionChanged += (s, e) =>
            {
                if (!FUpdating && (cboFont.SelectedIndex >= 0))
                    DoExecute(recFontName, TRichEditDemo.TextParam((string)cboFont.SelectedItem));
            };
            cboSize = DoCombo(pnlHome, TRichEditDemo.FontSizes, 70, "Font size");
            cboSize.SelectionChanged += (s, e) => DoFontSize();
            DoCommandButton(pnlHome, recBold, "B").FontWeight = FontWeight.Bold;
            DoCommandButton(pnlHome, recItalic, "I").FontStyle = FontStyle.Italic;
            DoCommandButton(pnlHome, recUnderline, "U");
            DoCommandButton(pnlHome, recStrikeout, "S");
            DoCommandButton(pnlHome, recSuperscript, "x" + (char)0x00B2);
            DoCommandButton(pnlHome, recSubscript, "x" + (char)0x2082);
            DoColorButton(pnlHome, recFontColor, "A");
            DoColorButton(pnlHome, recHighlight, "H");
            DoCommandButton(pnlHome, recClearFormatting, "Clear");
            DoSeparator(pnlHome);
            DoCommandButton(pnlHome, recAlignLeft, "Left");
            DoCommandButton(pnlHome, recAlignCenter, "Center");
            DoCommandButton(pnlHome, recAlignRight, "Right");
            DoCommandButton(pnlHome, recAlignJustify, "Justify");
            DoCommandButton(pnlHome, recLeftToRight, "LTR");
            DoCommandButton(pnlHome, recRightToLeft, "RTL");
            DoSeparator(pnlHome);
            DoCommandButton(pnlHome, recBullets, ((char)0x2022).ToString());
            DoCommandButton(pnlHome, recNumbering, "1.");
            DoCommandButton(pnlHome, recOutdent, "<<");
            DoCommandButton(pnlHome, recIndent, ">>");
            cboSpacing = DoCombo(pnlHome, TRichEditDemo.LineSpacingText, 76, "Line spacing");
            cboSpacing.SelectionChanged += (s, e) => DoLineSpacing();
            DoSeparator(pnlHome);
            cboStyle = DoCombo(pnlHome, TRichEditDemo.Styles, 120, "Paragraph style");
            cboStyle.SelectionChanged += (s, e) =>
            {
                if (!FUpdating && (cboStyle.SelectedIndex >= 0))
                    DoExecute(recStyle, TRichEditDemo.TextParam((string)cboStyle.SelectedItem));
            };

            // ---------------------------------------------------------------- Insert row
            WrapPanel pnlInsert = DoB
// ... trimmed
```
