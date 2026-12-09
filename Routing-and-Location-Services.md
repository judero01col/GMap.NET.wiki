## Choose a service

Use these services from `GMap.NET.Core`. Each service can run independently of the map control and its background provider.

| Task | Entry point | Google Cloud service for the examples |
| --- | --- | --- |
| Calculate route geometry | `GetRoute` | Routes API |
| Read step-by-step instructions | `GetDirections` | Routes API |
| Convert between addresses and coordinates | `GetPoint`, `GetPoints`, `GetPlacemark`, `GetPlacemarks` | Geocoding API |
| Find places by name or category | `SearchPlaces` | Places API (New) |
| Match recorded GPS points to a road | `GetRoadsRoute` | Roads API |

Enable the services you use and authorize them for the key. See [Configuring Map Providers](Configuring-Map-Providers) for other providers and attribution requirements. The examples share this setup and go inside a method after the imports.

```csharp
using System;
using System.Collections.Generic;
using GMap.NET;
using GMap.NET.MapProviders;
```

```csharp
var google = GMapProviders.GoogleMap;
google.ApiKey = Environment.GetEnvironmentVariable("GMAP_GOOGLE_API_KEY")
    ?? throw new InvalidOperationException("Configure GMAP_GOOGLE_API_KEY.");

var origin = new PointLatLng(10.981233, -74.798384);
var destination = new PointLatLng(10.981897, -74.792719);
```

These methods perform synchronous network requests. In a desktop application, use background work for the request and update the map on the UI thread. Keep keys and full request URLs out of logs.

## Calculate a route and draw it

`GetRoute` accepts coordinates or, for Google, address strings. Check the returned status and geometry before creating an overlay.

```csharp
var route = google.GetRoute(origin, destination,
    avoidHighways: false, walkingMode: false, zoom: 15);

if (route != null && route.Status == RouteStatusCode.OK && route.Points.Count > 1)
{
    Console.WriteLine(route.Duration);
    // Pass route.Points to your control's route or polyline.
}
```

`MapRoute.Distance` measures the length of the returned geometry in kilometers. For the service's reported travel distance and duration, use `GetDirections`. See [Getting Started](Getting-Started#draw-a-route) for a complete WinForms overlay example.

## Get step-by-step directions

The single-route overload returns a status and a `GDirections` object. Set `walkingMode` to `true` for walking. For driving, you can request avoidance of highways or tolls. Use `metric` to select the localized distance units. The numeric `DistanceValue` and `DurationValue` are meters and seconds.

```csharp
var stop = new PointLatLng(10.981086, -74.798009);
var directionsStatus = google.GetDirections(
    out GDirections directions, origin, new[] { stop }, destination,
    avoidHighways: false, avoidTolls: true, walkingMode: false,
    sensor: false, metric: true);

if (directionsStatus == DirectionsStatusCode.OK && directions != null)
{
    Console.WriteLine($"{directions.Distance} · {directions.Duration}");

    foreach (var step in directions.Steps)
    {
        Console.WriteLine(System.Net.WebUtility.HtmlDecode(step.HtmlInstructions));
    }
}
```

Use `directions.Route` to draw the full path and `step.Points` for an individual step. The `sensor` argument remains in the public signature for compatibility. For coordinate requests, `StartLocation` and `EndLocation` contain the locations returned by the routing service. Use reverse geocoding if you need a formatted address.

### Request alternatives

Use the overload that returns `IEnumerable<GDirections>` and takes `out DirectionsStatusCode`. Google can return only one route for an alternative request.

```csharp
var alternatives = google.GetDirections(
    out DirectionsStatusCode alternativeStatus, origin, destination,
    avoidHighways: false, avoidTolls: false, walkingMode: false,
    sensor: false, metric: true);

if (alternativeStatus == DirectionsStatusCode.OK)
{
    foreach (var alternative in alternatives)
    {
        Console.WriteLine($"{alternative.Summary} · {alternative.Duration}");
    }
}
```

The Google provider uses [Compute Routes](https://developers.google.com/maps/documentation/routes/reference/rest/v2/TopLevel/computeRoutes) for these methods. GraphHopper uses its own credentials and its GMap.NET routing overload accepts coordinates. Geocode the addresses first when using GraphHopper.

Routes API supplies endpoint coordinates. For address-based requests, `GDirections` preserves the supplied addresses. Use reverse geocoding to get formatted addresses for coordinate-based requests. [Routes API attribution policies](https://developers.google.com/maps/documentation/routes/policies)

## Geocode an address and look up the nearest address

```csharp
var point = google.GetPoint("Barranquilla, Colombia", out var geocodeStatus);
if (geocodeStatus == GeoCoderStatusCode.OK && point.HasValue)
{
    Console.WriteLine($"{point.Value.Lat}, {point.Value.Lng}");
}

var placemark = google.GetPlacemark(origin, out var reverseStatus);
if (reverseStatus == GeoCoderStatusCode.OK && placemark.HasValue)
{
    Console.WriteLine(placemark.Value.Address);
}
```

Use `GetPoints` or `GetPlacemarks` if you need multiple candidates. The Google methods above use [Geocoding API](https://developers.google.com/maps/documentation/geocoding/overview).

## Search for places

`SearchPlaces` returns the first page of [Places API (New) Text Search](https://developers.google.com/maps/documentation/places/web-service/text-search) results. Check each place for optional fields such as coordinates.

```csharp
var places = google.SearchPlaces("Museums in Barranquilla, Colombia");
foreach (var place in places)
{
    Console.WriteLine($"{place.DisplayName} · {place.FormattedAddress}");
    if (place.Location.HasValue)
    {
        var location = place.Location.Value;
        Console.WriteLine($"{location.Lat}, {location.Lng}");
    }
}
```

An empty list means there were no results. A failed request can throw an exception. Handle authentication errors and throttling in your application's error handling.

Google bills Text Search according to the requested fields. Follow the display and attribution requirements when showing the results. [Places API policies](https://developers.google.com/maps/documentation/places/web-service/policies)

## Snap recorded GPS points to roads

Use `GetRoadsRoute` with ordered GPS samples. The Roads API accepts up to 100 points per request. Set `interpolate` to `true` when you want extra vertices along the matched road. [Snap to Roads](https://developers.google.com/maps/documentation/roads/snap)

```csharp
var samples = new List<PointLatLng>
{
    origin,
    new PointLatLng(10.981086, -74.798009)
};

var snapped = google.GetRoadsRoute(samples, interpolate: true);
if (snapped != null && snapped.Status == RouteStatusCode.OK)
{
    Console.WriteLine($"{snapped.Points.Count} matched points");
}
```

Check `WarningMessage` when the provider returns one. For a planned trip between a start and a destination, use `GetRoute`.

## Handle empty results and service errors

- Check both the status and returned data before rendering. A route needs at least two points to draw a line.
- For authorization errors, check the service enabled in Google Cloud and the restrictions applied to the key.
- Back off on rate-limit responses and follow each provider's attribution and data-retention rules.
