# GeoIndexBuilder - Example

From the shipped demo `Maps\OfflineDemo\Program.cs`, trimmed to the parts that touch
`GeoIndexBuilder`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Globalization;
using System.IO;
using esegece.sgcMaps;
using esegece.sgcMaps.Offline;
using esegece.sgcMaps.Services;
                using var geocoder = new OfflineGeocoder(db);

        private static int Main(string[] args)
        {
            string? pbf = null, graph = null, geonames = null, admin1 = null, countryInfo = null, geocode = null, db = null;
            double fromLat = 0, fromLon = 0, toLat = 0, toLon = 0;
            bool hasFrom = false, hasTo = false;

            for (int i = 0; i < args.Length; i += 2)
            {
                string arg = args[i].ToLowerInvariant();
                string value = i + 1 < args.Length ? args[i + 1] : string.Empty;
                switch (arg)
                {
                    case "--pbf": pbf = value; break;
                    case "--graph": graph = value; break;
                    case "--from": hasFrom = TryParseLatLon(value, out fromLat, out fromLon); break;
                    case "--to": hasTo = TryParseLatLon(value, out toLat, out toLon); break;
                    case "--geonames": geonames = value; break;
                    case "--admin1": admin1 = value; break;
                    case "--countryinfo": countryInfo = value; break;
                    case "--geocode": geocode = value; break;
                    case "--db": db = value; break;
                    default:
                        Console.WriteLine($"Unknown parameter: {args[i]}");
                        return 1;
                }
            }

            if (pbf is null || !hasFrom || !hasTo)
            {
                Console.WriteLine("Usage: OfflineDemo --pbf file.osm.pbf --from lat,lon --to lat,lon [--graph file.sgcgraph]");
                Console.WriteLine("         [--geonames cities.txt --admin1 admin1.txt --countryinfo countryInfo.txt --geocode \"query\" [--db file.sqlite]]");
                return 1;
            }

            graph ??= Path.ChangeExtension(pbf, ".sgcgraph");

            if (!File.Exists(graph))
            {
                Console.WriteLine($"Building graph: {pbf} -> {graph}");
                var builder = new RouteGraphBuilder();
                long lastReport = 0;
                builder.Progress += (bytesRead, total) =>
                {
                    if (bytesRead - lastReport < 20_000_000 && bytesRead != total)
                        return;
                    lastReport = bytesRead;
                    Console.WriteLine(string.Format(CultureInfo.InvariantCulture,
                        "  read {0:F1} MB, ways {1}, vertices {2}, edges {3}",
                        bytesRead / 1024.0 / 1024.0, builder.WayCount, builder.VertexCount, builder.EdgeCount));
                };
                builder.Build(pbf, graph);
                Console.WriteLine(string.Format(CultureInfo.InvariantCulture,
                    "Graph built   : {0} ways, {1} vertices, {2} edges, {3} missing nodes",
                    builder.WayCount, builder.VertexCount, builder.EdgeCount, builder.MissingNodes));
            }
            else
            {
                Console.WriteLine($"Graph         : {graph} (reused)");
            }

            using (var router = new OfflineRouter(graph))
            {
                router.Profile = OfflineRouterProfile.Car;
                router.Open();
                Console.WriteLine(string.Format(CultureInfo.InvariantCulture,
                    "Graph opened  : {0} vertices, {1} edges", router.VertexCount, router.EdgeCount));

                var route = new Route();
                bool ok = router.GetRoute(route, new MapCoord(fromLat, fromLon), new MapCoord(toLat, toLon));
                if (!ok)
                {
                    Console.WriteLine($"Route error   : {router.LastError}");
                    return 1;
                }
                Console.WriteLine(string.Format(CultureInfo.InvariantCulture,
                    "Route         : {0:F5},{1:F5} -> {2:F5},{3:F5} : {4:F2} km, {5:F1} min, {6} points",
                    fromLat, fromLon, toLat, toLon, route.Distance / 1000, route.Duration / 60, route.Points.Count));
            }

            if (geonames is not null && admin1 is not null && countryInfo is not null && geocode is not null)
            {
                db ??= Path.ChangeExtension(geonames, ".sqlite");
                if (!File.Exists(db))
                {
                    Console.WriteLine($"Building GeoNames index: {geonames} -> {db}");
                    var indexBuilder = new GeoIndexBuilder
                    {
                        InputFile = geonames,
                        Admin1CodesFile = admin1,
                        CountryInfoFile = countryInfo,
                        DatabaseFile = db
                    };
                    indexBuilder.Progress += (rowsRead, placesWritten, elapsedMs) =>
                        Console.WriteLine($"  rows {rowsRead}, places {placesWritten}");
                    indexBuilder.Build();
                    Console.WriteLine(string.Format(CultureInfo.InvariantCulture,
                        "Index built   : {0} rows read, {1} places, {2} names",
                        indexBuilder.RowsRead, indexBuilder.PlacesWritten, indexBuilder.NamesWritten));
                }
                else
                {
                    Console.WriteLine($"GeoNames index: {db} (reused)");
                }

                using var geocoder = new OfflineGeocoder(db);
                geocoder.Open();
                List<GeocodingResult> results = geocoder.Geocode(geocode);
                Console.WriteLine($"Geocode '{geocode}': {results.Count} result(s)");
                foreach (GeocodingResult r in results)
                    Console.WriteLine(string.Format(CultureInfo.InvariantCulture,
                        "  {0}, {1} ({2}) : {3:F5}, {4:F5}", r.City.Length > 0 ? r.City : r.DisplayName, r.Country, r.CountryCode, r.Latitude, r.Longitude));
            }

            return 0;
        }
```
