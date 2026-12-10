This guide creates a Windows Forms map with an interactive marker, a polygon and a route drawn from coordinates. For WPF, see [Use the same map in WPF](#use-the-same-map-in-wpf). For Avalonia or Blazor, see the [package guide](Getting-Started#choose-a-package).

## Set up the project

Create a Windows Forms App project targeting .NET 10 on Windows. From the project folder, install the WinForms package, which brings in GMap.NET.Core.

```sh
dotnet add package GMap.NET.WinForms --version 2.2.6
```

Replace the template's `Program.cs` with the example below. It builds the form in code so you can run it without editing the designer. When using a designer-created form, configure its existing `GMapControl` after `InitializeComponent()`.

## Run the example

Before using OpenStreetMap's public tile server, replace the placeholder in `GMapProvider.UserAgent` with your application's name and a real contact URL. Keep the map attribution visible and follow the tile server's usage policy. [Provider configuration](Configuring-Map-Providers) · [OpenStreetMap tile policy](https://operations.osmfoundation.org/policies/tiles/)

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.Windows.Forms;
using GMap.NET;
using GMap.NET.MapProviders;
using GMap.NET.WindowsForms;
using GMap.NET.WindowsForms.Markers;

internal static class Program
{
    [STAThread]
    private static void Main()
    {
        Application.EnableVisualStyles();
        Application.SetCompatibleTextRenderingDefault(false);

        GMapProvider.UserAgent = "MyMapApp/1.0 (+https://example.com/contact)";
        GMaps.Instance.Mode = AccessMode.ServerAndCache;

        using var boundaryFill = new SolidBrush(Color.FromArgb(65, Color.Teal));
        using var boundaryStroke = new Pen(Color.Teal, 2);
        using var pathStroke = new Pen(Color.DarkOrange, 4);
        using var form = new Form
        {
            Text = "Barranquilla map",
            ClientSize = new Size(900, 600)
        };

        var map = new GMapControl
        {
            Dock = DockStyle.Fill,
            MapProvider = GMapProviders.OpenStreetMap,
            MinZoom = 2,
            MaxZoom = 18,
            Position = new PointLatLng(11.0090, -74.8038),
            Zoom = 14,
            CanDragMap = true,
            ShowCenter = false
        };
        form.Controls.Add(map);

        var area = new GMapOverlay("area");
        var paths = new GMapOverlay("paths");
        var places = new GMapOverlay("places");
        map.Overlays.Add(area);
        map.Overlays.Add(paths);
        map.Overlays.Add(places);

        var boundary = new GMapPolygon(new List<PointLatLng>
        {
            new PointLatLng(11.0134, -74.8083),
            new PointLatLng(11.0134, -74.8050),
            new PointLatLng(11.0107, -74.8050),
            new PointLatLng(11.0107, -74.8083)
        }, "Example area")
        {
            Fill = boundaryFill,
            Stroke = boundaryStroke,
            IsHitTestVisible = true
        };
        area.Polygons.Add(boundary);

        var path = new GMapRoute(new[]
        {
            new PointLatLng(11.0086, -74.8067),
            new PointLatLng(11.0069, -74.8045),
            new PointLatLng(11.0075, -74.8014)
        }, "Example path")
        {
            Stroke = pathStroke,
            IsHitTestVisible = true
        };
        paths.Routes.Add(path);

        var marker = new GMarkerGoogle(
            new PointLatLng(11.0100, -74.8012), GMarkerGoogleType.blue_dot)
        {
            Tag = "meeting-point",
            ToolTipText = "Meeting point",
            ToolTipMode = MarkerTooltipMode.OnMouseOver
        };
        places.Markers.Add(marker);

        map.OnMarkerClick += (item, e) =>
        {
            if (e.Button == MouseButtons.Left)
                form.Text = $"Marker: {item.Tag}";
        };
        map.OnPolygonClick += (item, e) =>
        {
            if (e.Button == MouseButtons.Left)
                form.Text = $"Area: {item.Name}";
        };
        map.OnRouteClick += (item, e) =>
        {
            if (e.Button == MouseButtons.Left)
                form.Text = $"Path: {item.Name} ({item.Distance:F2} km)";
        };
        map.OnMapClick += (point, e) =>
        {
            if (e.Button == MouseButtons.Left)
                form.Text = $"Map: {point.Lat:F5}, {point.Lng:F5}";
        };

        Application.Run(form);
    }
}
```

## Configure the map and overlays

- `MapProvider` selects the background tiles, while `Position` sets the center in latitude, longitude order. Set the zoom range for the chosen provider. The mouse wheel changes zoom and the right mouse button pans by default. Set `DragButton` to change the pan button.
- `GMaps.Instance.Mode` applies across the application. `ServerAndCache` fetches missing tiles and uses the local cache. `CacheOnly` can display previously cached tiles when offline. [Cache modes](Getting-Started#select-a-cache-mode)
- Add the overlays to `map.Overlays` before populating them. Separate overlays let you hide a group independently using `IsVisibile` (the spelling used by the WinForms API). In this example the area draws first and the marker draws last.
- `GMarkerGoogle` supplies built-in marker icons on any background provider. Store an application identifier in `Tag`. Set `ToolTipMode` to `Always` to keep the tooltip visible. Subscribe to `OnMarkerEnter` and `OnMarkerLeave` on the control for hover behavior.
- `GMapPolygon` closes and fills the boundary defined by its vertices. `GMapRoute` draws an open line through its points in order. Keep custom brushes and pens alive while the control uses them.

## Draw a calculated route

The sample path connects the supplied points directly. Its `Distance` is the length of that geometry in kilometers. For a road or walking route, request a route from a provider that supports the travel mode you need and pass the returned `MapRoute` to the WinForms `GMapRoute` constructor. Check for a missing result before adding the overlay item. The tile provider and routing provider can be different. [Routing and Location Services](Routing-and-Location-Services#calculate-a-route-and-draw-it)

## Troubleshoot display and interaction

| Symptom | What to check |
| --- | --- |
| No background tiles | Check the provider, supported zoom, connectivity and cache mode. Confirm the provider's credentials or request requirements. |
| Missing marker, polygon or route | Check that the item is in an attached overlay, its coordinates are in view, and `MarkersEnabled`, `PolygonsEnabled` or `RoutesEnabled` is enabled for that item type. |
| Polygon or route ignores clicks | Set `IsHitTestVisible` on the item and verify that hit testing is enabled on the overlay. Click inside the polygon or along the route's stroke. |
| Need the coordinates under the pointer | Use `OnMapClick` for clicks on the map background, or call `FromLocalToLatLng(e.X, e.Y)` with mouse coordinates relative to the map control. |

## Use the same map in WPF

Install [GMap.NET.WinPresentation](https://www.nuget.org/packages/GMap.NET.WinPresentation) in a WPF application. The provider, cache mode, center coordinates, zoom limits, and route point lists work the same way. Use the WPF control and shape types for display and input.

Add the following XAML namespace to the window and place the control in its layout.

```xml
xmlns:gmap="clr-namespace:GMap.NET.WindowsPresentation;assembly=GMap.NET.WindowsPresentation"
```

```xml
<gmap:GMapControl x:Name="Map" />
```

Add the following imports to the window's code-behind.

```csharp
using System.Windows;
using System.Windows.Controls;
using GMap.NET;
using GMap.NET.MapProviders;
using GMap.NET.WindowsPresentation;
```

After `InitializeComponent()`, configure the map and add the features below. Apply the same User-Agent and attribution guidance above when using the public OpenStreetMap tile server.

```csharp
GMapProvider.UserAgent = "MyMapApp/1.0 (+https://example.com/contact)";
GMaps.Instance.Mode = AccessMode.ServerAndCache;
Map.MapProvider = GMapProviders.OpenStreetMap;
Map.MinZoom = 2;
Map.MaxZoom = 18;
Map.Position = new PointLatLng(11.0090, -74.8038);
Map.Zoom = 14;
Map.ShowCenter = false;

var button = new Button { Content = "Meeting point", ToolTip = "Meeting point" };
button.Click += (_, _) => Title = "Marker: meeting point";
Map.Markers.Add(new GMapMarker(new PointLatLng(11.0100, -74.8012))
{
    Shape = button,
    Offset = new Point(-12, -12),
    ZIndex = 10
});

Map.Markers.Add(new GMapPolygon(new[]
{
    new PointLatLng(11.0134, -74.8083),
    new PointLatLng(11.0134, -74.8050),
    new PointLatLng(11.0107, -74.8050),
    new PointLatLng(11.0107, -74.8083)
}));

Map.Markers.Add(new GMapRoute(new[]
{
    new PointLatLng(11.0086, -74.8067),
    new PointLatLng(11.0069, -74.8045),
    new PointLatLng(11.0075, -74.8014)
}));
```

In WPF, markers, polygons, and routes all go in `Map.Markers`. Use WPF events on the marker's `Shape` for interaction. To style a polygon or route or respond to clicks, derive from the corresponding WPF class and override `CreatePath`. Call the base implementation, configure the returned WPF `Path`, and set its `IsHitTestVisible` to `true` before attaching a mouse handler. For a calculated route, construct the WPF `GMapRoute` from the provider result's `Points`.

## Further reading

- [WinForms demo](https://github.com/judero01col/GMap.NET/tree/master/Demo/Demo.WindowsForms)
- [WPF demo](https://github.com/judero01col/GMap.NET/tree/master/Demo/Demo.WindowsPresentation)
