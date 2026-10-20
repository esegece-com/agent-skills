# TsgcWpfTimePicker - Example

From the shipped demo `Editors\GalleryWpf\Program.cs`, trimmed to the parts that touch
`TsgcWpfTimePicker`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Globalization;
using System.IO;
using System.Threading.Tasks;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Media;
using System.Windows.Media.Imaging;
using System.Windows.Threading;
using esegece.sgcEditors;
using esegece.sgcUICore;

        private TsgcWpfTimePicker tmpTime;
        private TsgcWpfTimePicker tmpCheckIn;
        private GroupBox DoCreateSmartPaste()
        {
            // the booking form is the Container of Smart Paste: its named controls
            // are the fields, the paste box and the event log are outside
            pnlBooking = new Grid { Width = 560, VerticalAlignment = VerticalAlignment.Top };
            pnlBooking.ColumnDefinitions.Add(new ColumnDefinition { Width = new GridLength(100) });
            pnlBooking.ColumnDefinitions.Add(new ColumnDefinition { Width = new GridLength(180) });
            pnlBooking.ColumnDefinitions.Add(new ColumnDefinition { Width = new GridLength(100) });
            pnlBooking.ColumnDefinitions.Add(new ColumnDefinition { Width = new GridLength(180) });
            edtGuestName = new TextBox { Name = "edtGuestName" };
            DoAddField("Guest name", edtGuestName);
            edtEmail = new TextBox { Name = "edtEmail" };
            DoAddField("E-mail", edtEmail);
            cboRoom = new ComboBox { Name = "cboRoom" };
            foreach (string vRoom in new[] { "Single", "Double", "Twin", "Suite" })
                cboRoom.Items.Add(vRoom);
            DoAddField("Room type", cboRoom);
            dteArrival = new DatePicker { Name = "dteArrival" };
            DoAddField("Arrival date", dteArrival);
            tmpCheckIn = new TsgcWpfTimePicker { Name = "tmpCheckIn" };
            tmpCheckIn.ListInterval = 15;
            tmpCheckIn.Time = new TimeSpan(12, 0, 0).TotalDays;
            DoAddField("Check-in time", tmpCheckIn);
            spnGuests = new TsgcWpfSpinEdit { Name = "spnGuests" };
            spnGuests.MinValue = 1;
            spnGuests.MaxValue = 8;
            spnGuests.Value = 1;
            DoAddField("Guests", spnGuests);
            tokRequests = new TsgcWpfTokenEdit { Name = "tokRequests" };
            DoAddField("Requests", tokRequests);
            // no label: an explicit field of SmartPaste describes it
            chkNonSmoking = new CheckBox { Name = "chkNonSmoking", Content = "Non-smoking room",
                VerticalAlignment = VerticalAlignment.Center, Margin = new Thickness(5, 0, 0, 0) };
            Grid.SetRow(chkNonSmoking, pnlBooking.RowDefinitions.Count - 1);
            Grid.SetColumn(chkNonSmoking, 2);
            Grid.SetColumnSpan(chkNonSmoking, 2);
            pnlBooking.Children.Add(chkNonSmoking);
            // the three sgcEditors take part in the theme and read-only switches
            FEditors.Add(tmpCheckIn);
            FEditors.Add(spnGuests);
            FEditors.Add(tokRequests);

            CannedProvider = new TsgcUIAIEventProvider();
            CannedProvider.OnRequest += CannedProviderRequest;
            SmartPaste = new TsgcWpfSmartPaste { Container = pnlBooking, Provider = CannedProvider };
            SmartPaste.Fields.Add(new TsgcWpfSmartPasteField { Name = "NonSmoking", Description = "Non-smoking room",
                Control = chkNonSmoking });
            SmartPaste.OnFilled += (s, e) =>
            {
                lblPasteStatus.Text = string.Format("Smart Paste: {0} fields filled", SmartPaste.LastValues.Count);
                DoLog("SmartPaste.OnFilled: " + SmartPaste.LastValues.Count + " fields");
            };
            SmartPaste.OnError += (s, aError) =>
                lblPasteStatus.Text = "Smart Paste: " + aError.Replace("\r", "").Replace("\n", " ");

            memPaste = new TextBox { Height = 116, AcceptsReturn = true, TextWrapping = TextWrapping.Wrap,
                VerticalScrollBarVisibility = ScrollBarVisibility.Auto, Margin = new Thickness(0, 0, 0, 6) };
            WrapPanel pnlPasteButtons = new WrapPanel();
            DoPasteButton(pnlPasteButtons, "Sample e-mail", (s, e) => memPaste.Text = CS_SAMPLE_MAIL);
            DoPasteButton(pnlPasteButtons, "Sample lines", (s, e) => memPaste.Text = CS_SAMPLE_LINES);
            btnFillFromText = DoPasteButton(pnlPasteButtons, "Fill from text", (s, e) => SmartPaste.Paste(memPaste.Text));
            // the button pastes the text of the clipboard, in the background
            btnSmartPaste = new TsgcWpfSmartPasteButton { SmartPaste = SmartPaste, Padding = new Thickness(10, 2, 10, 2),
                Margin = new Thickness(0, 0, 6, 6) };
            pnlPasteButtons.Children.Add(btnSmartPaste);
            btnUndoPaste = DoPasteButton(pnlPasteButtons, "Undo", (s, e) => SmartPaste.Undo());
            chkAIProvider = new CheckBox { Content = "Canned AI provider", IsChecked = true,
                VerticalAlignment = VerticalAlignment.Center, Margin = new Thickness(6, 0, 0, 6) };
            chkAIProvider.Checked += (s, e) => SmartPaste.Provider = CannedProvider;
            chkAIProvider.Unchecked += (s, e) => SmartPaste.Provider = null;
            pnlPasteButtons.Children.Add(chkAIProvider);
            lblPasteStatus = new TextBlock { Text = "Copy a text and click Smart Paste, or pick a sample",
                TextWrapping = TextWrapping.Wrap };
            StackPanel pnlPaste = new StackPanel { Margin = new Thickness(8, 0, 0, 0) };
            pnlPaste.Children.Add(memPaste);
            pnlPaste.Children.Add(pnlPasteButtons);
            pnlPaste.Children.Add(lblPasteStatus);

            DockPanel pnlSmartPaste = new DockPanel { Margin = new Thickness(4) };
            DockPanel.SetDock(pnlBooking, Dock.Left);
            pnlSmartPaste.Children.Add(pnlBooking);
            pnlSmartPaste.Children.Add(pnlPaste);
            return new GroupBox { Header = "TsgcWpfSmartPaste: paste a text, the booking form fills itself",
                Content = pnlSmartPaste, Margin = new Thickness(8, 0, 8, 8) };
        }

        private void DoCreateEditors()
        {
            dtpDate = new TsgcWpfDatePicker();
            dtpDate.Date = CS_TODAY;
            DoAddRow("Date", dtpDate, 28);
            tmpTime = new TsgcWpfTimePicker();
            tmpTime.ListInterval = 15;
            tmpTime.Time = new TimeSpan(9, 30, 0).TotalDays;
            DoAddRow("Time", tmpTime, 28);
            dttStart = new TsgcWpfDateTimePicker();
            dttStart.DateTime = CS_TODAY + new TimeSpan(18, 0, 0).TotalDays;
            DoAddRow("Date and time", dttStart, 28);
            spnQuantity = new TsgcWpfSpinEdit();
            spnQuantity.MinValue = 0;
            spnQuantity.MaxValue = 100;
            spnQuantity.Units = "pcs";
            spnQuantity.Value = 3;
            DoAddRow("Quantity", spnQuantity, 28);
            rtgScore = new TsgcWpfRating();
            rtgScore.Value = 3;
            DoAddRow("Score", rtgScore, 32);
            sldPrice = new TsgcWpfRangeSlider();
            sldPrice.Min = 0;
            sldPrice.Max = 1000;
            sldPrice.Step = 10;
            sldPrice.LargeStep = 100;
            sldPrice.TickInterval = 50;
            sldPrice.TickPlacement = TsgcEditorTickPlacement.etpBottomRight;
            sldPrice.ShowValueTip = true;
            // RangeMode is a Registered feature: the Community edition draws one thumb
            sldPrice.RangeMode = true;
            sldPrice.Value = 200;
            sldPrice.EndValue = 700;
            DoAddRow("Price range", sldPrice, 56);
            tokTags = new TsgcWpfTokenEdit();
            tokTags.AddToken("Delphi");
            tokTags.AddToken("Windows");
            // the auto-complete list is a Registered feature: the Community edition never opens it
            foreach (string vItem in new[] { "Android", "Delphi", "iOS", "Linux", "macOS", "Windows", ".NET" })
                tokTags.AutoCompleteItems.Add(vItem);
            DoAddRow("Tags", tokTags, 60);

            StackPanel pnlLeft = new StackPanel();
            Grid.SetRowSpan(
// ... trimmed
```
