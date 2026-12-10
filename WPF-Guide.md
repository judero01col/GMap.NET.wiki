This guide uses GMap.NET.WinPresentation to display a WPF map with a clickable marker, a polygon, and a route. For Windows Forms, see the [GMap.NET.WinForms guide](WinForms-Guide).

## Set up the project

Create a WPF application on Windows. The examples below were compiled with .NET 10 and GMap.NET.WinPresentation 2.2.6. Install the [NuGet package](https://www.nuget.org/packages/GMap.NET.WinPresentation) from the project directory.

```sh
dotnet add package GMap.NET.WinPresentation --version 2.2.6
```

## Display a map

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

After `InitializeComponent()`, configure the map and add the features below. Before using the public OpenStreetMap tile server, replace the placeholder User-Agent with your application name and contact URL. Keep attribution visible. [Provider configuration](Configuring-Map-Providers) · [OpenStreetMap tile policy](https://operations.osmfoundation.org/policies/tiles/)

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

## Style shapes and handle clicks

In WPF, markers, polygons, and routes all go in `Map.Markers`. Use WPF events on the marker's `Shape` for interaction. To style a polygon or route or respond to clicks, derive from the corresponding WPF class and override `CreatePath`. Call the base implementation, configure the returned WPF `Path`, and set its `IsHitTestVisible` to `true` before attaching a mouse handler. For a calculated route, construct the WPF `GMapRoute` from the provider result's `Points`.

## Further reading

- [WPF demo](https://github.com/judero01col/GMap.NET/tree/master/Demo/Demo.WindowsPresentation)
- [Cache modes](Getting-Started#select-a-cache-mode)
- [Routing and Location Services](Routing-and-Location-Services#calculate-a-route-and-draw-it)
