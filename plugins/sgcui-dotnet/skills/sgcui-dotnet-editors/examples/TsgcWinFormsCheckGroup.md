# TsgcWinFormsCheckGroup - Example

From the shipped demo `Editors\DataAwareWinForms\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsCheckGroup`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Data;
using System.Drawing;
using System.Drawing.Imaging;
using System.Globalization;
using System.IO;
using System.Runtime.InteropServices;
using System.Threading;
using System.Windows.Forms;
using esegece.sgcEditors;
using esegece.sgcUICore;

        private TsgcWinFormsCheckGroup chkInterests;
        private TsgcWinFormsCheckGroup chkExtras;
        private void DoCreateEditors()
        {
            pnlEditors = new Panel { Location = new Point(0, 84), Size = new Size(640, 558) };
            Controls.Add(pnlEditors);
            edtRef = DoAdd("Reference", new TsgcWinFormsButtonEdit { Name = "edtRef" }, 16, 4, 280, 28);
            btnGuest = DoAdd("Guest", new TsgcWinFormsButtonEdit { Name = "btnGuest" }, 16, 56, 280, 28);
            btnGuest.TextHint = "Name of the guest";
            btnGuest.Buttons.Add(new TsgcEditorButton { Kind = TsgcEditorButtonKind.ebkEllipsis,
                Hint = "Pick a regular guest", ShortCut = 113 });
            btnGuest.OnButtonClick = (s, aButton) => DoPickGuest();
            mskPhone = DoAdd("Phone", new TsgcWinFormsMaskEdit { Name = "mskPhone" }, 16, 108, 280, 28);
            mskPhone.EditMask = "(999) 000-0000";
            dtpArrival = DoAdd("Arrival", new TsgcWinFormsDatePicker { Name = "dtpArrival" }, 16, 160, 280, 28);
            tmpCheckIn = DoAdd("Check-in time", new TsgcWinFormsTimePicker { Name = "tmpCheckIn" }, 16, 212, 280, 28);
            tmpCheckIn.ListInterval = 30;
            spnGuests = DoAdd("Guests", new TsgcWinFormsSpinEdit { Name = "spnGuests" }, 16, 264, 280, 28);
            spnGuests.MinValue = 1;
            spnGuests.MaxValue = 8;
            rtgStars = DoAdd("Guest rating", new TsgcWinFormsRating { Name = "rtgStars" }, 16, 316, 280, 32);

            lkpRoom = DoAdd("Room", new TsgcWinFormsLookupEdit { Name = "lkpRoom" }, 330, 4, 290, 28);
            lkpRoom.TextHint = "Choose a room";
            // the rows come from the rooms table: the name is shown, the code is the key
            lkpRoom.Columns.Add(new TsgcLookupColumn { FieldName = "Name", Title = "Room", Width = 120 });
            lkpRoom.Columns.Add(new TsgcLookupColumn { FieldName = "Beds", Title = "Beds", Width = 50,
                Alignment = TsgcEditorAlignment.ealCenter });
            lkpRoom.Columns.Add(new TsgcLookupColumn { FieldName = "View", Title = "View", Width = 90 });
            lkpRoom.ShowHeader = true;
            lkpRoom.DisplayMember = "Name";
            lkpRoom.ValueMember = "Code";
            lkpRoom.ItemsSource = tblRooms;
            sldPrice = DoAdd("Price per night", new TsgcWinFormsRangeSlider { Name = "sldPrice" }, 330, 56, 290, 56);
            sldPrice.Min = 0;
            sldPrice.Max = 500;
            sldPrice.Step = 10;
            sldPrice.LargeStep = 50;
            sldPrice.TickInterval = 50;
            sldPrice.TickPlacement = TsgcEditorTickPlacement.etpBottomRight;
            sldPrice.ShowValueTip = true;
            // RangeMode is a Registered feature: the Community edition draws one thumb
            sldPrice.RangeMode = true;
            sldPrice.OnFormatLabel = (object s, double aValue, ref string aText) =>
                aText = "$" + aValue.ToString("0", CultureInfo.InvariantCulture);
            curDeposit = DoAdd("Deposit", new TsgcWinFormsCurrencyEdit { Name = "curDeposit" }, 330, 136, 290, 28);
            curDeposit.Decimals = 2;
            curDeposit.CurrencySymbol = "$";
            curDeposit.AllowNegative = false;
            curDeposit.AllowEmpty = true;
            curDeposit.TextHint = "No deposit";
            memNotes = DoAdd("Notes", new TsgcWinFormsMemo { Name = "memNotes" }, 330, 188, 290, 96);
            memNotes.MaxLength = 200;
            memNotes.ShowCounter = true;
            memNotes.TextHint = "No notes";

            // the preferences of the guest: the values of the checked items in a string
            // column, a bit mask of the checked items in an integer column
            chkInterests = DoAdd("Interests: values in a string column",
                new TsgcWinFormsCheckGroup { Name = "chkInterests", AccessibleName = "Interests" }, 16, 376, 280, 60);
            foreach (string vItem in new[] { "Tours", "Spa", "Dining", "Sports" })
                chkInterests.Items.Add(vItem, vItem.ToLowerInvariant());
            chkInterests.Columns = 2;
            chkInterests.ValueFormat = TsgcCheckGroupValueFormat.cgvfValues;
            chkExtras = DoAdd("Extras: a bit mask in an integer column",
                new TsgcWinFormsCheckGroup { Name = "chkExtras", AccessibleName = "Extras" }, 330, 376, 290, 60);
            foreach (string vItem in new[] { "Breakfast", "Parking", "Late checkout", "Airport transfer" })
                chkExtras.Items.Add(vItem);
            chkExtras.Columns = 2;
            chkExtras.ValueFormat = TsgcCheckGroupValueFormat.cgvfInteger;

            // the room type: a radio group on the Room column of the lookup edit, the
            // Value of the picked item in a string column
            rdgRoom = DoAdd("Room type: a radio group, the Value in a string column",
                new TsgcWinFormsRadioGroup { Name = "rdgRoom", AccessibleName = "Room type" }, 16, 466, 280, 60);
            rdgRoom.Items.Add("Single", "SGL");
            rdgRoom.Items.Add("Double", "DBL");
            rdgRoom.Items.Add("Twin", "TWN");
            rdgRoom.Items.Add("Suite", "STE");
            rdgRoom.Columns = 2;
        }

        private void DoRunTest()
        {
            DoCheck("the data members are not in the Community edition",
                (typeof(TsgcWinFormsButtonEdit).GetProperty("DataField") == null) &&
                (typeof(TsgcWinFormsLookupEdit).GetProperty("DataSource") == null) &&
                (typeof(TsgcWinFormsRangeSlider).GetProperty("EndDataField") == null) &&
                (typeof(TsgcWinFormsCheckGroup).GetProperty("DataField") == null) &&
                (typeof(TsgcWinFormsRadioGroup).GetProperty("DataField") == null));
            DoCheck("the Community edition explains the limit", lblInfo.Text.StartsWith("Community edition"));
            DoCheck("the navigation and the server check are off", !btnFirst.Enabled && !btnPrior.Enabled &&
                !btnNext.Enabled && !btnLast.Enabled && !btnAdd.Enabled && !btnDelete.Enabled && !btnServer.Enabled);
            DoCheck("the grid shows the 6 bookings read-only", (grdBookings.Rows.Count == 6) && grdBookings.ReadOnly);
            DoCheck("the lookup lists the 4 rooms of ItemsSource", (lkpRoom.ItemsSource == tblRooms) &&
                (lkpRoom.Items.Count == 4));
            DoCheckText("the lookup shows the room of the key", lkpRoom.Text, "Double room");
            DoCheck("the editors are not bound", (btnGuest.Text == "") && mskPhone.IsEmpty());
            btnValidate.PerformClick();
            DoCheck("the validator: the guest and the phone are required", (Validator.ErrorCount == 2) &&
                (Validator.ErrorOf(btnGuest) == "Guest is required.") && (Validator.ErrorOf(mskPhone) == "Phone is required."));
            DoCheckText("the result names the first error", lblValid.Text, "The form: Guest is required.");
            DoTestSnapshot();
        }
```
