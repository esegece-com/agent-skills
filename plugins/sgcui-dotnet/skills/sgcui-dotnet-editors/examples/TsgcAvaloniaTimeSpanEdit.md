# TsgcAvaloniaTimeSpanEdit - Example

From the shipped demo `Editors\TimeSpanAvalonia\MainWindow.axaml.cs`, trimmed to the parts that touch
`TsgcAvaloniaTimeSpanEdit`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using Avalonia;
using Avalonia.Automation;
using Avalonia.Controls;
using Avalonia.Controls.ApplicationLifetimes;
using Avalonia.Input;
using Avalonia.Interactivity;
using Avalonia.Styling;
using Avalonia.Threading;
using esegece.sgcEditors;
using esegece.sgcUICore;

        private TsgcAvaloniaTimeSpanEdit[] FEdits;
        private TsgcAvaloniaTimeSpanEdit FSelected;
        internal MainWindow(string aTestFile)
        {
            FTestFile = aTestFile;
            InitializeComponent();
            FEdits = new TsgcAvaloniaTimeSpanEdit[] { edtResponse, edtResolution, edtWorked, edtLeft, edtMin, edtMax };
            edtResponse.OnChange = EditChange;
            edtResolution.OnChange = EditChange;
            edtWorked.OnChange = EditChange;
            edtLeft.OnChange = EditChange;
            edtMin.OnChange = LimitChange;
            edtMax.OnChange = LimitChange;
            FTaskTimer = new DispatcherTimer(DispatcherPriority.Normal);
            FTaskTimer.Interval = TimeSpan.FromSeconds(1);
            FTaskTimer.Tick += TaskTimerTick;
            DoUpdateLeft();
            DoSelect(edtResponse);
            Opened += WindowOpened;
            if (FTestFile != null)
            {
                WindowStartupLocation = WindowStartupLocation.Manual;
                Position = new PixelPoint(-32000, -32000);
                ShowInTaskbar = false;
                ShowActivated = false;
            }
            else
                WindowStartupLocation = WindowStartupLocation.CenterScreen;
        }

        private static string DoName(TsgcAvaloniaTimeSpanEdit aEdit)
        {
            return AutomationProperties.GetName(aEdit);
        }

        private void EditChange(object Sender)
        {
            TsgcAvaloniaTimeSpanEdit oEdit = (TsgcAvaloniaTimeSpanEdit)Sender;
            if ((oEdit == edtResolution) || (oEdit == edtWorked))
                DoUpdateLeft();
            if (lblStatus == null)
                return;
            if (oEdit == edtLeft)
                lblStatus.Text = DoSLAText();
            else
                lblStatus.Text = DoName(oEdit) + ": Value = " + oEdit.Value.ToString() + " (shown as " +
                    oEdit.Model.Text + "). " + DoSLAText();
        }

        private void EditGotFocus(object sender, FocusChangedEventArgs e)
        {
            DoSelect((TsgcAvaloniaTimeSpanEdit)sender);
        }

        private void DoSelect(TsgcAvaloniaTimeSpanEdit aEdit)
        {
            FSelected = aEdit;
            FUpdating = true;
            try
            {
                lblOptions.Text = "Options of " + DoName(aEdit);
                rbClock.IsChecked = aEdit.DisplayFormat == TsgcTimeSpanDisplayFormat.tsdClock;
                rbUnits.IsChecked = aEdit.DisplayFormat == TsgcTimeSpanDisplayFormat.tsdUnits;
                chkDays.IsChecked = (aEdit.Segments & TsgcTimeSpanSegments.tssDays) != 0;
                chkHours.IsChecked = (aEdit.Segments & TsgcTimeSpanSegments.tssHours) != 0;
                chkMinutes.IsChecked = (aEdit.Segments & TsgcTimeSpanSegments.tssMinutes) != 0;
                chkSeconds.IsChecked = (aEdit.Segments & TsgcTimeSpanSegments.tssSeconds) != 0;
                chkMilliseconds.IsChecked = (aEdit.Segments & TsgcTimeSpanSegments.tssMilliseconds) != 0;
                chkNegative.IsChecked = aEdit.AllowNegative;
                edtMin.Value = aEdit.MinValue;
                edtMax.Value = aEdit.MaxValue;
            }
            finally
            {
                FUpdating = false;
            }
        }

        private void ThemeChanged(object sender, SelectionChangedEventArgs e)
        {
            if (FEdits == null)
                return;
            TsgcUITheme vTheme = cboTheme.SelectedIndex == 3 ? TsgcUITheme.utHighContrast :
                (TsgcUITheme)cboTheme.SelectedIndex;
            foreach (TsgcAvaloniaTimeSpanEdit oEdit in FEdits)
                oEdit.Theme = vTheme;
            if (Application.Current != null)
                Application.Current.RequestedThemeVariant = vTheme == TsgcUITheme.utDark ? ThemeVariant.Dark :
                    (vTheme == TsgcUITheme.utLight ? ThemeVariant.Light : ThemeVariant.Default);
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
                DoCheck("options of First response", (rbClock.IsChecked == true) && (chkHours.IsChecked == true) &&
                    (chkMinutes.IsChecked == true) && (chkSeconds.IsChecked != true) && (chkNegative.IsChecked != true) &&
                    (edtMin.Value == TimeSpan.FromMinutes(15)) && (edtMax.Value == TimeSpan.FromHours(24)));
                chkSeconds.IsChecked = true;
                DoCheck("a segment check box adds seconds", (edtResponse.Segments ==
                    (TsgcTimeSpanSegments.tssHours | TsgcTimeSpanSegments.tssMinutes | TsgcTimeSpanSegments.tssSeconds)) &&
                    (edtResponse.Model.Text == "04:00:00"));
                chkHours.IsChecked = false;
                chkMinutes.IsChecked = false;
                chkSeconds.IsChecked = false;
                DoCheck("the last segment stays", (chkSeconds.IsChecked == true) &&
                    (edtResponse.Segments == TsgcTimeSpanSegments.tssSeconds));
                chkHours.IsChecked = true;
                chkMinutes.IsChecked = true;
                rbUnits.IsChecked = true;
                DoCheck("units display format", edtResponse.DisplayFormat == TsgcTimeSpanDisplayFormat.tsdUnits);
                edtMax.Value = TimeSpan.FromHours(2);
                DoCheck("MaxValue clamps", (edtResponse.MaxValue == TimeSpan.FromHours(2)) &&
                    (edtResponse.Value == TimeSpan.FromHours(2)));
                edtResponse.Value = TimeSpan.FromMinutes(1);
                DoCheck("MinValue clamps", edtResponse.Value == TimeSpan.FromMinutes(15));
                DoCheck("status line shows Value", lblStatus.Text.StartsWith("First response: Value = 00:15:00"));
                DoSelect(edtWorked);
                chkNegative.IsChecked = true;
                edtWorked.Value = TimeSpan.FromHours(-1);
                DoCheck("AllowNegative", edtWorked.AllowNegative && (edtWorked.Value == TimeSpan.FromHours(-1)));
                ResetClick(null, null);
                DoCheck("reset", (edtLeft.Value == TimeSpan.FromSeconds(20)) && !FTaskTimer.IsEnabled);
                cboTheme.SelectedIndex = 2;
                bool vDark = true;
                foreach (TsgcAvaloniaTimeSpanEdit oEdit in FEdits)
                    vDark = vDark && (oEdit.Theme == TsgcUITheme.utDark);
                DoCheck("dark theme", vDark);
            }
            catch (Exception E)
            {
                DoCheck("exception " + E.Message, false);
            }
            File.WriteAllLines(FTestFile, FTestLines.ToArray());
            TestResult = FFailed;
            IClassicDesktopStyleApplicationLifetime oDesktop =
                Appl
// ... trimmed
```
