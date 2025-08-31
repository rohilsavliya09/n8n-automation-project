# Weather Update Telegram Bot (n8n Workflow)

## Overview

This workflow automatically sends the **current weather information** of
a fixed location to a specified **Telegram chat** every day at a
scheduled time.

It uses: - Schedule Trigger → To define when the workflow should run.\
- HTTP Request → To fetch real-time weather data from OpenWeatherMap
API.\
- Telegram Node → To send the weather details to a Telegram chat.

------------------------------------------------------------------------

## Workflow Details

### 1. Schedule Trigger

-   Runs every day at **09:10 AM** (server time).\
-   Starts the workflow automatically.

### 2. HTTP Request (Weather API)

-   Calls the **OpenWeatherMap API** with latitude and longitude:

    -   Latitude: `21.554853`\
    -   Longitude: `70.703468`\

-   Units: `metric` (temperature in Celsius).\

-   Example API endpoint:

        https://api.openweathermap.org/data/2.5/weather?lat=21.554853&lon=70.703468&units=metric&appid=YOUR_API_KEY

### 3. Telegram Message

-   Sends weather details to the given **chat ID**.\

-   Message format:

        Location: {{name}}
        Temperature: {{main.temp}} °C
        Condition: {{weather[0].description}}

------------------------------------------------------------------------

## Requirements

1.  n8n Account / Instance (Self-hosted or Cloud).\
2.  OpenWeatherMap API Key (Free or Paid).\
3.  Telegram Bot Token (Create via @BotFather).\
4.  Telegram Chat ID (Find via `getUpdates` API or @userinfobot).

------------------------------------------------------------------------

## Setup Instructions

1.  Import the provided JSON file into your **n8n instance**.\
2.  Add your **OpenWeatherMap API Key** inside the HTTP Request node.\
3.  Connect your **Telegram Bot** credentials inside the Telegram node.\
4.  Replace the **chat ID** with your own Telegram chat ID.\
5.  Activate the workflow.

------------------------------------------------------------------------

## File Info

-   Workflow Name: daily-weather-notifier\
-   Workflow ID: HtoaSfZ65SO7i9QK\
-   Status: Inactive (activate manually in n8n).
