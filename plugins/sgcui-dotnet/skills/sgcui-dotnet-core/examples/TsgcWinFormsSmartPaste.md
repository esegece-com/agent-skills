# TsgcWinFormsSmartPaste - Example

From the shipped demo `Editors\BookingForm\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsSmartPaste`. Open the demo for the whole program.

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

        private TsgcWinFormsSmartPaste SmartPaste;
        private TsgcWinFormsSmartPasteButton btnSmartPaste;
        private void DoCreateSmartPaste()
        {
            // the paste area, outside pnlBooking so it is never a field
            DoAddLabel(this, "Paste a booking e-mail or \"Name: value\" lines, then Fill from text or Smart Paste " +
                "(the clipboard, Ctrl+C first)", 12, 664);
            memPaste = new TextBox { Location = new Point(12, 684), Size = new Size(540, 150), Multiline = true,
                ScrollBars = ScrollBars.Vertical, Text = CS_SAMPLE_MAIL };
            Controls.Add(memPaste);
            btnSampleMail = new Button { Text = "Sample e-mail", Location = new Point(572, 684), Width = 110 };
            btnSampleMail.Click += (s, e) => memPaste.Text = CS_SAMPLE_MAIL;
            Controls.Add(btnSampleMail);
            btnSampleLines = new Button { Text = "Sample lines", Location = new Point(690, 684), Width = 110 };
            btnSampleLines.Click += (s, e) => memPaste.Text = CS_SAMPLE_LINES;
            Controls.Add(btnSampleLines);
            btnFill = new Button { Text = "Fill from text", Location = new Point(572, 716), Width = 110 };
            btnFill.Click += (s, e) => DoFillFromText();
            Controls.Add(btnFill);
            btnUndo = new Button { Text = "Undo", Location = new Point(808, 716), Width = 110 };
            btnUndo.Click += (s, e) => DoUndo();
            Controls.Add(btnUndo);
            chkAIProvider = new CheckBox { Text = "Canned AI provider (no API key)", AutoSize = true, Checked = true,
                Location = new Point(572, 750) };
            chkAIProvider.CheckedChanged += (s, e) => DoSelectProvider();
            Controls.Add(chkAIProvider);
            lblPasteStatus = new Label { Location = new Point(572, 776), Size = new Size(350, 58) };
            Controls.Add(lblPasteStatus);

            // the provider of the demo: canned answers, no LLM, no API key
            CannedProvider = new TsgcUIAIEventProvider();
            CannedProvider.OnRequest += CannedProviderRequest;
            SmartPaste = new TsgcWinFormsSmartPaste { Container = pnlBooking };
            // the sgcEditors controls without a label of their own, and the calendar
            // left out (a range calendar has one Date only, the date pickers fill the stay)
            SmartPaste.Fields.Add(new TsgcUISmartPasteField { Name = "Stay", Enabled = false, Control = calStay });
            SmartPaste.Fields.Add(new TsgcUISmartPasteField { Name = "CheckInTime",
                Description = "Check-in time, 14:00 to 22:00", Control = tmpCheckIn });
            SmartPaste.Fields.Add(new TsgcUISmartPasteField { Name = "CheckOutTime",
                Description = "Check-out time, 07:00 to 12:00", Control = tmpCheckOut });
            SmartPaste.Fields.Add(new TsgcUISmartPasteField { Name = "HotelClass",
                Description = "Hotel class, stars from 1 to 5", Control = rtgClass });
            SmartPaste.Fields.Add(new TsgcUISmartPasteField { Name = "Requests",
                Description = "Requests, a comma separated list", Control = tokRequests });
            SmartPaste.Fields.Add(new TsgcUISmartPasteField { Name = "LabelColour",
                Description = "Label colour of the booking, #RRGGBB", Control = clrLabel });
            SmartPaste.Fields.Add(new TsgcUISmartPasteField { Name = "chkNonSmoking", Description = "Non-smoking room",
                Control = chkNonSmoking });
            SmartPaste.OnFilled += (s, e) =>
            {
                DoStayFromPickers();
                lblPasteStatus.Text = string.Format("Smart Paste filled {0} fields. Undo puts the previous values back",
                    SmartPaste.LastValues.Count);
            };
            SmartPaste.OnError += (s, aError) => lblPasteStatus.Text = "Smart Paste: " + DoOneLine(aError);
            // reads the clipboard and asks the provider in a worker
            btnSmartPaste = new TsgcWinFormsSmartPasteButton { SmartPaste = SmartPaste, Location = new Point(690, 716),
                Width = 110 };
            Controls.Add(btnSmartPaste);
            DoSelectProvider();
            FormClosed += (s, e) => SmartPaste.Dispose();
        }
```
