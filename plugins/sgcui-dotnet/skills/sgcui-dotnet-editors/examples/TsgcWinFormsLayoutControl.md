# TsgcWinFormsLayoutControl - Example

From the shipped demo `Editors\DataFormWinForms\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsLayoutControl`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Data;
using System.Drawing;
using System.Drawing.Imaging;
using System.IO;
using System.Threading;
using System.Windows.Forms;
using esegece.sgcEditors;
using esegece.sgcUICore;
using DataFormDemo;

        private TsgcWinFormsLayoutControl layMain;
        private void DoCreateLayoutPage()
        {
            FlowLayoutPanel oBar = new FlowLayoutPanel { Dock = DockStyle.Top, Height = 36, Padding = new Padding(4) };
            DoButton(oBar, "Save layout", (s, e) => DoSaveLayout());
            DoButton(oBar, "Load layout", (s, e) => DoLoadLayout());
            DoButton(oBar, "Hide / show tags", (s, e) => DoToggleTags());
            txtJSON = new TextBox { Dock = DockStyle.Right, Width = 300, Multiline = true, ReadOnly = true,
                ScrollBars = ScrollBars.Vertical, Font = new Font("Consolas", 8.25F) };

            layMain = new TsgcWinFormsLayoutControl { Dock = DockStyle.Fill, AutoAddControls = false };
            layMain.CaptionWidth = 0;

            TsgcLayoutItem oContact = layMain.Items.AddGroup("&Contact");
            oContact.Name = "grpContact";
            edtName = new TextBox { Name = "edtName", Width = 220, Text = "Grace Kim" };
            edtEmail = new TsgcWinFormsButtonEdit { Name = "edtEmail", Width = 220 };
            spnSeats = new TsgcWinFormsSpinEdit { Name = "spnSeats", Width = 100 };
            dtpStart = new TsgcWinFormsDatePicker { Name = "dtpStart", Width = 140 };
            layMain.AddControl(edtName, "&Name", oContact);
            layMain.AddControl(edtEmail, "&E-mail", oContact);
            layMain.AddControl(spnSeats, "&Seats", oContact);
            layMain.AddControl(dtpStart, "Start &date", oContact);

            // Notes | splitter | Tags: drag the bar to resize the notes
            TsgcLayoutItem oRow = layMain.Items.AddGroup("");
            oRow.Name = "grpNotes";
            oRow.Direction = TsgcLayoutDirection.eldHorizontal;
            memNotes = new TsgcWinFormsMemo { Name = "memNotes", Height = 90 };
            lstTags = new ListBox { Name = "lstTags", Height = 90, IntegralHeight = false };
            lstTags.Items.AddRange(new object[] { "vip", "newsletter", "reseller", "trade fair" });
            TsgcWinFormsLayoutItem oNotes = layMain.AddControl(memNotes, "N&otes", oRow);
            oNotes.CaptionPosition = TsgcLayoutCaptionPosition.elcTop;
            oNotes.Width = 300;
            FSplitter = oRow.Items.Add();
            FSplitter.Kind = TsgcLayoutItemKind.elkSplitter;
            FSplitter.Name = "splNotes";
            layMain.AddControl(lstTags, "&Tags", oRow).CaptionPosition = TsgcLayoutCaptionPosition.elcTop;

            FTabs = layMain.Items.AddTabs();
            FTabs.Name = "tabsOptions";
            TsgcLayoutItem oGeneral = FTabs.Items.AddGroup("&General");
            oGeneral.Name = "pgGeneral";
            TsgcLayoutItem oDelivery = FTabs.Items.AddGroup("De&livery");
            oDelivery.Name = "pgDelivery";
            chkNews = new CheckBox { Name = "chkNews", Text = "Send the newsletter", AutoSize = true };
            cboLanguage = new ComboBox { Name = "cboLanguage", DropDownStyle = ComboBoxStyle.DropDownList, Width = 160 };
            cboLanguage.Items.AddRange(new object[] { "English", "Spanish", "German", "Arabic" });
            cboLanguage.SelectedIndex = 0;
            layMain.AddControl(chkNews, "", oGeneral);
            layMain.AddControl(cboLanguage, "Lan&guage", oGeneral);
            edtAddress = new TextBox { Name = "edtAddress", Width = 260 };
            edtCity = new TextBox { Name = "edtCity", Width = 160 };
            layMain.AddControl(edtAddress, "&Address", oDelivery);
            layMain.AddControl(edtCity, "C&ity", oDelivery);

            tabLayout.Controls.Add(layMain);
            tabLayout.Controls.Add(txtJSON);
            tabLayout.Controls.Add(oBar);
        }

        private void DoRunTest()
        {
            DoTestLayout();
#if !SGC_COMMUNITY
            DoTestCustomers();
            DoTestOrders();
#else
            DoCheck("the data form is not in the Community edition",
                typeof(TsgcWinFormsLayoutControl).Assembly.GetType("esegece.sgcEditors.TsgcWinFormsDataForm") == null);
            DoCheck("the Community edition explains the limit", lblInfo.Text.StartsWith("Community edition"));
#endif
        }
```
