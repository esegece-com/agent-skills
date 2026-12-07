---
name: sgcui-dotnet-maps
description: Use for the eSeGeCe sgcMaps controls in C# or .NET (WinForms, WPF, Avalonia): map control, geocoding, directions, places, elevation and time zone services, route calculation, and offline routing and geocoding.
compatibility: Requires .NET 8 to 10 or .NET Framework 4.7.2 on Windows for the WinForms and WPF controls, .NET 8 to 10 with Avalonia 12 for the Avalonia controls; the models also target .NET Standard 2.0 and .NET 6. A valid eSeGeCe license is required.
metadata:
  author: eSeGeCe
  version: "2026.11.0"
  product: sgcUI .NET
---

# sgcMaps .NET

sgcMaps is a native map control for Windows Forms, WPF and Avalonia. It draws
raster and vector tiles from online providers, your own tile server, OGC
services or files on disk, and puts markers, lines, polygons and heatmaps on
top. One engine, `MapView`, does the work; the three controls host it, and the
service classes add geocoding, routing, places, elevation and time zones.

## When to use this skill

- Show a map with markers, routes and shapes in a WinForms, WPF or Avalonia window
- Pick a tile provider (OpenStreetMap, Esri, CARTO, MapTiler, Thunderforest,
  Stadia) or a URL template, with a disk cache
- Bind the markers to an `ObservableCollection` in a view model (WPF, Avalonia)
- Move markers from a live feed without freezing the UI
- Add WMS or WMTS layers, read MBTiles and PMTiles, import shapefiles and WKT
- Geocode an address or calculate a route with `async` calls
- Render a map to PNG with no window (`esegece.sgcMaps.Rendering`)

To put a map into a dashboard tile load `sgcui-dotnet-dashboard` (the map tile
is WinForms only). For a report or PDF around the map image load
`sgcui-dotnet-reports` or `sgcui-dotnet-pdf`.

## Install

Add the package of your host; it brings the engine and the model with it.

| Package | For | Target frameworks |
| --- | --- | --- |
| `esegece.sgcMaps.WinForms` | `SgcMapControl` on a form | net8.0-windows, net9.0-windows, net10.0-windows |
| `esegece.sgcMaps.Wpf` | `TsgcWpfMap` | net8.0-windows, net9.0-windows, net10.0-windows |
| `esegece.sgcMaps.Avalonia` | `TsgcAvaloniaMap` (Avalonia 12) | net8.0, net9.0, net10.0 |
| `esegece.sgcMaps.Rendering` | `MapView` with no window, PNG output | net8.0, net9.0, net10.0 |
| `esegece.sgcMaps.Offline` | Offline routing and geocoding, OSM files | net8.0, net9.0, net10.0 |
| `esegece.sgcMaps` | Model, formats, tile downloader, online services | net8.0, net9.0, net10.0 |

```
dotnet add package esegece.sgcMaps.Wpf
```

The Community ids add `.Community` (`esegece.sgcMaps.Wpf.Community`). The
Community edition leaves out the offline pack: the tile downloader, the
MBTiles and PMTiles tile sources, and the whole `esegece.sgcMaps.Offline`
package are Registered only. WMS, WMTS, shapefiles, WKT and all three controls
are in both editions. There is no .NET Framework build.

XAML namespace for WPF and Avalonia: `xmlns:sgc="https://www.esegece.com/sgcui"`.
The classes are in `esegece.sgcMaps`; only the WinForms control lives in
`esegece.sgcMaps.WinForms`. An Avalonia app also adds `Avalonia.Desktop` and a
theme package such as `Avalonia.Themes.Fluent`.

## Before you start, ask the developer

1. **Which host?** WinForms (`SgcMapControl`), WPF (`TsgcWpfMap`) or
   Avalonia (`TsgcAvaloniaMap`, also Linux and macOS). Marker binding through
   `ItemsSource` is WPF and Avalonia only.
2. **Which tiles, under which terms?** tile.openstreetmap.org allows
   interactive viewing only. MapTiler, Thunderforest and Stadia need an API
   key. Production apps usually want a commercial provider or their own server.
