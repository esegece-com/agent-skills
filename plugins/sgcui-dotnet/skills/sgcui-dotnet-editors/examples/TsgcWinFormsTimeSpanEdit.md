# TsgcWinFormsTimeSpanEdit - Example

From the shipped demo `Editors\TimeSpan\TFRMTimeSpan.cs`, trimmed to the parts that touch
`TsgcWinFormsTimeSpanEdit`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.IO;
using System.Windows.Forms;
using esegece.sgcEditors;
using esegece.sgcUICore;

        private TsgcWinFormsTimeSpanEdit[] FEdits;
        private TsgcWinFormsTimeSpanEdit FSelected;
        public TFRMTimeSpan(string aTestFile)
        {
            FTestFile = aTestFile;
            InitializeComponent();
            FEdits = new TsgcWinFormsTimeSpanEdit[] { edtResponse, edtResolution, edtWorked, edtLeft, edtMin, edtMax };
        }

        private void EditChange(object Sender)
        {
            TsgcWinFormsTimeSpanEdit oEdit = (TsgcWinFormsTimeSpanEdit)Sender;
            if ((oEdit == edtResolution) || (oEdit == edtWorked))
                DoUpdateLeft();
            if (oEdit == edtLeft)
                lblStatus.Text = DoSLAText();
            else
                lblStatus.Text = oEdit.AccessibleName + ": Value = " + oEdit.Value.ToString() + " (shown as " +
                    oEdit.Model.Text + "). " + DoSLAText();
        }

        private void EditEnter(object sender, EventArgs e)
        {
            DoSelect((TsgcWinFormsTimeSpanEdit)sender);
        }

        private void DoSelect(TsgcWinFormsTimeSpanEdit aEdit)
        {
            FSelected = aEdit;
            FUpdating = true;
            try
            {
                grpOptions.Text = "Options of " + aEdit.AccessibleName;
                rbClock.Checked = aEdit.DisplayFormat == TsgcTimeSpanDisplayFormat.tsdClock;
                rbUnits.Checked = aEdit.DisplayFormat == TsgcTimeSpanDisplayFormat.tsdUnits;
                chkDays.Checked = (aEdit.Segments & TsgcTimeSpanSegments.tssDays) != 0;
                chkHours.Checked = (aEdit.Segments & TsgcTimeSpanSegments.tssHours) != 0;
                chkMinutes.Checked = (aEdit.Segments & TsgcTimeSpanSegments.tssMinutes) != 0;
                chkSeconds.Checked = (aEdit.Segments & TsgcTimeSpanSegments.tssSeconds) != 0;
                chkMilliseconds.Checked = (aEdit.Segments & TsgcTimeSpanSegments.tssMilliseconds) != 0;
                chkNegative.Checked = aEdit.AllowNegative;
                edtMin.Value = aEdit.MinValue;
                edtMax.Value = aEdit.MaxValue;
            }
            finally
            {
                FUpdating = false;
            }
        }

        private void ThemeChanged(object sender, EventArgs e)
        {
            TsgcUITheme vTheme = cboTheme.SelectedIndex == 3 ? TsgcUITheme.utHighContrast :
                (TsgcUITheme)cboTheme.SelectedIndex;
            foreach (TsgcWinFormsTimeSpanEdit oEdit in FEdits)
                oEdit.Theme = vTheme;
            // the page follows the theme, so the captions stay readable
            if (vTheme == TsgcUITheme.utDark)
            {
                pnlMain.BackColor = Color.FromArgb(32, 32, 32);
                pnlMain.ForeColor = Color.White;
            }
            else if (vTheme == TsgcUITheme.utHighContrast)
            {
                pnlMain.BackColor = Color.Black;
                pnlMain.ForeColor = Color.White;
            }
            else
            {
                pnlMain.BackColor = SystemColors.Control;
                pnlMain.ForeColor = SystemColors.ControlText;
            }
        }

        private void DoSelfCheck()
        {
            try
            {
                DoCheck("initial values", (edtResponse.Value == new TimeSpan(4, 0, 0)) &&
                    (edtResolution.Value == new TimeSpan(2, 0, 0, 0)) && (edtWorked.Value == CS_WORKED) &&
                    (edtLeft.Value == TimeSpan.FromSeconds(20)));
                DoCheck("clock format", edtResponse.Model.Text == "04:00");
                DoCheck("units format", edtResolution.Model.Text.StartsWith("2d"));
                TaskTimerTick(null, EventArgs.Empty);
                DoCheck("the task timer adds a second", (edtWorked.Value == CS_WORKED + TimeSpan.FromSeconds(1)) &&
                    (edtLeft.Value == TimeSpan.FromSeconds(19)));
                edtWorked.Value = new TimeSpan(2, 0, 1, 0);
                DoCheck("time left below zero", (edtLeft.Value == TimeSpan.FromMinutes(-1)) &&
                    edtLeft.Model.Text.StartsWith("-"));
                DoCheck("status line says breached", lblStatus.Text.Contains("SLA breached"));
                DoSelect(edtResponse);
                DoCheck("options of First response", rbClock.Checked && chkHours.Checked && chkMinutes.Checked &&
                    !chkSeconds.Checked && !chkNegative.Checked && (edtMin.Value == TimeSpan.FromMinutes(15)) &&
                    (edtMax.Value == TimeSpan.FromHours(24)));
                chkSeconds.Checked = true;
                DoCheck("a segment check box adds seconds", (edtResponse.Segments ==
                    (TsgcTimeSpanSegments.tssHours | TsgcTimeSpanSegments.tssMinutes | TsgcTimeSpanSegments.tssSeconds)) &&
                    (edtResponse.Model.Text == "04:00:00"));
                chkHours.Checked = false;
                chkMinutes.Checked = false;
                chkSeconds.Checked = false;
                DoCheck("the last segment stays", chkSeconds.Checked &&
                    (edtResponse.Segments == TsgcTimeSpanSegments.tssSeconds));
                chkHours.Checked = true;
                chkMinutes.Checked = true;
                rbUnits.Checked = true;
                DoCheck("units display format", edtResponse.DisplayFormat == TsgcTimeSpanDisplayFormat.tsdUnits);
                edtMax.Value = TimeSpan.FromHours(2);
                DoCheck("MaxValue clamps", (edtResponse.MaxValue == TimeSpan.FromHours(2)) &&
                    (edtResponse.Value == TimeSpan.FromHours(2)));
                edtResponse.Value = TimeSpan.FromMinutes(1);
                DoCheck("MinValue clamps", edtResponse.Value == TimeSpan.FromMinutes(15));
                DoCheck("status line shows Value", lblStatus.Text.StartsWith("First response: Value = 00:15:00"));
                DoSelect(edtWorked);
                chkNegative.Checked = true;
                edtWorked.Value = TimeSpan.FromHours(-1);
                DoCheck("AllowNegative", edtWorked.AllowNegative && (edtWorked.Value == TimeSpan.FromHours(-1)));
                ResetClick(null, EventArgs.Empty);
                DoCheck("reset", (edtLeft.Value == TimeSpan.FromSeconds(20)) && !tmrTask.Enabled);
                cboTheme.SelectedIndex = 2;
                bool vDark = true;
                foreach (TsgcWinFormsTimeSpanEdit oEdit in FEdits)
                    vDark = vDark && (oEdit.Theme == TsgcUITheme.utDark);
                DoCheck("dark theme", vDark);
            }
            catch (Exception E)
            {
                DoCheck("exception " + E.Message, false);
            }
            File.WriteAllLines(FTestFile, FTestLines.ToArray());
            TestResult = FFailed;
            Close();
        }
```
