# TsgcWinFormsDashboardTileLauncher - Example

From the shipped demo `Dashboard\TileLauncher\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsDashboardTileLauncher`. Open the demo for the whole program.

```csharp
using System;
using System.Drawing;
using System.Windows.Forms;
using esegece.sgcDashboard;
using esegece.sgcUICore;

        private readonly TsgcWinFormsDashboardTileLauncher Launcher;
        public TFRMTileLauncher()
        {
            Text = "sgcDashboard Tile Launcher";
            ClientSize = new Size(1000, 560);
            Panel pnlTop = new Panel { Dock = DockStyle.Top, Height = 40 };
            pnlTop.Controls.Add(new Label { Text = "Orientation:", Left = 10, Top = 12, AutoSize = true });
            cbOrientation = new ComboBox { Left = 90, Top = 8, Width = 120, DropDownStyle = ComboBoxStyle.DropDownList };
            cbOrientation.Items.AddRange(new object[] { "Horizontal", "Vertical" });
            pnlTop.Controls.Add(cbOrientation);
            pnlTop.Controls.Add(new Label { Text = "Theme:", Left = 230, Top = 12, AutoSize = true });
            cbTheme = new ComboBox { Left = 285, Top = 8, Width = 120, DropDownStyle = ComboBoxStyle.DropDownList };
            cbTheme.Items.AddRange(new object[] { "Light", "Dark" });
            pnlTop.Controls.Add(cbTheme);
            lblStatus = new Label { Dock = DockStyle.Bottom, Height = 26, Text = "Click a tile, or use the arrow keys and Enter.",
                TextAlign = ContentAlignment.MiddleLeft, Padding = new Padding(8, 0, 0, 0) };
            Launcher = new TsgcWinFormsDashboardTileLauncher { Dock = DockStyle.Fill };
            Controls.Add(Launcher);
            Controls.Add(pnlTop);
            Controls.Add(lblStatus);
            DoFill();
            Launcher.OnTileClick = OnTileClick;
            cbOrientation.SelectedIndexChanged += (s, e) => Launcher.Orientation = cbOrientation.SelectedIndex == 1 ?
                TsgcDashboardTileLauncherOrientation.dtoVertical : TsgcDashboardTileLauncherOrientation.dtoHorizontal;
            cbTheme.SelectedIndexChanged += (s, e) => Launcher.Theme = cbTheme.SelectedIndex == 1 ? TsgcUITheme.utDark :
                TsgcUITheme.utLight;
            cbOrientation.SelectedIndex = 0;
            cbTheme.SelectedIndex = 0;
        }
```