3. **Online or offline?** Offline data (MBTiles, PMTiles, tile downloader,
   offline router and geocoder) needs the Registered edition.
4. **Which .NET version?** .NET 8, 9 or 10.
5. **Which geocoding or routing provider?** The defaults (Nominatim, the OSRM
   demo server) need no key but allow about one request per second.

## Components in this skill

| Class | Use it for |
| --- | --- |
| `SgcMapControl` / `TsgcWpfMap` / `TsgcAvaloniaMap` | The map control: `Layers`, `Markers`, `Polylines`, events |
| `MapView` | The engine in the control's `Map` property: `AddMarker`, `AddPolyline`, `FitToMarkers`, `RenderToPng` |
| `Layer`, `MapProviders` | A tile layer and the provider presets (`MapProviders.ApplyProvider`) |
| `Marker`, `Polyline`, `Polygon`, `Circle`, `Rectangle`, `Label`, `Heatmap` | The overlays |
| `Geocoder`, `Directions`, `Places`, `Elevation`, `MapTimeZone` | Online services, `esegece.sgcMaps.Services` |
| `RouteCalculator` | Waypoint markers plus the route line |
| `ShapefileFormat`, `WktFormat`, `GeoJsonFormat`, `GpxFormat`, `KmlFormat` | Import and export |
| `OfflineRouter`, `OfflineGeocoder` | Offline services, `esegece.sgcMaps.Offline` (Registered) |

## Quickstart, WinForms

```csharp
using System;
using System.IO;
using System.Windows.Forms;
using esegece.sgcMaps;
using esegece.sgcMaps.WinForms;

namespace MapsDemo
{
    public sealed class TMapForm : Form
    {
        private readonly SgcMapControl FMap = new SgcMapControl { Dock = DockStyle.Fill };

        public TMapForm()
        {
            Text = "Map";
            Width = 1000;
            Height = 700;
            Controls.Add(FMap);

            // base layer from a built-in provider, cached on disk
            Layer oLayer = FMap.Layers.Add();
            oLayer.Name = "OpenStreetMap";
            oLayer.Provider = TileProvider.OpenStreetMap;
            MapProviders.ApplyProvider(oLayer); // TileSourceType, UrlTemplate, MaxZoom, Attribution
            oLayer.CacheFolder = Path.Combine(AppContext.BaseDirectory, "tile_cache");

            FMap.CenterLatitude = 41.3874;
            FMap.CenterLongitude = 2.1686;
            FMap.Zoom = 12;
            Marker oMarker = FMap.Map.AddMarker(41.4036, 2.1744, "Sagrada Familia", "Warehouse A");
            oMarker.Draggable = true;

            FMap.MapClick += (s, e) => FMap.Map.AddMarker(e.Latitude, e.Longitude, $"{e.Latitude:F5}, {e.Longitude:F5}");
            FMap.MarkerDragEnd += (s, e) => Text = $"Dropped at {e.Item.Latitude:F5}, {e.Item.Longitude:F5}";
            // once per failing tile, on the UI thread
            FMap.TileError += (s, e) => Text = $"{e.Layer.Name} {e.Zoom}/{e.X}/{e.Y}: {e.Error}";
        }
    }
}
```

Start it with `Application.Run(new TMapForm())`.

## Quickstart, WPF

```xml
<Window x:Class="MapsDemo.TMapWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:sgc="https://www.esegece.com/sgcui"
        Title="Map" Width="1000" Height="700">
  <sgc:TsgcWpfMap x:Name="MainMap" CenterLatitude="40.4168" CenterLongitude="-3.7038" Zoom="14">
    <sgc:TsgcWpfMap.Layers>
      <sgc:Layer Name="OpenStreetMap" Provider="OpenStreetMap" />
    </sgc:TsgcWpfMap.Layers>
    <sgc:TsgcWpfMap.Markers>
      <sgc:Marker Latitude="40.4168" Longitude="-3.7038" PopupText="Puerta del Sol"
                  TooltipText="Drag me" Draggable="True" Color="#FFE53935" />
    </sgc:TsgcWpfMap.Markers>
  </sgc:TsgcWpfMap>
</Window>
```

