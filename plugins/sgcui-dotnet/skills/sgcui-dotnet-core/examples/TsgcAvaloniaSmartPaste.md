# TsgcAvaloniaSmartPaste - Example

From the shipped demo `Editors\GalleryAvalonia\Program.cs`, trimmed to the parts that touch
`TsgcAvaloniaSmartPaste`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Globalization;
using System.IO;
using System.Linq;
using System.Threading.Tasks;
using Avalonia;
using Avalonia.Controls;
using Avalonia.Controls.ApplicationLifetimes;
using Avalonia.Layout;
using Avalonia.Media;
using Avalonia.Media.Imaging;
using Avalonia.Themes.Fluent;
using Avalonia.Threading;
using esegece.sgcEditors;
using esegece.sgcUICore;

// "Name: value" lines into the box and TsgcAvaloniaSmartPaste fills the form;
        private TsgcAvaloniaSmartPasteButton btnSmartPaste;
        private TsgcAvaloniaSmartPaste SmartPaste;
        private Control DoCreateSmartPaste()
        {
            // the form: every control has a Name (the field name) and a label
            pnlBooking = new Grid { Width = 540 };
            pnlBooking.ColumnDefinitions.Add(new ColumnDefinition { Width = new GridLength(100) });
            pnlBooking.ColumnDefinitions.Add(new ColumnDefinition { Width = new GridLength(170) });
            pnlBooking.ColumnDefinitions.Add(new ColumnDefinition { Width = new GridLength(100) });
            pnlBooking.ColumnDefinitions.Add(new ColumnDefinition { Width = new GridLength(170) });
            for (int i = 0; i < 4; i++)
                pnlBooking.RowDefinitions.Add(new RowDefinition { Height = GridLength.Auto });
            edtGuestName = new TextBox { Name = "edtGuestName" };
            DoBookingRow(0, 0, "Guest name", edtGuestName);
            edtEmail = new TextBox { Name = "edtEmail" };
            DoBookingRow(0, 2, "E-mail", edtEmail);
            cboRoom = new ComboBox { Name = "cboRoom", HorizontalAlignment = HorizontalAlignment.Stretch };
            foreach (string vRoom in new[] { "Single", "Double", "Twin", "Suite" })
                cboRoom.Items.Add(vRoom);
            cboRoom.SelectedIndex = 1;
            DoBookingRow(1, 0, "Room type", cboRoom);
            dteArrival = new CalendarDatePicker { Name = "dteArrival", SelectedDate = new DateTime(2026, 10, 14),
                HorizontalAlignment = HorizontalAlignment.Stretch };
            DoBookingRow(1, 2, "Arrival date", dteArrival);
            tmpCheckIn = new TsgcAvaloniaTimePicker { Name = "tmpCheckIn", Height = 28 };
            tmpCheckIn.ListInterval = 30;
            tmpCheckIn.Time = new TimeSpan(14, 0, 0).TotalDays;
            DoBookingRow(2, 0, "Check-in time", tmpCheckIn);
            spnGuests = new TsgcAvaloniaSpinEdit { Name = "spnGuests", Height = 28 };
            spnGuests.MinValue = 1;
            spnGuests.MaxValue = 8;
            spnGuests.Value = 1;
            DoBookingRow(2, 2, "Guests", spnGuests);
            tokRequests = new TsgcAvaloniaTokenEdit { Name = "tokRequests", Height = 56 };
            DoBookingRow(3, 0, "Requests", tokRequests);
            // the check box is an explicit field with its own description
            chkNonSmoking = new CheckBox { Name = "chkNonSmoking", Content = "Non-smoking room",
                VerticalAlignment = VerticalAlignment.Top, Margin = new Thickness(0, 0, 0, 4) };
            Grid.SetRow(chkNonSmoking, 3);
            Grid.SetColumn(chkNonSmoking, 3);
            pnlBooking.Children.Add(chkNonSmoking);
            // the three sgcEditors controls follow the theme and read-only switches
            FEditors.Add(tmpCheckIn);
            FEditors.Add(spnGuests);
            FEditors.Add(tokRequests);

            // the engine: no provider for the lines, the canned provider for the e-mail
            CannedProvider = new TsgcUIAIEventProvider();
            CannedProvider.OnRequest += CannedProviderRequest;
            SmartPaste = new TsgcAvaloniaSmartPaste { Container = pnlBooking };
            SmartPaste.Fields.Add(new TsgcUISmartPasteField { Name = "NonSmoking", Description = "Non-smoking room",
                FieldType = TsgcUISmartPasteFieldType.uspfBoolean, Control = chkNonSmoking });
            SmartPaste.OnFilled += (s, e) =>
            {
                lblPasteStatus.Text = string.Format("Smart Paste filled {0} fields. Undo puts the old values back.",
                    SmartPaste.LastValues.Count);
                DoLog(string.Format("SmartPaste.OnFilled: {0} fields", SmartPaste.LastValues.Count));
            };
            SmartPaste.OnError += (s, aError) => DoLog("SmartPaste.OnError: " + aError);

            // the paste box and the buttons, outside the form so they are no fields
            memPaste = new TextBox { AcceptsReturn = true, TextWrapping = TextWrapping.Wrap, Height = 96,
                PlaceholderText = "Paste a booking e-mail or Name: value lines here" };
            WrapPanel pnlButtons = new WrapPanel { Margin = new Thickness(0, 6, 0, 0) };
            DoPasteButton(pnlButtons, "Sample e-mail", (s, e) => DoSampleMail());
            DoPasteButton(pnlButtons, "Sample lines", (s, e) => DoSampleLines());
            DoPasteButton(pnlButtons, "Fill from text", (s, e) => DoFill());
            // the ready button pastes the clipboard text in the background
            btnSmartPaste = new TsgcAvaloniaSmartPasteButton { SmartPaste = SmartPaste,
                Margin = new Thickness(0, 0, 6, 4) };
            pnlButtons.Children.Add(btnSmartPaste);
            DoPasteButton(pnlButtons, "Undo", (s, e) => DoUndoPaste());
            chkAIProvider = new CheckBox { Content = "Canned AI provider", Margin = new Thickness(6, 0, 0, 4) };
            chkAIProvider.IsCheckedChanged += (s, e) =>
                SmartPaste.Provider = chkAIProvider.IsChecked == true ? CannedProvider : null;
            pnlButtons.Children.Add(chkAIProvider);
            lblPasteStatus = new TextBlock { Margin = new Thickness(0, 4, 0, 0), TextWrapping = TextWrapping.Wrap,
                Text = "Paste a text, or pick a sample and click Fill from text." };
            StackPanel pnlPaste = new StackPanel();
            pnlPaste.Children.Add(memPaste);
            pnlPaste.Children.Add(pnlButtons);
            pnlPaste.Children.Add(lblPasteStatus);

            DockPanel pnlBody = new DockPanel();
            DockPanel.SetDock(pnlBooking, Dock.Left);
            pnlBody.Children.Add(pnlBooking);
            pnlBody.Children.Add(pnlPaste);
            StackPanel pnlResult = new StackPanel { Margin = new Thickness(8, 4, 8, 8) };
            pnlResult.Children.Add(new TextBlock { Text = "Smart Paste: a pasted text fills the booking form",
                FontWeight = FontWeight.SemiBold, Margin = new Thickness(0, 0, 0, 6) });
            pnlResult.Children.Add(pnlBody);
            return pnlResult;
        }
```
