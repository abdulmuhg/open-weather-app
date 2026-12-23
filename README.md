# Open Weather

An Android weather app prototype: tap a spot on a Google Map to drop a marker and fetch the current weather there from OpenWeatherMap. Built on the same clean-architecture setup as [The Fortnightly](https://github.com/abdulmuhg/fortnightly-app).

![Kotlin](https://img.shields.io/badge/Kotlin-Android-7F52FF?logo=kotlin&logoColor=white)
![Status](https://img.shields.io/badge/status-prototype-lightgrey)

## Features

- Google Map with markers: tap the map, see the weather for that point
- Current weather from the OpenWeatherMap API, cached per location in Room
- Navigation drawer shell for more screens

## How it's built

`core/` holds the data layer (`WeatherRepository` with a `NetworkBoundResource`, Retrofit and Room sources), the domain layer (`Weather` model, `WeatherUseCase`), and Hilt modules. `MapsActivity` handles the map and markers.

Kotlin · MVVM · Hilt · Room · Retrofit · Google Maps SDK · Navigation Component

## Running it

You need an [OpenWeatherMap](https://openweathermap.org/api) key in the `API_KEY` build config field in `app/build.gradle`, and a Google Maps key in `AndroidManifest.xml`. Runs on API 21 or newer.

## Status

A five-commit prototype from March 2021. The map and weather lookup work; the extra drawer screens are still the template placeholders. Not maintained.