```csharp
using System;
using System.IO;
using System.Windows;
using esegece.sgcMaps;

namespace MapsDemo
{
    public partial class TMapWindow : Window
    {
        public TMapWindow()
        {
            InitializeComponent();
            MainMap.Layers[0].CacheFolder = Path.Combine(AppContext.BaseDirectory, "tile_cache");
            // esegece.sgcMaps.Polyline, not System.Windows.Shapes.Polyline
            esegece.sgcMaps.Polyline oLine = MainMap.Map.AddPolyline();
            oLine.AddPoint(40.4168, -3.7038);
            oLine.AddPoint(40.4153, -3.6844);
            oLine.Color = MapColors.Blue;
            oLine.Width = 4;
            MainMap.MapClick += (s, e) => Title = $"Click at {e.Latitude:F5}, {e.Longitude:F5}";
        }
    }
}
```

`CenterLatitude`, `CenterLongitude`, `Zoom` and `Bearing` are dependency
properties that bind two way by default.

## Quickstart, Avalonia

```xml
<Window xmlns="https://github.com/avaloniaui"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:sgc="https://www.esegece.com/sgcui"
        x:Class="MapsDemo.TMapWindowAvalonia"
        Title="Map" Width="1000" Height="700">
  <sgc:TsgcAvaloniaMap x:Name="MainMap" CenterLatitude="40.4168" CenterLongitude="-3.7038" Zoom="14">
    <sgc:TsgcAvaloniaMap.Layers>
      <sgc:Layer Name="OpenStreetMap" Provider="OpenStreetMap" />
    </sgc:TsgcAvaloniaMap.Layers>
  </sgc:TsgcAvaloniaMap>
</Window>
```

```csharp
using System;
using System.IO;
using Avalonia.Controls;
using esegece.sgcMaps;

namespace MapsDemo
{
    public partial class TMapWindowAvalonia : Window
    {
        public TMapWindowAvalonia()
        {
            InitializeComponent();
            MainMap.Layers[0].CacheFolder = Path.Combine(AppContext.BaseDirectory, "tile_cache");
            Marker oMarker = MainMap.Map.AddMarker(40.4168, -3.7038, "Puerta del Sol", "Drag me");
            oMarker.Draggable = true;
            MainMap.MarkerDragEnd += (s, e) => Title = $"Dropped at {e.Item.Latitude:F5}, {e.Item.Longitude:F5}";
        }
    }
}
```

The application class adds `FluentTheme` and starts with
`AppBuilder.Configure<TApp>().UsePlatformDetect().StartWithClassicDesktopLifetime(args)`,
as any Avalonia app. On Linux the map needs `libfontconfig`, which Avalonia
needs anyway.

## Live positions: markers bound to a view model

WPF and Avalonia create one marker per item of `ItemsSource` and keep them in
step: an item added, removed or changed (`INotifyPropertyChanged`) adds,
removes or moves its marker, and a marker the user drags writes its position
back. The collection and the items must change on the UI thread, so a feed
read on a worker thread posts its changes:

