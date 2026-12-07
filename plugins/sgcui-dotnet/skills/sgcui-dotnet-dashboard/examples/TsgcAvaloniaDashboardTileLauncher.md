# TsgcAvaloniaDashboardTileLauncher - Example

From the shipped demo `Dashboard\TileLauncherAvalonia\Program.cs`, trimmed to the parts that touch
`TsgcAvaloniaDashboardTileLauncher`. Open the demo for the whole program.

```csharp
using System;
using Avalonia;
using Avalonia.Controls;
using Avalonia.Controls.ApplicationLifetimes;
using Avalonia.Layout;
using Avalonia.Themes.Fluent;
using esegece.sgcDashboard;
using esegece.sgcUICore;

        private readonly TsgcAvaloniaDashboardTileLauncher FLauncher;
        public TFRMTileLauncher()
        {
            Title = "sgcDashboard Avalonia Tile Launcher";
            Width = 1000;
            Height = 560;
            StackPanel pnlTop = new StackPanel { Orientation = Orientation.Horizontal, Margin = new Thickness(8) };
            pnlTop.Children.Add(new TextBlock { Text = "Orientation:", VerticalAlignment = VerticalAlignment.Center,
                Margin = new Thickness(0, 0, 6, 0) });
            cbOrientation = new ComboBox { Width = 140, ItemsSource = new[] { "Horizontal", "Vertical" } };
            pnlTop.Children.Add(cbOrientation);
            pnlTop.Children.Add(new TextBlock { Text = "Theme:", VerticalAlignment = VerticalAlignment.Center,
                Margin = new Thickness(20, 0, 6, 0) });
            cbTheme = new ComboBox { Width = 140, ItemsSource = new[] { "Light", "Dark" } };
            pnlTop.Children.Add(cbTheme);
            lblStatus = new TextBlock { Text = "Click a tile, or use the arrow keys and Enter.",
                Margin = new Thickness(8, 5) };
            FLauncher = new TsgcAvaloniaDashboardTileLauncher();
            DockPanel pnlRoot = new DockPanel();
            DockPanel.SetDock(pnlTop, Dock.Top);
            DockPanel.SetDock(lblStatus, Dock.Bottom);
            pnlRoot.Children.Add(pnlTop);
            pnlRoot.Children.Add(lblStatus);
            pnlRoot.Children.Add(FLauncher);
            Content = pnlRoot;
            DoFill();
            FLauncher.OnTileClick = OnTileClick;
            cbOrientation.SelectionChanged += (s, e) => FLauncher.Orientation = cbOrientation.SelectedIndex == 1 ?
                TsgcDashboardTileLauncherOrientation.dtoVertical : TsgcDashboardTileLauncherOrientation.dtoHorizontal;
            cbTheme.SelectionChanged += (s, e) => FLauncher.Theme = cbTheme.SelectedIndex == 1 ? TsgcUITheme.utDark :
                TsgcUITheme.utLight;
            cbOrientation.SelectedIndex = 0;
            cbTheme.SelectedIndex = 0;
        }
```
