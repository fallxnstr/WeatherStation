![Animated WeatherStation banner](./weatherstation-banner.gif)

﻿# WeatherStation

## A CLI Weather Forecast app built entirely in Rust. 
 
![Screenshot 2024-06-06 174805](https://github.com/fallxnstr/WeatherStation/assets/103467609/de9550a5-38b9-4dbd-9163-06a1a267e8c5)


# WeatherStation

WeatherStation is a Rust app for checking current weather from your terminal. It remembers your default city, and you can look up another city in the same session.

[Setup](#setup) · [Usage](#usage) · [Example output](#example-output) · [How it works](#how-it-works)

## What it shows

- Current conditions and temperature in Celsius and Fahrenheit
- What the temperature feels like, plus humidity, air pressure, and wind speed
- Terminal colors that change with the reported conditions

## Setup

You need [Rust and Cargo](https://rustup.rs/), an internet connection, and an [OpenWeather API key](https://openweathermap.org/appid).

```sh
git clone https://github.com/fallxnstr/WeatherStation.git
cd WeatherStation
```

In your local checkout, open [src/main.rs](./src/main.rs) and set `api_key` to your OpenWeather key. Keep the key out of commits.

```sh
cargo run
```

## Usage

1. The first time you run the app, enter your default city and its country code, such as **Chicago** and **US**.
2. The app shows that city's current weather and saves your choice in `data.json` in the working directory.
3. At the next prompt, enter **yes** to check another city, then enter its name and country code. Enter **no** to exit.

## Example output

```text
Weather in Chicago: scattered clouds
>Temperature: 12.0C, 53.6F
>Feels like: 10.0C, 50.0F
>Humidity: 62.0%
>Pressure: 1017.0 hPa
>Wind Speed: 4.0 m/s
```

*In the terminal, this output also has color and a temperature icon.*

## How it works

The app sends the city and country code to OpenWeather's **Current Weather Data** endpoint. Rust deserializes the response and converts the Celsius readings to Fahrenheit before formatting them for the terminal. The app reads your default city and country code from the local JSON file on later runs.

Reading the API key from an environment variable would let you set it without editing the source.
