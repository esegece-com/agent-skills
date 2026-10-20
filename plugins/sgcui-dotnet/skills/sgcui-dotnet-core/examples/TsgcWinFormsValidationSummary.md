# TsgcWinFormsValidationSummary - Example

From the shipped demo `Editors\Validation\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsValidationSummary`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.Drawing.Imaging;
using System.Globalization;
using System.IO;
using System.Windows.Forms;
using esegece.sgcEditors;
using esegece.sgcUICore;

        private TsgcWinFormsValidationSummary vsmErrors;
        private void DoCreateOptions()
        {
            GroupBox grpTrigger = new GroupBox { Text = "Trigger", Location = new Point(612, 12), Size = new Size(370, 52) };
            rbManual = new RadioButton { Text = "Manual", AutoSize = true, Location = new Point(12, 22) };
            rbExit = new RadioButton { Text = "On exit", AutoSize = true, Location = new Point(110, 22), Checked = true };
            rbChange = new RadioButton { Text = "On change", AutoSize = true, Location = new Point(208, 22) };
            grpTrigger.Controls.AddRange(new Control[] { rbManual, rbExit, rbChange });
            Controls.Add(grpTrigger);
            foreach (RadioButton oRadio in new[] { rbManual, rbExit, rbChange })
                oRadio.CheckedChanged += (s, e) => DoSetTrigger();
            chkBorder = new CheckBox { Text = "Border", AutoSize = true, Checked = true, Location = new Point(612, 74) };
            chkIcon = new CheckBox { Text = "Icon", AutoSize = true, Checked = true, Location = new Point(692, 74) };
            chkIconLeft = new CheckBox { Text = "Icon on the left", AutoSize = true, Location = new Point(762, 74) };
            chkActive = new CheckBox { Text = "Active", AutoSize = true, Checked = true, Location = new Point(612, 100) };
            chkFocusFirst = new CheckBox { Text = "Focus first invalid", AutoSize = true, Checked = true,
                Location = new Point(692, 100) };
            Controls.AddRange(new Control[] { chkBorder, chkIcon, chkIconLeft, chkActive, chkFocusFirst });
            chkBorder.CheckedChanged += (s, e) => DoSetDisplay();
            chkIcon.CheckedChanged += (s, e) => DoSetDisplay();
            chkIconLeft.CheckedChanged += (s, e) => DoSetDisplay();
            chkActive.CheckedChanged += (s, e) => Validator.Active = chkActive.Checked;
            chkFocusFirst.CheckedChanged += (s, e) => Validator.FocusFirstInvalid = chkFocusFirst.Checked;

            btnValidate = new Button { Text = "Validate", Location = new Point(612, 130), Width = 110 };
            btnValidate.Click += (s, e) => DoValidate();
            btnClear = new Button { Text = "Clear errors", Location = new Point(732, 130), Width = 110 };
            btnClear.Click += (s, e) => Validator.ClearErrors();
            btnFill = new Button { Text = "Fill valid values", Location = new Point(852, 130), Width = 130 };
            btnFill.Click += (s, e) => DoFillValid();
            lblResult = new Label { Location = new Point(612, 162), Size = new Size(370, 22) };
            Controls.AddRange(new Control[] { btnValidate, btnClear, btnFill, lblResult });

            vsmErrors = new TsgcWinFormsValidationSummary { Validator = Validator, Title = "Please check these fields",
                Location = new Point(612, 188), Size = new Size(370, 170) };
            vsmErrors.OnItemClick += (s, aControl) => DoLog("OnItemClick: " + ((Control)aControl).Name);
            Controls.Add(vsmErrors);
            Controls.Add(new Label { Text = "Event log", AutoSize = true, Location = new Point(612, 368) });
            lstLog = new ListBox { Location = new Point(612, 388), Size = new Size(370, 200) };
            Controls.Add(lstLog);
        }
```
