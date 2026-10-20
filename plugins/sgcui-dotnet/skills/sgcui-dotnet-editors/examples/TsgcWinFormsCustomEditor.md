# TsgcWinFormsCustomEditor - Example

From the shipped demo `Editors\Gallery\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsCustomEditor`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.Drawing.Imaging;
using System.Globalization;
using System.IO;
using System.Windows.Forms;
using esegece.sgcEditors;
using esegece.sgcUICore;

        private IEnumerable<TsgcWinFormsCustomEditor> Editors()
        {
            foreach (Control vControl in pnlEditors.Controls)
            {
                TsgcWinFormsCustomEditor vEditor = vControl as TsgcWinFormsCustomEditor;
                if (vEditor != null)
                    yield return vEditor;
            }
        }

        private int EditorCount()
        {
            int vResult = 0;
            foreach (TsgcWinFormsCustomEditor vEditor in Editors())
                vResult++;
            return vResult;
        }

        private void DoSetTheme(TsgcUITheme aTheme)
        {
            foreach (TsgcWinFormsCustomEditor vEditor in Editors())
                vEditor.Theme = aTheme;
            TsgcUIThemeColors vColors = sgcUICore_Theme.sgcUIThemeColors(aTheme);
            BackColor = Color.FromArgb((int)vColors.Background);
            ForeColor = Color.FromArgb((int)vColors.Text);
            memLog.BackColor = Color.FromArgb((int)vColors.Surface);
            memLog.ForeColor = ForeColor;
        }

        private void DoSetReadOnly(bool aValue)
        {
            foreach (TsgcWinFormsCustomEditor vEditor in Editors())
                vEditor.ReadOnly = aValue;
        }

        private static bool DoKey(TsgcWinFormsCustomEditor aEditor, ushort aKey)
        {
            ushort vKey = aKey;
            return aEditor.Model.KeyDown(ref vKey, TsgcEditorShiftState.None);
        }

        private void DoRunTest()
        {
            DoCheck("the gallery holds the seventeen kinds of editor, 18 editors", EditorCount() == 18);

            cboTheme.SelectedIndex = 1;
            bool vAll = true;
            foreach (TsgcWinFormsCustomEditor vEditor in Editors())
                vAll = vAll && (vEditor.Theme == TsgcUITheme.utDark);
            DoCheck("the dark theme reaches every editor", vAll);
            DoCheck("the dark theme colours the form", BackColor.GetBrightness() < 0.5f);
            cboTheme.SelectedIndex = 0;
            DoCheck("the light theme is back", calMonth.Theme == TsgcUITheme.utLight);

            int vLines = FLog.Count;
            DoKey(sldPrice, sgcEditors_Types.CS_EDITORS_KEY_RIGHT);
            DoCheck("Right moves the low thumb of the range slider one step", sldPrice.Value == 210);
            DoKey(rtgScore, sgcEditors_Types.CS_EDITORS_KEY_RIGHT);
            DoCheck("Right adds a star to the rating", rtgScore.Value == 4);
            DoKey(spnQuantity, sgcEditors_Types.CS_EDITORS_KEY_UP);
            DoCheck("Up adds one to the spin edit", spnQuantity.Value == 4);
            DoCheck("the three edits are in the event log", FLog.Count >= vLines + 3);

            chkReadOnly.Checked = true;
            vAll = true;
            foreach (TsgcWinFormsCustomEditor vEditor in Editors())
                vAll = vAll && vEditor.ReadOnly;
            DoCheck("the read-only switch reaches every editor", vAll);
            vLines = FLog.Count;
            DoKey(sldPrice, sgcEditors_Types.CS_EDITORS_KEY_RIGHT);
            DoKey(rtgScore, sgcEditors_Types.CS_EDITORS_KEY_RIGHT);
            DoKey(spnQuantity, sgcEditors_Types.CS_EDITORS_KEY_UP);
            DoCheck("read only: the slider keeps its value", sldPrice.Value == 210);
            DoCheck("read only: the rating keeps its value", rtgScore.Value == 4);
            DoCheck("read only: the spin edit keeps its value", spnQuantity.Value == 4);
            DoCheck("read only: no change is logged", FLog.Count == vLines);
            chkReadOnly.Checked = false;
            DoCheck("the read-only switch is off again", !spnQuantity.ReadOnly && !calMonth.ReadOnly);

            double vDay = new DateTime(2026, 10, 21).ToOADate();
            calMonth.GoToDate(vDay);
            DoCheck("the calendar shows October 2026",
                DateTime.FromOADate(calMonth.DisplayMonth).Month == 10);
            vLines = FLog.Count;
            DoKey(calMonth, sgcEditors_Types.CS_EDITORS_KEY_RIGHT);
            DoKey(calMonth, sgcEditors_Types.CS_EDITORS_KEY_RETURN);
            DoCheck("the keyboard selects another day of October",
                (calMonth.Date != CS_TODAY) && (DateTime.FromOADate(calMonth.Date).Month == 10));
            DoCheck("the selection is logged", FLog.Count > vLines);

            DoCheck("AddToken adds a chip", tokTags.AddToken("Android") && (tokTags.Tokens.Count == 3));
            DoCheck("the new chip is logged", FLog.Contains("OnTokenAdded: Android"));

            clrAccent.SelectedColor = 0xFF22C55E;
            DoCheck("SelectedWinFormsColor follows SelectedColor",
                clrAccent.SelectedWinFormsColor.ToArgb() == Color.FromArgb(0x22, 0xC5, 0x5E).ToArgb());

            dtpDate.DropDown();
            DoCheck("DropDown opens the calendar of the date picker", dtpDate.DroppedDown);
            dtpDate.CloseUp(false);
            DoCheck("CloseUp closes it", !dtpDate.DroppedDown);

            string vFile = Path.Combine(Path.GetTempPath(), "sgcEditors_gallery_calendar.png");
            calMonth.SaveToPNG(vFile);
            DoCheck("SaveToPNG writes a PNG file", DoIsPNG(vFile));
            File.Delete(vFile);

            DoRunTextEditorsTest();
        }
```
