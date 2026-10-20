# TsgcWpfDockFloatForm - Example

From the shipped demo `Navigation\DockingShellWpf\MainWindow.xaml.cs`, trimmed to the parts that touch
`TsgcWpfDockFloatForm`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Controls.Primitives;
using System.Windows.Input;
using System.Windows.Media;
using System.Windows.Threading;
using esegece.sgcNavigation;
using esegece.sgcUICore;

        private void DoRunTest()
        {
            try
            {
                DoPump();
#if !SGC_COMMUNITY
                TsgcDockPanel oExplorer = Dock.Model.FindPanel("Explorer");
                TsgcDockPanel oProps = Dock.Model.FindPanel("Properties");
                TsgcDockPanel oOutput = Dock.Model.FindPanel("Output");
                TsgcDockPanel oMain = Dock.Model.FindPanel("main.pas");
                TsgcDockPanel oAbout = Dock.Model.FindPanel("about.pas");
                if ((oExplorer == null) || (oProps == null) || (oOutput == null) || (oMain == null) || (oAbout == null))
                    throw new InvalidOperationException("the panels of the window are missing");
                // 1. the initial layout
                DoCheck("five panels", Dock.Panels.Count == 5);
                DoCheck("Explorer docked on the left", (oExplorer.State == TsgcDockPanelState.dpsDocked) &&
                    (pnlExplorer.Parent == Dock) && DoShown(pnlExplorer) && (DoLeftOf(pnlExplorer) < DoLeftOf(pnlProperties)));
                DoCheck("tree in the Explorer", (Nav.Parent == pnlExplorer) && (Nav.Mode == TsgcNavigationMode.nbmTree));
                DoCheck("Properties docked on the right", (oProps.State == TsgcDockPanelState.dpsDocked) &&
                    DoShown(pnlProperties) && (DoLeftOf(pnlProperties) > Dock.ActualWidth / 2));
                DoCheck("Output auto hidden at the bottom", (oOutput.State == TsgcDockPanelState.dpsAutoHide) &&
                    (Dock.Model.AutoHideCount(TsgcDockSide.dsBottom) == 1) && !DoShown(memOutput));
                DoCheck("two documents in one group", (oMain.Kind == TsgcDockPanelKind.dpkDocument) &&
                    (oMain.State == TsgcDockPanelState.dpsDocked) && (oMain.Group != null) && (oMain.Group == oAbout.Group));
                DoCheck("main.pas is pinned", oMain.Pinned && !oAbout.Pinned);
                DoCheck("new tab button", Dock.DocumentShowNewButton);
                // 2. the dock manager is a command source of the palette
                DoCheck("palette shortcut Ctrl+Shift+P", (Palette.ShortCut != null) && (Palette.ShortCut.Key == Key.P) &&
                    (Palette.ShortCut.Modifiers == (ModifierKeys.Control | ModifierKeys.Shift)));
                IsgcUICommandSource oSource = Dock;
                DoCheck("Window commands, one per panel", oSource.CommandCount() == Dock.Panels.Count);
                // 3. the tree opens documents
                int vCount = Dock.Panels.Count;
                for (int i = 0; i < Nav.Items.Count; i++)
                    if (Nav.Items[i].Caption == "units.pas")
                        Nav.SelectedIndex = i;
                NavSelectionChange(null);
                DoPump();
                TsgcDockPanel oDoc = Dock.Model.FindPanel("units.pas");
                DoCheck("the tree opens units.pas", (oDoc != null) && (Dock.Panels.Count == vCount + 1) &&
                    (Dock.Model.ActiveDocument == oDoc) && (oDoc.Control is TextBox) && DoShown((TextBox)oDoc.Control));
                if (oDoc == null)
                    throw new InvalidOperationException("units.pas was not opened");
                ((TextBox)oDoc.Control).AppendText(Environment.NewLine + "// edited");
                DoPump();
                DoCheck("an edit marks the document modified", oDoc.Modified && (chkModified.IsChecked == true));
                // 4. new and close
                DoClick(btnNew);
                DoPump();
                TsgcDockPanel oNew = Dock.Model.ActiveDocument;
                DoCheck("New document", (Dock.Panels.Count == vCount + 2) && (oNew != null) &&
                    (oNew.Caption == "Untitled 1") && (oNew.Kind == TsgcDockPanelKind.dpkDocument));
                DoClick(btnClose);
                DoPump();
                DoCheck("Close document", (oNew != null) && !oNew.Visible && (Dock.Model.ActiveDocument != null) &&
                    (Dock.Model.ActiveDocument != oNew));
                // 5. the Window commands of the palette
                DoCheck("palette shows a closed document again", DoPaletteRun("untitled", "Untitled 1", "Window") &&
                    (oNew != null) && oNew.Visible && (Dock.Model.ActiveDocument == oNew));
                DoCheck("palette opens the auto hidden Output", DoPaletteRun("output", "Output", "Window") &&
                    (Dock.Model.ActivePanel == oOutput) && (Dock.Model.FlyoutGroup != null));
                Dock.ClosePanel(oExplorer);
                DoPump();
                DoCheck("close the Explorer", !oExplorer.Visible && !DoShown(pnlExplorer));
                DoCheck("palette shows the Explorer again", DoPaletteRun("explorer", "Explorer", "Window") &&
                    oExplorer.Visible && (oExplorer.State == TsgcDockPanelState.dpsDocked));
                Dock.ActivatePanel(oMain);
                DoPump();
                // 6. the theme switch
                chkDark.IsChecked = true;
                DoCheck("dark theme", (Dock.Theme == TsgcUITheme.utDark) && (Nav.Theme == TsgcUITheme.utDark) &&
                    (Palette.Theme == TsgcUITheme.utDark));
                chkDark.IsChecked = false;
                DoCheck("light theme", (Dock.Theme == TsgcUITheme.utLight) && (Nav.Theme == TsgcUITheme.utLight));
                // 7. layout persistence
                string vLayout = Dock.SaveLayout();
                DoCheck("SaveLayout writes a sgcDock layout", vLayout.StartsWith("{\"format\":\"sgcDock\",\"version\":1,",
                    StringComparison.Ordinal) && vLayout.Contains("\"units.pas\""));
                DoCheck("float the Properties", Dock.FloatPanel(oProps, (int)Left + 200, (int)Top + 200));
                DoPump();
                DoCheck("Properties in a floating window", (oProps.State == TsgcDockPanelState.dpsFloating) &&
                    (Dock.Model.FloatCount == 1) && (pnlProperties.Parent != Dock) &&
                    (Window.GetWindow(pnlProperties) is TsgcWpfDockFloatForm));
                DoCheck("LoadLayout docks the Properties again", Dock.LoadLayout(vLayout) &&
                    (oProps.State == TsgcDockPanelState.dpsDocked) && (Dock.Model.FloatCount == 0));
                DoPump();
                DoCheck("Properties content back on the site", (pnlProperties.Parent == Dock) && DoShown(pnlProperties) &&
                    (Window.GetWindow(pnlProperties) == this));
                DoCheck("the layout survives a round trip", Dock.SaveLayout() == vLayout);
                Dock.Model.SetAutoHide(oOutput, false);
                DoCheck("Output docked", oOutput.State == TsgcDockPanelState.dpsDocked);
                DoClick(btnReset);
                DoPump();
                DoCheck("Reset layout auto hides the Output again", (oOutput.State == TsgcDockPanelState.dpsAutoHide) &&
                    (oExplorer.State == TsgcDockPanelState.dpsDocked) && (oProps.State == TsgcDockPanelState.dpsDocked));
                string vFile = Path.ChangeExtension(FTestFile, ".json");
                Dock.SaveLayoutToFile(vFile);
                DoCheck("layout file", File.Exists(vFile) && Dock.LoadLayoutFromFile(vFile));
                File.Delete(vFile);
                // 8. OnRestorePanel: a layout with a document this session does not have
                string vText = Dock.SaveLayout().Replace("\"units.pas\"", "\"restored.txt\"");
                vCount = Dock.Panels.Count;
                oDoc = null;
                if (Dock.LoadLayout(vText))
                    oDoc = Dock.Model.FindPanel("restored.txt");
                DoCheck("OnRestorePanel gives a restored document a text box", (oDoc != null) &&
                    (oDoc.Kind == TsgcDockPanelKind.dpkDocument) && (oDoc.Control is TextBox) &&
      
// ... trimmed
```
