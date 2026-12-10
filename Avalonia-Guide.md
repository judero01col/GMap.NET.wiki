This guide uses GMap.NET.Avalonia to display a map with a clickable marker, a polygon, and a route in an Avalonia desktop application.

## Set up the project

Use a Windows desktop project targeting `net10.0-windows` with Avalonia **0.10.22**, the Avalonia version used by GMap.NET.Avalonia 2.2.6. Use the [Avalonia demo](https://github.com/judero01col/GMap.NET/tree/master/Demo/Demo.AvaloniaUi) as a reference for the desktop host and application theme. Install the [NuGet package](https://www.nuget.org/packages/GMap.NET.Avalonia) from your project directory.

```sh
dotnet add package GMap.NET.Avalonia --version 2.2.6
```

## Display a map

Add the control to `MainWindow.axaml`. Replace `AvaloniaMapDemo` in both files with your project's namespace.

```xml
<Window xmlns="https://github.com/avaloniaui"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:gmap="using:GMap.NET.Avalonia"
        x:Class="AvaloniaMapDemo.MainWindow"
        Width="900" Height="600" Title="Barranquilla map">
    <gmap:GMapControl Name="Map" />
</Window>
```

Before using the public OpenStreetMap tile server, set the User-Agent to your application's name and real contact URL. Keep attribution visible and follow the tile usage policy. [Provider configuration](Configuring-Map-Providers) · [OpenStreetMap tile policy](https://operations.osmfoundation.org/policies/tiles/)

In `MainWindow.axaml.cs`, set the tile provider, cache mode, map center and zoom, then add the map features.

```csharp
using Avalonia;
using Avalonia.Controls;
using Avalonia.Markup.Xaml;
using GMap.NET;
using GMap.NET.Avalonia;
using GMap.NET.MapProviders;

namespace AvaloniaMapDemo;

public partial class MainWindow : Window
{
    public MainWindow()
    {
        AvaloniaXamlLoader.Load(this);
        var map = this.Get<GMapControl>("Map");

        GMapProvider.UserAgent = "MyMapApp/1.0 (+https://example.com/contact)";
        GMaps.Instance.Mode = AccessMode.ServerAndCache;
        map.MapProvider = GMapProviders.OpenStreetMap;
        map.MinZoom = 2;
        map.MaxZoom = 18;
        map.Position = new PointLatLng(11.0090, -74.8038);
        map.Zoom = 14;

        map.Markers.Add(new GMapPolygon(new[]
        {
            new PointLatLng(11.0134, -74.8083),
            new PointLatLng(11.0134, -74.8050),
            new PointLatLng(11.0107, -74.8050),
            new PointLatLng(11.0107, -74.8083),
            new PointLatLng(11.0134, -74.8083)
        }));

        map.Markers.Add(new GMapRoute(new[]
        {
            new PointLatLng(11.0086, -74.8067),
            new PointLatLng(11.0069, -74.8045),
            new PointLatLng(11.0075, -74.8014)
        }));

        var button = new Button { Content = "Meeting point" };
        ToolTip.SetTip(button, "Click to select this marker");
        button.Click += (_, _) => Title = "Selected: meeting point";
        map.Markers.Add(new GMapMarker(new PointLatLng(11.0100, -74.8012))
        {
            Shape = button,
            Offset = new Point(-12, -12),
            ZIndex = 10
        });

        Closed += (_, _) => map.Dispose();
    }
}
```

## Add and interact with map features

- Add markers, polygons, and routes to `map.Markers`. The sample repeats the first polygon vertex at the end to close the outline. A route connects its coordinates in order.
- Set a marker's `Shape` to an Avalonia control and use its events for interaction. `Offset` positions the visual relative to the geographic point. `ZIndex` controls stacking.
- To style a polygon or route and handle pointer input on it, derive from the corresponding Avalonia class and override `CreatePath`. Configure the returned `Path`, set `IsHitTestVisible` to `true`, and attach an Avalonia pointer handler.
- For a calculated route, pass the provider result's `Points` to the Avalonia `GMapRoute` constructor after checking the result status. [Routing and location services](Routing-and-Location-Services#calculate-a-route-and-draw-it)

## Troubleshoot

| Symptom | What to check |
| --- | --- |
| The control or XAML fails to load | Confirm the project uses Avalonia 0.10.22, targets Windows, and declares the `using:GMap.NET.Avalonia` XML namespace. |
| Tiles are missing | Check the provider credentials or request requirements, supported zoom, connectivity, and [cache mode](Getting-Started#select-a-cache-mode). |
| A map feature is missing | Check its coordinates, its presence in `map.Markers`, and whether it is inside the current view. |

## Further reading

- [Package README](https://github.com/judero01col/GMap.NET/blob/master/GMap.NET/GMap.NET.Avalonia/README.md)
- [Avalonia demo source](https://github.com/judero01col/GMap.NET/tree/master/Demo/Demo.AvaloniaUi)
