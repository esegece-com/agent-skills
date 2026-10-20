# TsgcWinFormsTimePicker - Example

From the shipped demo `Editors\BookingForm\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsTimePicker`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.Drawing.Imaging;
using System.Globalization;
using System.IO;
using System.Threading.Tasks;
using System.Windows.Forms;
using esegece.sgcEditors;
using esegece.sgcUICore;

        private TsgcWinFormsTimePicker tmpCheckIn;
        private TsgcWinFormsTimePicker tmpCheckOut;
        private void DoCreateEditors()
        {
            // the booking controls sit on pnlBooking, the Container of Smart Paste;
            // every label is added right before its control, so it describes it
            pnlBooking = new Panel { Location = new Point(0, 0), Size = new Size(562, 656) };
            Controls.Add(pnlBooking);
            DoAddLabel(pnlBooking, "Stay (click the check-in day, then the check-out day)", 12, 12);
            calStay = new TsgcWinFormsMonthCalendar { Location = new Point(12, 32), Size = new Size(280, 250) };
            calStay.SelectionMode = TsgcEditorSelectionMode.esmRange;
            calStay.MinDate = CS_TODAY;
            calStay.MaxRangeDays = 28;
            calStay.GoToDate(new DateTime(2026, 10, 8).ToOADate());
            calStay.RangeStart = new DateTime(2026, 10, 8).ToOADate();
            calStay.RangeEnd = new DateTime(2026, 10, 12).ToOADate();
            pnlBooking.Controls.Add(calStay);

            DoAddLabel(pnlBooking, "Check-in (14:00 to 22:00)", 12, 296);
            tmpCheckIn = new TsgcWinFormsTimePicker { Location = new Point(12, 316), Size = new Size(130, 28) };
            tmpCheckIn.DisplayFormat = "hh:nn";
            tmpCheckIn.ListInterval = 30;
            tmpCheckIn.MinTime = new TimeSpan(14, 0, 0).TotalDays;
            tmpCheckIn.MaxTime = new TimeSpan(22, 0, 0).TotalDays;
            tmpCheckIn.Time = new TimeSpan(15, 0, 0).TotalDays;
            pnlBooking.Controls.Add(tmpCheckIn);
            DoAddLabel(pnlBooking, "Check-out (07:00 to 12:00)", 162, 296);
            tmpCheckOut = new TsgcWinFormsTimePicker { Location = new Point(162, 316), Size = new Size(130, 28) };
            tmpCheckOut.DisplayFormat = "hh:nn";
            tmpCheckOut.ListInterval = 30;
            tmpCheckOut.MinTime = new TimeSpan(7, 0, 0).TotalDays;
            tmpCheckOut.MaxTime = new TimeSpan(12, 0, 0).TotalDays;
            tmpCheckOut.Time = new TimeSpan(11, 0, 0).TotalDays;
            pnlBooking.Controls.Add(tmpCheckOut);

            DoAddLabel(pnlBooking, "Guests", 12, 356);
            // named, so Smart Paste discovers it with its label as the description
            spnGuests = new TsgcWinFormsSpinEdit { Name = "spnGuests", Location = new Point(12, 376),
                Size = new Size(130, 28) };
            spnGuests.MinValue = 1;
            spnGuests.MaxValue = 8;
            spnGuests.Units = "guests";
            spnGuests.Value = 2;
            pnlBooking.Controls.Add(spnGuests);
            DoAddLabel(pnlBooking, "Hotel class", 162, 356);
            rtgClass = new TsgcWinFormsRating { Location = new Point(162, 376), Size = new Size(130, 28) };
            rtgClass.Value = 4;
            pnlBooking.Controls.Add(rtgClass);

            DoAddLabel(pnlBooking, "Requests (type, then a comma or Enter)", 12, 416);
            tokRequests = new TsgcWinFormsTokenEdit { Location = new Point(12, 436), Size = new Size(280, 60) };
            tokRequests.MaxTokens = 6;
            tokRequests.AllowDuplicates = false;
            // the auto-complete list is a Registered feature: the Community edition never opens it
            foreach (string vItem in new[] { "Airport transfer", "Baby cot", "Breakfast", "Early check-in",
                "Late check-out", "Parking", "Pet friendly", "Quiet room", "Sea view" })
                tokRequests.AutoCompleteItems.Add(vItem);
            tokRequests.AddToken("Breakfast");
            pnlBooking.Controls.Add(tokRequests);

            DoAddLabel(pnlBooking, "Label colour", 312, 12);
            clrLabel = new TsgcWinFormsColorPicker { Location = new Point(312, 32), Size = new Size(240, 200) };
            clrLabel.Parts = TsgcEditorColorParts.ecpSwatches | TsgcEditorColorParts.ecpHex;
            clrLabel.SelectedColor = 0xFF3B82F6;
            pnlBooking.Controls.Add(clrLabel);

            // standard controls of the guest: Smart Paste fills them too
            DoAddLabel(pnlBooking, "Guest name", 312, 244);
            edtGuestName = new TextBox { Name = "edtGuestName", Location = new Point(312, 264), Width = 240 };
            pnlBooking.Controls.Add(edtGuestName);
            DoAddLabel(pnlBooking, "E-mail", 312, 294);
            edtEmail = new TextBox { Name = "edtEmail", Location = new Point(312, 314), Width = 240 };
            pnlBooking.Controls.Add(edtEmail);
            DoAddLabel(pnlBooking, "Room type", 312, 344);
            cboRoom = new ComboBox { Name = "cboRoom", Location = new Point(312, 364), Width = 115,
                DropDownStyle = ComboBoxStyle.DropDownList };
            cboRoom.Items.AddRange(new object[] { "Single", "Double", "Twin", "Suite" });
            cboRoom.SelectedIndex = 1;
            pnlBooking.Controls.Add(cboRoom);
            DoAddLabel(pnlBooking, "Check-in date", 312, 394);
            dtpArrival = new DateTimePicker { Name = "dtpArrival", Location = new Point(312, 414), Width = 115,
                Format = DateTimePickerFormat.Short };
            pnlBooking.Controls.Add(dtpArrival);
            DoAddLabel(pnlBooking, "Check-out date", 437, 394);
            dtpDeparture = new DateTimePicker { Name = "dtpDeparture", Location = new Point(437, 414), Width = 115,
                Format = DateTimePickerFormat.Short };
            pnlBooking.Controls.Add(dtpDeparture);
            chkNonSmoking = new CheckBox { Name = "chkNonSmoking", Text = "Non-smoking room", AutoSize = true,
                Location = new Point(312, 450) };
            pnlBooking.Controls.Add(chkNonSmoking);

            // the contact of the guest: a masked phone, a deposit, the country and notes
            DoAddLabel(pnlBooking, "Phone", 12, 506);
            mskPhone = new TsgcWinFormsMaskEdit { Name = "mskPhone", Location = new Point(12, 526), Size = new Size(130, 28) };
            mskPhone.EditMask = "(999) 000-0000";
            pnlBooking.Controls.Add(mskPhone);
            DoAddLabel(pnlBooking, "Deposit", 162, 506);
            curDeposit = new TsgcWinFormsCurrencyEdit { Name = "curDeposit", Location = new Point(162, 526),
                Size = new Size(130, 28) };
            curDeposit.Decimals = 2;
            curDeposit.CurrencySymbol = "$";
            curDeposit.AllowNegative = false;
            curDeposit.Value = 100m;
            pnlBooking.Controls.Add(curDeposit);
            DoAddLabel(pnlBooking, "Country", 312, 506);
            // a multi-column lookup: the code is the key, the country the text, a header row on top
            lkpCountry = new TsgcWinFormsLookupEdit { Name = "lkpCountry", Location = new Point(312, 526),
                Size = new Size(240, 28) };
            foreach (string vRow in new[] { "ES|Spain|+34", "DE|Germany|+49", "FR|France|+33", "IT|Italy|+39",
                "GB|United Kingdom|+44", "US|United States|+1" })
                lkpCountry.Items.Add(vRow);
            lkpCountry.Columns.Add(new TsgcLookupColumn { Title = "Code", Width = 50 });
            lkpCountry.Columns.Add(new TsgcLookupColumn { Title = "Country", Width = 130 });
            lkpCountry.Columns.Add(new TsgcLookupColumn { Title = "Dial code", Width = 70 });
            lkpCountry.DisplayColumn = 1;
            lkpCountry.ShowHeader = true;
            lkpCountry.DropDownRows = 6;
            pnlBooking.Controls.Add(lkpCountry);
            DoAddLabel(pnlBooking, "Notes", 12, 566);
            memNotes = new TsgcWinFormsMemo { Name = "memNotes", Location = new Point(12, 586), Size = new Size(540, 62) };
            memNotes.ShowCounter = true;
            memNotes.MaxLength = 300;
            memNotes.TextHint = "Anything the hotel should know";
            pnlBooking.Controls.Add(memNotes);
            DoPickersFr
// ... trimmed
```
