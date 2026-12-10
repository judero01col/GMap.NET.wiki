GMap.NET.Utils adds Windows Forms map panels to LINQPad. Use `DumpMarkers` to plot the rows from a query and `DumpRoute` to draw an ordered path.

## Set up LINQPad

1. In LINQPad 5 on Windows, create a **C# Statements** query.
2. Press **F4**, open the NuGet package manager, and add [GMap.NET.Utils](https://www.nuget.org/packages/GMap.NET.Utils).
3. In the query's namespace imports, add `GMap.NET.WindowsForms.MapUtils`.

## Show query rows as markers

Paste the following into the query and run it. The coordinate selector returns latitude first and longitude second. The tooltip shows the stop name. Click a marker to dump the original row to the LINQPad results.

```csharp
var stops = new[]
{
    new { Name = "Stop A", Latitude = 10.99389, Longitude = -74.80694 },
    new { Name = "Stop B", Latitude = 10.99284, Longitude = -74.78767 },
    new { Name = "Stop C", Latitude = 10.98512, Longitude = -74.78142 }
};

stops.DumpMarkers(
    stop => (stop.Latitude, stop.Longitude),
    tooltipSelector: stop => stop.Name,
    panel: "Barranquilla",
    overlay: "Stops");
```

## Draw a route through the rows

Append this example to the same query and run it again. Both calls use the **Barranquilla** panel, so the markers and route appear on the same map. The overlay names keep the two collections separate.

```csharp
stops.DumpRoute(
    stop => (stop.Latitude, stop.Longitude),
    routeName: "Stops in visit order",
    panel: "Barranquilla",
    overlay: "Path");
```

The coordinate overload draws a line through the stops in enumeration order. When reading rows from a database, order them by visit sequence first. For a road or walking route, obtain the geometry from a routing provider and pass its returned points to `DumpRoute`. The package also has an overload that takes an encoded polyline selector. [Routing and location services](Routing-and-Location-Services#calculate-a-route-and-draw-it)

## Troubleshoot

- If a map is missing, check that the query references the NuGet package, imports the extension namespace, and passes rows with valid coordinates. The route needs at least two points.
- If the map opens without background tiles, check connectivity and access to the tile provider. The panel created by these helpers uses the Google map provider by default. [Provider configuration](Configuring-Map-Providers)
- If you reference build DLLs directly and SQLite cannot load its native interop DLLs, set `PreLoadSQLite_BaseDirectory` to the directory containing the `x86` and `x64` folders before creating the control.

## Further reading

- [Package README](https://github.com/judero01col/GMap.NET/blob/master/GMap.NET/GMap.NET.Utils/README.md)
- [Extension methods](https://github.com/judero01col/GMap.NET/blob/master/GMap.NET/GMap.NET.Utils/ObjectExtensions.cs)
