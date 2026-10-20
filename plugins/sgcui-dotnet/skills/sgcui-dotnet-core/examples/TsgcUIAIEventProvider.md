# TsgcUIAIEventProvider - Example

From the shipped demo `Planner\TeamSchedulerWpf\Program.cs`, trimmed to the parts that touch
`TsgcUIAIEventProvider`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Globalization;
using System.IO;
using System.Threading.Tasks;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Controls.Primitives;
using System.Windows.Input;
using System.Windows.Threading;
using esegece.sgcPlanner;
using esegece.sgcUICore;
using PlannerDemo;

        private readonly TsgcUIAIEventProvider CannedProvider;
        public TFRMTeamScheduler(string aTestFile, string aSnapshotFile)
        {
            FTestFile = aTestFile;
            FSnapshotFile = aSnapshotFile;
            Title = "sgcPlanner TeamScheduler (WPF)";
            Width = 1200;
            Height = 840;
            FTeam = new TTeamScheduler(this, (aTestFile != null) || (aSnapshotFile != null));

            StackPanel pnlTop = new StackPanel { Orientation = Orientation.Horizontal, Margin = new Thickness(8) };
            TextBlock lblView = new TextBlock { Text = "View", VerticalAlignment = VerticalAlignment.Center,
                Margin = new Thickness(0, 0, 6, 0) };
            cboView = new ComboBox { Width = 110, Margin = new Thickness(0, 0, 8, 0) };
            btnPrior = new Button { Content = "<", Width = 32, Margin = new Thickness(0, 0, 4, 0) };
            Button btnToday = new Button { Content = "Today", Width = 64, Margin = new Thickness(0, 0, 4, 0) };
            btnNext = new Button { Content = ">", Width = 32, Margin = new Thickness(0, 0, 12, 0) };
            lblRange = new TextBlock { Width = 290, VerticalAlignment = VerticalAlignment.Center };
            chkGroup = new CheckBox { Content = "Group by resource", VerticalAlignment = VerticalAlignment.Center,
                Margin = new Thickness(0, 0, 16, 0) };
            chkDark = new CheckBox { Content = "Dark theme", VerticalAlignment = VerticalAlignment.Center };
            foreach (UIElement oChild in new UIElement[] { lblView, cboView, btnPrior, btnToday, btnNext, lblRange,
                chkGroup, chkDark })
                pnlTop.Children.Add(oChild);
            lblStatus = new TextBlock { Margin = new Thickness(8, 4, 8, 4),
                Text = "Drag on an empty slot to create a meeting, drag an event to move it." };
            FScheduler = new TsgcWpfScheduler { Data = FTeam.Data, InplaceEdit = true };

            // undo / redo, in place edit, time zones and the selected meeting
            StackPanel pnlFeatures = new StackPanel { Orientation = Orientation.Horizontal,
                Margin = new Thickness(8, 0, 8, 8) };
            btnUndo = new Button { Content = "Undo", Width = 64, Margin = new Thickness(0, 0, 4, 0) };
            btnRedo = new Button { Content = "Redo", Width = 64, Margin = new Thickness(0, 0, 12, 0) };
            // a disabled button shows its tooltip too
            ToolTipService.SetShowOnDisabled(btnUndo, true);
            ToolTipService.SetShowOnDisabled(btnRedo, true);
            TextBlock lblTimeZone = new TextBlock { Text = "Display time zone",
                VerticalAlignment = VerticalAlignment.Center, Margin = new Thickness(0, 0, 6, 0) };
            cboTimeZone = new ComboBox { Width = 100, Margin = new Thickness(0, 0, 12, 0),
                ItemsSource = new string[] { "Local", "UTC", "UTC+05:30", "UTC-05:00" }, SelectedIndex = 0 };
            TextBlock lblInplace = new TextBlock { Text = "F2 or drag to create, then type the title",
                VerticalAlignment = VerticalAlignment.Center, Margin = new Thickness(0, 0, 16, 0) };
            lblItem = new TextBlock { VerticalAlignment = VerticalAlignment.Center,
                Text = "Select a meeting to see its time zone and its reminder" };
            foreach (UIElement oChild in new UIElement[] { btnUndo, btnRedo, lblTimeZone, cboTimeZone, lblInplace,
                lblItem })
                pnlFeatures.Children.Add(oChild);
            btnUndo.Click += (s, e) => DoUndo();
            btnRedo.Click += (s, e) => DoRedo();
            cboTimeZone.SelectionChanged += (s, e) => DoTimeZoneChange();
            FScheduler.OnBeginEdit = DoBeginEdit;
            FScheduler.OnEndEdit = DoEndEdit;
            FScheduler.OnSelectionChange = Sender => DoShowItem();
            // building the sample data is not a step to undo (TTeamScheduler clears it)
            FTeam.Data.Undo.OnChange = Sender => DoUndoChange();
            DoUndoChange();
            // reminders are not a component: the host checks them from a timer
            FReminders = new TsgcPlannerReminders(FTeam.Data);
            FReminders.OnReminder = DoReminder;
            tmrReminders = new DispatcherTimer { Interval = TimeSpan.FromSeconds(15) };
            tmrReminders.Tick += (s, e) => DoReminderTimer();
            if ((aTestFile == null) && (aSnapshotFile == null))
                tmrReminders.Start();

            // Smart Paste: a meeting from a pasted text
            StackPanel pnlSmartPaste = new StackPanel { Orientation = Orientation.Horizontal,
                Margin = new Thickness(8, 0, 8, 8) };
            btnSmartPaste = new Button { Content = "Smart Paste", Width = 96, Margin = new Thickness(0, 0, 4, 0) };
            btnSampleMail = new Button { Content = "Sample e-mail", Width = 100, Margin = new Thickness(0, 0, 4, 0) };
            btnSampleLines = new Button { Content = "Sample lines", Width = 100, Margin = new Thickness(0, 0, 4, 0) };
            btnSmartPasteUndo = new Button { Content = "Undo", Width = 64, Margin = new Thickness(0, 0, 12, 0) };
            chkAIProvider = new CheckBox { Content = "Canned AI provider (no API key)",
                VerticalAlignment = VerticalAlignment.Center, Margin = new Thickness(0, 0, 16, 0) };
            TextBlock lblShortcut = new TextBlock { Text = "Ctrl+Shift+V on the scheduler pastes the clipboard too",
                VerticalAlignment = VerticalAlignment.Center };
            foreach (UIElement oChild in new UIElement[] { btnSmartPaste, btnSampleMail, btnSampleLines,
                btnSmartPasteUndo, chkAIProvider, lblShortcut })
                pnlSmartPaste.Children.Add(oChild);
            CannedProvider = new TsgcUIAIEventProvider();
            CannedProvider.OnRequest += CannedProviderRequest;
            tmrSmartPaste = new DispatcherTimer { Interval = TimeSpan.FromMilliseconds(100) };
            tmrSmartPaste.Tick += (s, e) => DoSmartPasteTimer();
            btnSmartPaste.Click += (s, e) => DoPasteMeeting(Clipboard.ContainsText() ? Clipboard.GetText() : "");
            btnSampleMail.Click += (s, e) =>
            {
                chkAIProvider.IsChecked = true;
                DoPasteMeeting(DoSampleMail());
            };
            btnSampleLines.Click += (s, e) =>
            {
                chkAIProvider.IsChecked = false;
                DoPasteMeeting(DoSampleLines());
            };
            btnSmartPasteUndo.Click += (s, e) => DoSmartPasteUndo();
            chkAIProvider.Checked += (s, e) => DoSelectProvider();
            chkAIProvider.Unchecked += (s, e) => DoSelectProvider();
            // the scheduler handles Ctrl+Shift+V itself (SmartPasteShortcut) and pastes
            // in the background; the window sees the key first and shows the result
            PreviewKeyDown += (s, e) =>
            {
                if ((e.Key == Key.V) && (Keyboard.Modifiers == (ModifierKeys.Control | ModifierKeys.Shift)) &&
                    FScheduler.IsKeyboardFocusWithin && FScheduler.SmartPasteShortcut)
                    tmrSmartPaste.Start();
                // Ctrl+Z / Ctrl+Y undo and redo the changes of the data, except while the
                // title is edited in place (the editor has its own undo) or a box has the focus
                if ((Keyboard.Modifiers == ModifierKeys.Control) && ((e.Key == Key.Z) || (e.Key == Key.Y)) &&
                    !FScheduler.SchedulerView.IsEditing() && !DoTextFocused())
                {
                    if (e.Key == Key.Z)
                        DoUndo();
                    else
                        DoRedo();
                    e.Handled = true;
             
// ... trimmed
```
