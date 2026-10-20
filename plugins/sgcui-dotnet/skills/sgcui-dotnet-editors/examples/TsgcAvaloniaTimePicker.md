# TsgcAvaloniaTimePicker - Example

From the shipped demo `Editors\GalleryAvalonia\Program.cs`, trimmed to the parts that touch
`TsgcAvaloniaTimePicker`. Open the demo for the whole program.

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

        private TsgcAvaloniaTimePicker tmpTime;
        private TsgcAvaloniaTimePicker tmpCheckIn;
        private void DoCreateEditors()
        {
            dtpDate = new TsgcAvaloniaDatePicker();
            dtpDate.Date = CS_TODAY;
            DoAddRow("Date", dtpDate, 28);
            tmpTime = new TsgcAvaloniaTimePicker();
            tmpTime.ListInterval = 15;
            tmpTime.Time = new TimeSpan(9, 30, 0).TotalDays;
            DoAddRow("Time", tmpTime, 28);
            dttStart = new TsgcAvaloniaDateTimePicker();
            dttStart.DateTime = CS_TODAY + new TimeSpan(18, 0, 0).TotalDays;
            DoAddRow("Date and time", dttStart, 28);
            spnQuantity = new TsgcAvaloniaSpinEdit();
            spnQuantity.MinValue = 0;
            spnQuantity.MaxValue = 100;
            spnQuantity.Units = "pcs";
            spnQuantity.Value = 3;
            DoAddRow("Quantity", spnQuantity, 28);
            rtgScore = new TsgcAvaloniaRating();
            rtgScore.Value = 3;
            DoAddRow("Score", rtgScore, 32);
            sldPrice = new TsgcAvaloniaRangeSlider();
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
            tokTags = new TsgcAvaloniaTokenEdit();
            tokTags.AddToken("Delphi");
            tokTags.AddToken("Windows");
            // the auto-complete list is a Registered feature: the Community edition never opens it
            foreach (string vItem in new[] { "Android", "Delphi", "iOS", "Linux", "macOS", "Windows", ".NET" })
                tokTags.AutoCompleteItems.Add(vItem);
            DoAddRow("Tags", tokTags, 60);

            StackPanel pnlLeft = new StackPanel();
            Grid.SetRowSpan(pnlLeft, grdEditors.RowDefinitions.Count);
            calMonth = new TsgcAvaloniaMonthCalendar { Width = 260, Height = 240, ShowWeekNumbers = true };
            calMonth.Date = CS_TODAY;
            clrAccent = new TsgcAvaloniaColorPicker { Width = 260, Height = 300, Margin = new Thickness(0, 10, 0, 0) };
            clrAccent.Parts = TsgcEditorColorParts.ecpSwatches | TsgcEditorColorParts.ecpHSV |
                TsgcEditorColorParts.ecpAlpha | TsgcEditorColorParts.ecpHex;
            clrAccent.SelectedColor = 0xFF3B82F6;
            pnlLeft.Children.Add(calMonth);
            pnlLeft.Children.Add(clrAccent);
            grdEditors.RowDefinitions.Add(new RowDefinition { Height = new GridLength(1, GridUnitType.Star) });
            Grid.SetRowSpan(pnlLeft, grdEditors.RowDefinitions.Count);
            grdEditors.Children.Add(pnlLeft);
            FEditors.Add(calMonth);
            FEditors.Add(clrAccent);

            calMonth.OnChange = s => DoLog("calendar OnChange: " + DoDate(calMonth.Date));
            calMonth.OnSelect = s => DoLog("calendar OnSelect: " + DoDate(calMonth.Date));
            calMonth.OnDisplayMonthChange = s => DoLog("calendar OnDisplayMonthChange: " +
                DateTime.FromOADate(calMonth.DisplayMonth).ToString("MMMM yyyy", CultureInfo.InvariantCulture));
            dtpDate.OnChange = s => DoLog("date OnChange: " + DoDate(dtpDate.Date));
            dtpDate.OnDropDown = s => DoLog("date OnDropDown");
            dtpDate.OnCloseUp = s => DoLog("date OnCloseUp");
            tmpTime.OnChange = s => DoLog("time OnChange: " + DateTime.FromOADate(tmpTime.Time).ToString("HH:mm"));
            tmpTime.OnDropDown = s => DoLog("time OnDropDown");
            tmpTime.OnCloseUp = s => DoLog("time OnCloseUp");
            dttStart.OnChange = s => DoLog("date time OnChange: " +
                DateTime.FromOADate(dttStart.DateTime).ToString("yyyy-MM-dd HH:mm"));
            spnQuantity.OnChange = s => DoLog("spin OnChange: " + spnQuantity.Value.ToString(CultureInfo.InvariantCulture));
            rtgScore.OnChange = s => DoLog("rating OnChange: " + rtgScore.Value.ToString(CultureInfo.InvariantCulture));
            sldPrice.OnChange = s => DoLog("slider OnChange: " + sldPrice.Value.ToString(CultureInfo.InvariantCulture) +
                " to " + sldPrice.EndValue.ToString(CultureInfo.InvariantCulture));
            sldPrice.OnChangeComplete = s => DoLog("slider OnChangeComplete");
            sldPrice.OnFormatLabel = (object s, double aValue, ref string aText) =>
                aText = "$" + aValue.ToString("0", CultureInfo.InvariantCulture);
            tokTags.OnChange = s => DoLog("tokens OnChange: " + tokTags.Tokens.Count + " chips");
            tokTags.OnTokenAdded = (s, aIndex, aText) => DoLog("OnTokenAdded: " + aText);
            tokTags.OnTokenRemoved = (s, aIndex, aText) => DoLog("OnTokenRemoved: " + aText);
            clrAccent.OnChange = s => DoLog("colour OnChange: " + clrAccent.SelectedColor.ToString("X8"));
            clrAccent.OnSelect = s => DoLog("colour OnSelect");

            DoCreateTextEditors();
        }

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
                Vert
// ... trimmed
```
