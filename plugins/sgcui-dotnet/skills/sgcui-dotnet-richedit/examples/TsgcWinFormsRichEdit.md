# TsgcWinFormsRichEdit - Example

From the shipped demo `RichEdit\DataBinding\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsRichEdit`. Open the demo for the whole program.

```csharp
using System;
using System.Data;
using System.Drawing;
using System.IO;
using System.Windows.Forms;
using esegece.sgcRichEdit;
using RichEditDemo;
using static esegece.sgcRichEdit.TsgcRichEditFormat;

        private readonly TsgcWinFormsRichEdit FEditor;
        public TFRMDataBinding()
        {
            Text = "sgcRichEdit DataBinding (Windows Forms)";
            AutoScaleMode = AutoScaleMode.Dpi;
            AutoScaleDimensions = new SizeF(96F, 96F);
            ClientSize = new Size(1200, 780);
            Font = new Font("Segoe UI", 9F);
            StartPosition = FormStartPosition.CenterScreen;

            FNotes = DoCreateNotes();
            bsNotes = new BindingSource { DataSource = FNotes };
            // FieldFormat must follow the row before the editor reads it: the BindingSource
            // raises PositionChanged before the field link of the editor hears the move
            bsNotes.PositionChanged += (s, e) => DoApplyRowFormat();
            bsNotes.CurrentChanged += (s, e) => DoShowStored();
            bsNotes.ListChanged += (s, e) => DoShowStored();

            BindingNavigator oNavigator = new BindingNavigator(true) { BindingSource = bsNotes, Dock = DockStyle.Top };

            Panel pnlFormat = new Panel { Dock = DockStyle.Top, Height = 38 };
            Label lblFormat = new Label { Text = "Convert this note to", AutoSize = true, Location = new Point(8, 11) };
            cboFormat = new ComboBox { DropDownStyle = ComboBoxStyle.DropDownList, Location = new Point(140, 7),
                Width = 110 };
            cboFormat.Items.AddRange(FFormatNames);
            cboFormat.SelectedIndex = 0;
            Button btnConvert = new Button { Text = "Convert", Location = new Point(258, 6), Width = 80 };
            btnConvert.Click += (s, e) => DoConvert(FFormats[cboFormat.SelectedIndex]);
            Button btnCommit = new Button { Text = "Commit", Location = new Point(346, 6), Width = 80 };
            btnCommit.Click += (s, e) => DoCommit();
            Label lblHint = new Label { AutoSize = true, Location = new Point(440, 11),
                Text = "Each note is read and written in the format of its row. Leaving the editor writes the field, " +
                    "Escape reloads it." };
            pnlFormat.Controls.AddRange(new Control[] { lblFormat, cboFormat, btnConvert, btnCommit, lblHint });

            grdNotes = new DataGridView
            {
                Dock = DockStyle.Left,
                Width = 360,
                AutoGenerateColumns = true,
                ReadOnly = true,
                AllowUserToAddRows = false,
                SelectionMode = DataGridViewSelectionMode.FullRowSelect,
                MultiSelect = false,
                RowHeadersVisible = false,
                AutoSizeColumnsMode = DataGridViewAutoSizeColumnsMode.Fill,
                DataSource = bsNotes
            };
            grdNotes.DataBindingComplete += (s, e) =>
            {
                if (grdNotes.Columns.Contains("Note"))
                    grdNotes.Columns["Note"].Visible = false;
            };

            // the editor follows the Note column of the current row
            DoApplyRowFormat();
            FEditor = new TsgcWinFormsRichEdit { Dock = DockStyle.Fill, FieldFormat = DoRowFormat() };
            FEditor.DataSource = bsNotes;
            FEditor.DataField = "Note";
            FEditor.OnChange += (s, e) => DoStatus();
            // the control writes the field on Leave and clears Modified; DoCommit also refreshes the
            // stored view
            FEditor.Leave += (s, e) => DoCommit();

            txtStored = new TextBox
            {
                Dock = DockStyle.Bottom,
                Height = 180,
                Multiline = true,
                ReadOnly = true,
                ScrollBars = ScrollBars.Both,
                WordWrap = false,
                Font = new Font("Consolas", 9F)
            };
            Label lblStored = new Label { Dock = DockStyle.Bottom, Height = 22, TextAlign = ContentAlignment.MiddleLeft,
                Text = " The Note field as it is stored (read only)" };
            lblStatus = new Label { Dock = DockStyle.Bottom, Height = 24, TextAlign = ContentAlignment.MiddleLeft };

            Panel pnlRight = new Panel { Dock = DockStyle.Fill };
            // docking runs from the last control added to the first
            pnlRight.Controls.Add(FEditor);
            pnlRight.Controls.Add(lblStored);
            pnlRight.Controls.Add(txtStored);
            Controls.Add(pnlRight);
            Controls.Add(new Splitter { Dock = DockStyle.Left });
            Controls.Add(grdNotes);
            Controls.Add(pnlFormat);
            Controls.Add(oNavigator);
            Controls.Add(lblStatus);
            DoShowStored();
            DoStatus();
        }
```
