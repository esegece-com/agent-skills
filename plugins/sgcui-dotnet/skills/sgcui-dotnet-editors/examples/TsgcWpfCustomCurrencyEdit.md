# TsgcWpfCustomCurrencyEdit - Example

From the shipped demo `Editors\BindingWpf\Program.cs`, trimmed to the parts that touch
`TsgcWpfCustomCurrencyEdit`. Open the demo for the whole program.

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using System.Collections.ObjectModel;
using System.ComponentModel;
using System.Globalization;
using System.IO;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Controls.Primitives;
using System.Windows.Data;
using System.Windows.Media;
using System.Windows.Threading;
using esegece.sgcEditors;
using esegece.sgcUICore;

        public TFRMBinding(string aTestFile)
        {
            FTestFile = aTestFile;
            Title = "sgcEditors BindingWpf (MVVM)";
            Width = 1260;
            Height = 816;
            FontFamily = new FontFamily("Segoe UI");
            DataContext = FViewModel;

            DockPanel pnlRoot = new DockPanel { Margin = new Thickness(8) };
            lstBookings = new ListBox { Width = 420, DisplayMemberPath = "Summary" };
            lstBookings.SetBinding(ItemsControl.ItemsSourceProperty, new Binding("Bookings"));
            lstBookings.SetBinding(Selector.SelectedItemProperty, new Binding("SelectedBooking") { Mode = BindingMode.TwoWay });
            DockPanel.SetDock(lstBookings, Dock.Left);
            pnlRoot.Children.Add(lstBookings);
            memLog = new TextBox { Height = 120, IsReadOnly = true, VerticalScrollBarVisibility = ScrollBarVisibility.Auto,
                Margin = new Thickness(8, 8, 0, 0) };
            DockPanel.SetDock(memLog, Dock.Bottom);
            pnlRoot.Children.Add(memLog);

            // the validator and its summary, on the right
            StackPanel pnlCheck = new StackPanel { Width = 270, Margin = new Thickness(8, 0, 0, 0) };
            DockPanel.SetDock(pnlCheck, Dock.Right);
            Button btnCheck = new Button { Content = "Check booking", Padding = new Thickness(12, 2, 12, 2),
                HorizontalAlignment = HorizontalAlignment.Left };
            btnCheck.Click += (s, e) => DoValidate();
            pnlCheck.Children.Add(btnCheck);
            lblResult = new TextBlock { TextWrapping = TextWrapping.Wrap, Margin = new Thickness(0, 6, 0, 6) };
            pnlCheck.Children.Add(lblResult);
            vsmErrors = new TsgcWpfValidationSummary { Title = "Please check this booking" };
            pnlCheck.Children.Add(vsmErrors);
            pnlRoot.Children.Add(pnlCheck);

            // the editors take the current booking as their DataContext and bind to its properties
            grdEditors = new Grid { Margin = new Thickness(8, 0, 0, 0) };
            grdEditors.SetBinding(DataContextProperty, new Binding("SelectedBooking"));
            grdEditors.ColumnDefinitions.Add(new ColumnDefinition { Width = new GridLength(110) });
            grdEditors.ColumnDefinitions.Add(new ColumnDefinition { Width = new GridLength(1, GridUnitType.Star) });
            lblSummary = new TextBlock { FontWeight = FontWeights.SemiBold, TextWrapping = TextWrapping.Wrap };
            lblSummary.SetBinding(TextBlock.TextProperty, new Binding("Summary"));
            DoAddRow(grdEditors, "Booking", lblSummary, 40);
            // a standard TextBox: the view model reports an empty guest name through INotifyDataErrorInfo
            edtGuest = new TextBox { Name = "edtGuest", VerticalContentAlignment = VerticalAlignment.Center };
            edtGuest.SetBinding(TextBox.TextProperty, new Binding("Guest") { UpdateSourceTrigger = UpdateSourceTrigger.PropertyChanged });
            DoAddRow(grdEditors, "Guest", edtGuest, 28);

            // the date picker changes the date of Arrival and keeps its time, the time
            // picker changes the time and keeps the date: both bind to the same property
            dtpArrival = new TsgcWpfDatePicker { Name = "dtpArrival" };
            dtpArrival.SetBinding(TsgcWpfCustomDatePicker.DateTimeProperty, new Binding("Arrival"));
            DoAddRow(grdEditors, "Arrival date", dtpArrival, 28);
            tmpArrival = new TsgcWpfTimePicker { Name = "tmpArrival", ListInterval = 30 };
            tmpArrival.SetBinding(TsgcWpfCustomDatePicker.DateTimeProperty, new Binding("Arrival"));
            DoAddRow(grdEditors, "Arrival time", tmpArrival, 28);
            spnNights = new TsgcWpfSpinEdit { Name = "spnNights", MinValue = 1, MaxValue = 28, Units = "nights" };
            spnNights.SetBinding(TsgcWpfSpinEdit.ValueProperty, new Binding("Nights"));
            DoAddRow(grdEditors, "Nights", spnNights, 28);
            rtgScore = new TsgcWpfRating { Name = "rtgScore", Precision = TsgcEditorRatingPrecision.erpHalf };
            rtgScore.SetBinding(TsgcWpfRating.ValueProperty, new Binding("Score"));
            DoAddRow(grdEditors, "Score", rtgScore, 32);
            // RangeMode is a Registered feature: the Community edition draws one thumb and keeps EndValue
            sldBudget = new TsgcWpfRangeSlider { Name = "sldBudget", Min = 0, Max = 1000, Step = 10, LargeStep = 100, TickInterval = 100,
                TickPlacement = TsgcEditorTickPlacement.etpBottomRight, RangeMode = true, ShowValueTip = true };
            sldBudget.SetBinding(TsgcWpfRangeSlider.ValueProperty, new Binding("BudgetMin"));
            sldBudget.SetBinding(TsgcWpfRangeSlider.EndValueProperty, new Binding("BudgetMax"));
            DoAddRow(grdEditors, "Budget", sldBudget, 56);
            // the lookup takes its rows from the view model: ItemsSource, DisplayMember (the text)
            // and ValueMember (the key); SelectedValue binds two way to the code of the booking
            lkpCountry = new TsgcWpfLookupEdit { Name = "lkpCountry", DisplayMember = "Name", ValueMember = "Code",
                ShowHeader = true, DropDownRows = 6 };
            lkpCountry.Columns.Add(new TsgcLookupColumn { FieldName = "Code", Title = "Code", Width = 50 });
            lkpCountry.Columns.Add(new TsgcLookupColumn { FieldName = "Name", Title = "Country", Width = 130 });
            lkpCountry.Columns.Add(new TsgcLookupColumn { FieldName = "DialCode", Title = "Dial code", Width = 70 });
            lkpCountry.SetBinding(TsgcWpfCustomLookupEdit.ItemsSourceProperty, new Binding("Countries") { Source = FViewModel });
            lkpCountry.SetBinding(TsgcWpfCustomLookupEdit.SelectedValueProperty, new Binding("Country"));
            DoAddRow(grdEditors, "Country", lkpCountry, 28);
            curDeposit = new TsgcWpfCurrencyEdit { Name = "curDeposit", Decimals = 2, CurrencySymbol = "$", AllowNegative = false };
            curDeposit.SetBinding(TsgcWpfCustomCurrencyEdit.ValueProperty, new Binding("Deposit"));
            DoAddRow(grdEditors, "Deposit", curDeposit, 28);
            // a check group: Value, the checked channels as text, binds two way (the default) to Channels
            // of the view model, so a click writes Channels and a new Channels checks the items
            chkChannels = new TsgcWpfCheckGroup { Name = "chkChannels", Columns = 2 };
            chkChannels.Items.Add("Email", "email");
            chkChannels.Items.Add("SMS", "sms");
            chkChannels.Items.Add("Push", "push");
            chkChannels.Items.Add("Phone call", "phone");
            chkChannels.SetBinding(TsgcWpfCheckGroup.ValueProperty, new Binding("Channels") { Source = FViewModel });
            DoAddRow(grdEditors, "Confirm by", chkChannels, 56);
            // a radio group: Value, the value of the picked item, binds two way (the default) to RoomType
            // of the view model, so a click writes RoomType and a new RoomType picks the item
            rdgRoom = new TsgcWpfRadioGroup { Name = "rdgRoom", Columns = 2 };
            rdgRoom.Items.Add("Single", "SGL");
            rdgRoom.Items.Add("Double", "DBL");
            rdgRoom.Items.Add("Twin", "TWN");
            rdgRoom.Items.Add("Suite", "STE");
            rdgRoom.SetBinding(TsgcWpfRadioGroup.ValueProperty, new Binding("RoomType") { Source = FViewModel });
            DoAddRow(grdEditors, "Room type", rdgRoom, 56);
            pnlRoot.Children.Add(grdEditors);
            Content = pnlRoot;

            // the validator reads the errors of the view model from the bindings of the editors
            // and adds it
// ... trimmed
```