```csharp
using System;
using System.Collections.ObjectModel;
using System.ComponentModel;
using System.Runtime.CompilerServices;
using System.Threading;
using System.Threading.Tasks;

namespace MapsDemo
{
    public sealed class TVehicle : INotifyPropertyChanged
    {
        private double FLat;
        private double FLon;
        public event PropertyChangedEventHandler PropertyChanged;
        public string Name { get; set; } = "";
        public double Lat { get => FLat; set { FLat = value; DoChanged(); } }
        public double Lon { get => FLon; set { FLon = value; DoChanged(); } }
        private void DoChanged([CallerMemberName] string aName = "") =>
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(aName));
    }

    public sealed class TFleetViewModel
    {
        public ObservableCollection<TVehicle> Vehicles { get; } = new ObservableCollection<TVehicle>
        {
            new TVehicle { Name = "Van 1", Lat = 40.4168, Lon = -3.7038 },
            new TVehicle { Name = "Van 2", Lat = 40.4300, Lon = -3.6900 }
        };

        // aPost runs an action on the UI thread: Dispatcher.InvokeAsync (WPF),
        // Dispatcher.UIThread.Post (Avalonia), Control.BeginInvoke (WinForms)
        public void Start(Action<Action> aPost, CancellationToken aToken)
        {
            Task.Run(async () =>
            {
                Random oRandom = new Random();
                while (!aToken.IsCancellationRequested)
                {
                    await Task.Delay(1000);
                    // read the feed here, on the worker thread
                    double vDLat = (oRandom.NextDouble() - 0.5) / 500;
                    double vDLon = (oRandom.NextDouble() - 0.5) / 500;
                    aPost(() =>
                    {
                        foreach (TVehicle oVehicle in Vehicles)
                        {
                            oVehicle.Lat += vDLat;
                            oVehicle.Lon += vDLon;
                        }
                    });
                }
            });
        }
    }
}
```

WPF window, with a list beside the map that shares the selection:

```xml
<Window x:Class="MapsDemo.TFleetWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:sgc="https://www.esegece.com/sgcui"
        Title="Fleet" Width="1100" Height="700">
  <DockPanel>
    <ListBox x:Name="VehicleList" DockPanel.Dock="Left" Width="200"
             ItemsSource="{Binding Vehicles}" DisplayMemberPath="Name" />
    <sgc:TsgcWpfMap CenterLatitude="40.42" CenterLongitude="-3.70" Zoom="13"
                    ItemsSource="{Binding Vehicles}" LatitudeMember="Lat" LongitudeMember="Lon"
                    TooltipMember="Name"
                    SelectedItem="{Binding SelectedItem, ElementName=VehicleList}">
      <sgc:TsgcWpfMap.Layers>
        <sgc:Layer Name="OpenStreetMap" Provider="OpenStreetMap" />
      </sgc:TsgcWpfMap.Layers>
    </sgc:TsgcWpfMap>
  </DockPanel>
</Window>
```

```csharp
using System;
using System.Threading;
using System.Windows;

namespace MapsDemo
{
    public partial class TFleetWindow : Window
    {
        private readonly TFleetViewModel FModel = new TFleetViewModel();
        private readonly CancellationTokenSource FStop = new CancellationTokenSource();

        public TFleetWindow()
        {
            InitializeComponent();
            DataContext = FModel;
            FModel.Start(aAction => Dispatcher.InvokeAsync(aAction), FStop.Token);
        }

        protected override void OnClosed(EventArgs e)
        {
            FStop.Cancel();
            base.OnClosed(e);
        }
    }
}
```

The same in Avalonia, built in code with the same view model:

```csharp
using System;
using System.Threading;
using Avalonia.Controls;
using Avalonia.Threading;
using esegece.sgcMaps;

namespace MapsDemo
{
    public sealed class TFleetWindowAvalonia : Window
    {
        private readonly TFleetViewModel FModel = new TFleetViewModel();
        private readonly CancellationTokenSource FStop = new CancellationTokenSource();

        public TFleetWindowAvalonia()
        {
            Title = "Fleet";
            TsgcAvaloniaMap oMap = new TsgcAvaloniaMap();
            Layer oLayer = oMap.Layers.Add();
            oLayer.Name = "OpenStreetMap";
            oLayer.Provider = TileProvider.OpenStreetMap;
            oMap.CenterLatitude = 40.42;
            oMap.CenterLongitude = -3.70;
            oMap.Zoom = 13;
            oMap.LatitudeMember = "Lat";
            oMap.LongitudeMember = "Lon";
            oMap.TooltipMember = "Name";
            oMap.ItemsSource = FModel.Vehicles;
            Content = oMap;
            FModel.Start(aAction => Dispatcher.UIThread.Post(aAction), FStop.Token);
        }

        protected override void OnClosed(EventArgs e)
        {
            FStop.Cancel();
            base.OnClosed(e);
        }
    }
}
```

