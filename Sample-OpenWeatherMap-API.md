## Overview 

This documentation covers the OpenWeatherMap API, which provides real-time weather data for a specific location using coordinates, city name, or zip code. This document is based on an OpenAPI 3.0 specification and was developed using Swagger UI for demonstration purposes.

## Base URL

All requests in this documentation assume the following base URL:

```https://virtserver.swaggerhub.com/xxxxxx-8d7/Weather_API_Doc/1.0.0```

This is a mock server provided via SwaggerHub for testing and documentation purposes. It simulates real API behavior without requiring an actual API key.

## Authentication 

This API requires an `appid` parameter to authenticate requests.

**Example:**

```?appid=your_api_key```

## Endpoints

### `/weather` - Get Current Weather

**Method:** `GET`

**Description:** Retrieve real-time weather information for a location by passing in a combination of query parameters.

### Query Parameters

| Parameter | Type   | Required | Description |
|-----------|--------|----------|-------------|
| `q`       | string | No       | City name (e.g., `London`) |
| `lat`     | float  | No       | Latitude (e.g., `35`) |
| `lon`     | float  | No       | Longitude (e.g., `139`) |
| `zip`     | string | No       | Zip code (e.g., `94040,us`) |
| `units`   | string | No       | Units: `standard`, `metric`, or `imperial` |
| `lang`    | string | No       | Language for the response (e.g., `en`, `es`, `fr`) |
| `appid`   | string | **Yes**  | Your API key |

### Response: 200 OK (Success)

```json
{
  "coord": { "lon": 139, "lat": 35 },
  "weather": [{ "main": "Rain", "description": "light rain", "icon": "10d" }],
  "main": { "temp": 298.77, "feels_like": 298.74, "pressure": 1013, "humidity": 87 },
  "name": "Tokyo",
  "dt": 1605182400
}
```

### Error Response

- `400`:Bad request – invalid or missing parameters
- `401`:Unauthorized – Invalid API key
- `404`: City not found

## Schema Definitions

### WeatherResponse

| Field       | Type     | Description                     |
|-------------|----------|---------------------------------|
| `coord`     | object   | Coordinates of the location     |
| `weather`   | array    | Weather condition details       |
| `main`      | object   | Temperature, pressure, humidity |
| `name`      | string   | City name                       |
| `dt`        | integer  | Timestamp of data (UNIX)        |

---

### WeatherResponse > coord
- `lon`: Longitude *(e.g., 139)*
- `lat`: Latitude *(e.g., 35)*

### WeatherResponse > weather
- `main`: Weather type *(e.g., Rain)*
- `description`: Weather description *(e.g., light rain)*
- `icon`: Icon code *(e.g., 10d)*

### WeatherResponse > main
- `temp`: Temperature *(float)*
- `feels_like`: Feels like temperature *(float)*
- `pressure`: Atmospheric pressure *(int)*
- `humidity`: Humidity percentage *(int)*

## Example Request

```GET /weather?q=London&units=metric&appid=your_api_key```

#### Using cURL

```curl "https://virtserver.swaggerhub.com/xxxxxx-8d7/Weather_API/1.0.0/weather?q=London&units=metric&appid=your_api_key"```




