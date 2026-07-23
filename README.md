# weather-api

A small MuleSoft API built as a practice project.  

The API resolves a city name to coordinates using a geocoding service, and feeds a second call for the current weather, returning a simplified JSON response.

## What it does

The caller inputs a city name. It then collects the latitude and longitude from geocoding API and that data is fed to request the current weather data.  
Only the essential information is returned instead of the full provider response.

The application exposes a single endpoint:
```
GET /weather?city={city}
```

Workflow:

1. Receive a city name.
2. Call the Geocoding API to obtain its latitude and longitude.
3. Store the coordinates as variables.
4. Call the Weather API using those coordinates.
5. Transform the provider response into a smaller JSON object.
6. Return the transformed response.

```
Client
   │
   ▼
GET /weather?city=Porto
   │
   ▼
Geocoding API
   │
(latitude, longitude)
   │
   ▼
Weather API
   │
(weather data)
   │
   ▼
Transform Response
   │
   ▼
Client
```

![Flow diagram](docs/weather-apiFlow.png)

---

## Running the API

The application runs on:

```
http://localhost:8085
```

Example request:

```http
GET /weather?city=Porto
```

Example response:

```json
{
  "city": "Porto",
  "temperature": 24.1,
  "description": "Clear sky",
  "humidity": 63
}
```

---

## Configuration

The API requires an OpenWeather API key stored in  
 ```
src/main/resources/config.yaml
```
with:

```
weather:
  api:
    key: YOUR_API_KEY
```

This configuration file is ignored by Git so a personal API key is required.

---

## Known limitations

This project was built as a learning exercise and has a few limitations:

- No input validation.
- Misspelled or unknown cities are not handled.
- No error handling if one of the external API calls fails.
- The returned city name comes from the Geocoding API, which may differ slightly from the Weather API's location.
- Units are hardcoded to metric.