`SgcMapControl` has no `ItemsSource`: keep the `Marker` objects you add and
change their `Latitude` and `Longitude` inside `BeginInvoke`. Between
`Markers.BeginUpdate()` and `EndUpdate()` many changes repaint once.

## Geocoding and routing

The services are `Task` based, with an optional `CancellationToken`, and need
no UI thread:

```csharp
using System;
using System.Collections.Generic;
using System.Threading.Tasks;
using esegece.sgcMaps;
using esegece.sgcMaps.Services;

namespace MapsDemo
{
    public static class TRouteSample
    {
        public static async Task ShowRouteAsync(MapItemCollection<Polyline> aPolylines)
        {
            using var oGeocoder = new Geocoder(); // Nominatim by default
            oGeocoder.UserAgent = "MyCompany.MyApp/1.0"; // Nominatim requires one
            using var oDirections = new Directions(); // OSRM by default
            try
            {
                IReadOnlyList<GeocodingResult> oPlaces = await oGeocoder.GeocodeAsync("Plaza Mayor, Madrid");
                if (oPlaces.Count == 0)
                    return; // not an error: LastError is "No results"
                IReadOnlyList<Route> oRoutes = await oDirections.GetRouteAsync(new[]
                {
                    new MapCoord(oPlaces[0].Latitude, oPlaces[0].Longitude),
                    new MapCoord(40.4153, -3.6844)
                });
                oRoutes[0].AddToPolylines(aPolylines);
            }
            catch (ServiceException e)
            {
                Console.WriteLine($"HTTP {e.StatusCode}: {e.Message}");
            }
        }
    }
}
```

Await it from the UI thread (for example `await TRouteSample.ShowRouteAsync(MainMap.Polylines)`
in a click handler) so the polyline is added on the UI thread.

## Things that catch people out

- WPF and Avalonia have their own `Polyline`, `Polygon`, `Rectangle` and
  `Label` classes. In a file that uses both, write `esegece.sgcMaps.Polyline`.
- `Provider` alone downloads tiles; call `MapProviders.ApplyProvider(layer)`
  to copy the provider's `UrlTemplate`, `MaxZoom` and attribution into the layer.
- Methods such as `AddMarker`, `FitToMarkers` and `RenderToPng` are on the
  control's `Map` property (the `MapView`), not on the control.
- Colors are `uint` ARGB values (`MapColors.Blue`, `0xFF1E88E5`); in XAML
  write `#AARRGGBB`.
- The controls raise their events on the UI thread. A bare `MapView` (headless)
  raises its repaint and tile error events on worker threads.
- WMS and WMTS layers must be served in EPSG:3857.
- `IsSynchronizedWithCurrentItem` is WPF only. On Avalonia, `Theme` on the map
  is the sgcUI `TsgcUITheme`, which hides `StyledElement.Theme`.
- `ExportToPDF` on the controls needs the package `esegece.sgcUICore.sgcPDF`,
  which is Registered only.
- The Community edition has no MBTiles, PMTiles, tile downloader or offline
  services; a layer of those types does not open.

## Routing

- **API detail**: `reference/api/<Component>.md` has the properties, events and methods, each with its C# signature and, where the help documents it, a description. A documented component also has an `## Overview` section and a `## Method details` section with each method's parameters, return value, remarks and C# example.
- **Option / enum / delegate types**: property and event types link to `reference/types/<TypeName>.md`.
- **Examples**: `examples/<Component>.md` is a trimmed snippet from the shipped demo; `examples/index.md` maps every component to its demo.
- **Getting started**: `concepts/overview.md` covers the packages, the namespaces, the host naming rule and XAML.

## What is documented

Public instance properties, events and methods declared anywhere in the
library's own class chain. Members inherited from the .NET base classes are
left out, as are internals, so a page shows the surface a caller writes
against and nothing else.

If a component you need is not here, read `concepts/coverage.md` in the
`sgcui-dotnet` skill before assuming a different name for it.
The .NET assemblies carry fewer components than the Delphi library, and saying
so is more useful than guessing an API that does not exist.
