# Weather search app (Spring Boot, Heroku version)

A Spring Boot web app that shows the current weather for any city by name. City names are turned into coordinates with the OpenCage geocoding API, coordinates are stored in a database so repeat lookups skip geocoding, and the weather comes from the Open-Meteo API. Optional OpenAI features add weather descriptions and SVG landmark illustrations for cities.

This is the version of the app that was set up for Heroku (Procfile, JawsDB MySQL). It started as a Swedish weather app with a built-in list of Swedish cities. A later version, deployed to a VPS with MySQL, is in [weatheranywhere-springboot-mysql-vps-racknerd](https://github.com/bluehawana/weatheranywhere-springboot-mysql-vps-racknerd). The Heroku deployment is no longer online.

## Features

- Weather lookup for any city by name
- Coordinates cached in the database after the first geocoding call
- Black-and-white console-style interface, plus extra pages (`immersive.html`, `demo.html`, `handdrawn-weather.html`, `landmarks.html`)
- ASCII weather art and city landmark endpoints
- Optional OpenAI-generated weather descriptions and SVG landmarks

## Tech stack

- Java 17, Spring Boot 3.2.4 (web, JDBC), Maven
- MySQL (JawsDB on Heroku) or in-memory H2 for local development
- Open-Meteo (weather), OpenCage (geocoding), OpenAI (optional)
- HTML, CSS and JavaScript frontend served from `src/main/resources/static`

## How it works

1. The user enters a city name.
2. The app looks the city up in the database. If it is missing, OpenCage returns its latitude and longitude and the app stores them.
3. The app fetches current weather from Open-Meteo with those coordinates and returns it to the page.

## Running locally

Requirements: Java 17.

```bash
git clone https://github.com/bluehawana/SpringBoot-WeatherApp-HerokuCloud.git
cd SpringBoot-WeatherApp-HerokuCloud
cp src/main/resources/application.properties.template src/main/resources/application.properties
export OPENCAGE_API_KEY=...      # required
export OPENAI_API_KEY=...        # optional
./mvnw spring-boot:run
```

Open `http://localhost:8080`. Without `JAWSDB_URL` the app uses an in-memory H2 database.

Environment variables: `OPENCAGE_API_KEY`, `OPENAI_API_KEY`, `JAWSDB_URL`, `DATABASE_DRIVER`, `DATABASE_USERNAME`, `DATABASE_PASSWORD`, `JPA_DIALECT`.

## API endpoints

- `GET /weather?city=` and `GET /api/weather?city=`: current weather
- `GET /weather/ascii-art`, `GET /weather/city-landmark`: ASCII art and landmark for a city
- `GET /weather/ai-description`, `GET /weather/landmark`, `GET /weather/ai-artistic`: OpenAI-based extras

## Deployment

The `Procfile` runs the built jar on Heroku (`java -Dserver.port=$PORT -jar target/EasyWeather-0.0.1-SNAPSHOT.jar`), and `system.properties` selects Java 17. Set `OPENCAGE_API_KEY`, `OPENAI_API_KEY` and `JAWSDB_URL` as config vars.

## Troubleshooting

- **404**: the frontend must call `/api/weather` or `/weather`.
- **500**: check that the OpenCage API key is set, valid and has quota left; see the application logs.
- **City not found**: check the spelling or add the country, for example `Stockholm, Sweden`.

## License

No licence file is included in this repository.

## Author

Hongzhi Li
