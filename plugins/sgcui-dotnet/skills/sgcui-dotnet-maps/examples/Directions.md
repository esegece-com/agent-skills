# Directions - Example

From the shipped demo `Maps\ConsoleRenderDemo\Program.cs`, trimmed to the parts that touch
`Directions`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Globalization;
using System.IO;
using System.Threading.Tasks;
using esegece.sgcMaps;
using esegece.sgcMaps.Rendering;
using esegece.sgcMaps.Services;
            using var map = new MapView();

        private static async Task<int> Main(string[] args)
        {
            double centerLat = 40.4169, centerLon = -3.7035; // Puerta del Sol, Madrid
            bool hasCenter = true;
            int zoom = 13;
            int width = 1024, height = 768;
            string providerName = "osm";
            TileProvider provider = TileProvider.OpenStreetMap;
            string apiKey = string.Empty;
            string outFile = "madrid.png";
            var markers = new List<(double Lat, double Lon)>();
            var routeWaypoints = new List<MapCoord>();
            bool hasRoute = false;

            if (args.Length == 0)
            {
                // default demo: route from Puerta del Sol to Retiro Park
                routeWaypoints.Add(new MapCoord(40.4169, -3.7035));
                routeWaypoints.Add(new MapCoord(40.4153, -3.6844));
                hasRoute = true;
            }
            else
            {
                for (int i = 0; i < args.Length; i += 2)
                {
                    string arg = args[i].ToLowerInvariant();
                    string value = i + 1 < args.Length ? args[i + 1] : string.Empty;
                    switch (arg)
                    {
                        case "--center":
                            if (!TryParseLatLon(value, out centerLat, out centerLon))
                            {
                                Console.WriteLine($"Invalid --center: {value}");
                                return 1;
                            }
                            hasCenter = true;
                            break;
                        case "--zoom":
                            zoom = int.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out int z) ? z : zoom;
                            break;
                        case "--size":
                            if (!TryParseSize(value, out width, out height))
                            {
                                Console.WriteLine($"Invalid --size: {value}");
                                return 1;
                            }
                            break;
                        case "--provider":
                            if (!TryParseProvider(value, out provider))
                            {
                                Console.WriteLine($"Unknown --provider: {value}");
                                return 1;
                            }
                            providerName = value;
                            break;
                        case "--apikey":
                            apiKey = value;
                            break;
                        case "--out":
                            outFile = value;
                            break;
                        case "--marker":
                            if (!TryParseLatLon(value, out double mLat, out double mLon))
                            {
                                Console.WriteLine($"Invalid --marker: {value}");
                                return 1;
                            }
                            markers.Add((mLat, mLon));
                            break;
                        case "--route":
                            foreach (string point in value.Split(';', StringSplitOptions.RemoveEmptyEntries))
                            {
                                if (!TryParseLatLon(point, out double rLat, out double rLon))
                                {
                                    Console.WriteLine($"Invalid --route point: {point}");
                                    return 1;
                                }
                                routeWaypoints.Add(new MapCoord(rLat, rLon));
                            }
                            hasRoute = routeWaypoints.Count >= 2;
                            break;
                        default:
                            Console.WriteLine($"Unknown parameter: {args[i]}");
                            return 1;
                    }
                }
            }

            using var map = new MapView();
            map.Options.ShowZoomControls = false;

            Layer layer = map.Layers.Add();
            layer.Name = providerName;
            layer.Provider = provider;
            MapProviders.ApplyProvider(layer);
            layer.ApiKey = apiKey;
            if (MapProviders.GetInfo(provider).RequiresApiKey && apiKey.Length == 0)
            {
                Console.WriteLine($"--provider {providerName} requires --apikey");
                return 1;
            }
            layer.CacheFolder = Path.Combine(AppContext.BaseDirectory, "tile_cache");
            Console.WriteLine($"Provider  : {providerName} ({layer.UrlTemplate})");

            foreach ((double lat, double lon) in markers)
            {
                map.AddMarker(lat, lon);
                Console.WriteLine(string.Format(CultureInfo.InvariantCulture, "Marker    : {0:F5}, {1:F5}", lat, lon));
            }

            if (hasRoute)
            {
                var directions = new Directions(); // OSRM by default
                IReadOnlyList<Route> routes = await directions.GetRouteAsync(routeWaypoints);
                if (routes.Count == 0)
                {
                    Console.WriteLine("Route error: no route returned");
                    return 1;
                }
                Route route = routes[0];
                route.AddToPolylines(map.Polylines);
                foreach (MapCoord wp in routeWaypoints)
                    map.AddMarker(wp.Latitude, wp.Longitude).Color = MapColors.Blue;

                Console.WriteLine(string.Format(CultureInfo.InvariantCulture,
                    "Route     : {0} waypoints, {1:F2} km, {2:F0} min",
                    routeWaypoints.Count, route.Distance / 1000, route.Duration / 60));

                if (args.Length == 0 || !hasCenter)
                {
                    route.CalcBounds();
                    centerLat = (route.BoundsNorth + route.BoundsSouth) / 2;
                    centerLon = (route.BoundsEast + route.BoundsWest) / 2;
                }
            }

            map.SetCenter(centerLat, centerLon);
            map.Zoom = zoom;
            Console.WriteLine(string.Format(CultureInfo.InvariantCulture,
                "View      : center {0:F5}, {1:F5}, zoom {2}, {3}x{4}", centerLat, centerLon, zoom, width, height));

            map.RenderToPng(outFile, width, height, includeControls: false, tileTimeout: TimeSpan.FromSeconds(30));
            Console.WriteLine($"Saved     : {Path.GetFullPath(outFile)}");
            Console.WriteLine($"Attribution: {map.AttributionText()}");
            return 0;
        }
```
