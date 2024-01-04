# Dependencies
* Grpc.Core: The core library for building gRPC services in C#.
* Microsoft.Extensions.Logging: The logging infrastructure for .NET applications.

Ensure that these dependencies are included in your project.

```csharp
using Grpc.Core;
using Microsoft.Extensions.Logging;
using weatherService;
```
# Service Implementation

The WeatherServiceImpl class implements the Weather.WeatherBase interface, providing the actual functionality for the gRPC service.

```csharp
public class WeatherServiceImpl : Weather.WeatherBase
{
    private readonly ILogger<WeatherServiceImpl> _logger;

    public WeatherServiceImpl(ILogger<WeatherServiceImpl> logger)
    {
        _logger = logger;
    }

    // ... (gRPC methods)
}
```

# Weather Data Generation
The weather data is generated randomly based on the provided location (latitude and longitude).

```csharp
float latitude = request.Location.Latitude;
float longitude = request.Location.Longitude;

string condition = (latitude > 0) ? "Sunny" : "Cloudy";
Random random = new();
float humidity = (longitude > 0) ? random.Next(50, 100) : random.Next(0, 50);

float temperature;
// ... (temperature logic)

var response = new WeatherResponse
{
    Condition = condition,
    Temperature = temperature,
    Humidity = humidity,
    WindSpeed = random.Next(0, 10),
    Precipitation = random.Next(0, 100)
};
```

# gRPC Method
The getWeatherAtLocation method implements the gRPC service endpoint, taking a WeatherRequest and returning a WeatherResponse.

```csharp
public override Task<WeatherResponse> getWeatherAtLocation(WeatherRequest request, ServerCallContext context)
{
    // ... (weather data generation)

    _logger.LogInformation($"Generated weather data for location ({latitude}, {longitude}): {response}");

    return Task.FromResult(response);
}
```
# Logging
The service utilizes logging to provide information about the generated weather data.

```csharp
_logger.LogInformation($"Generated weather data for location ({latitude}, {longitude}):
```