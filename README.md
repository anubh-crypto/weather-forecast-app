# weather-forecast-app
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>Weather Forecast App</title>

  <style>

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, sans-serif;
    }

    body {
      min-height: 100vh;
      background: linear-gradient(135deg, #38bdf8, #2563eb);
      color: white;
      padding: 30px 15px;
    }

    .container {
      max-width: 1100px;
      margin: auto;
    }

    /* Header */

    header {
      text-align: center;
      margin-bottom: 30px;
    }

    header h1 {
      font-size: 42px;
      margin-bottom: 8px;
    }

    header p {
      color: #dbeafe;
      font-size: 16px;
    }

    /* Search */

    .search-box {
      display: flex;
      max-width: 650px;
      margin: 25px auto;
      gap: 10px;
    }

    .search-box input {
      flex: 1;
      padding: 15px 18px;
      border: none;
      border-radius: 10px;
      outline: none;
      font-size: 16px;
    }

    .search-box button {
      padding: 15px 25px;
      border: none;
      border-radius: 10px;
      background: #0f172a;
      color: white;
      font-weight: bold;
      cursor: pointer;
    }

    .search-box button:hover {
      background: #1e293b;
    }

    /* Current Weather */

    .current-weather {
      background: rgba(255, 255, 255, 0.18);
      backdrop-filter: blur(10px);
      border-radius: 20px;
      padding: 30px;
      text-align: center;
      box-shadow: 0 10px 30px rgba(0,0,0,0.15);
    }

    .city {
      font-size: 30px;
      margin-bottom: 5px;
    }

    .date {
      color: #dbeafe;
      margin-bottom: 20px;
    }

    .weather-icon {
      width: 100px;
      height: 100px;
    }

    .temperature {
      font-size: 65px;
      font-weight: bold;
    }

    .description {
      font-size: 20px;
      text-transform: capitalize;
      margin: 8px 0 25px;
    }

    /* Weather Details */

    .details {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 15px;
    }

    .detail {
      background: rgba(255,255,255,0.15);
      padding: 18px;
      border-radius: 12px;
    }

    .detail span {
      display: block;
      color: #dbeafe;
      font-size: 14px;
      margin-bottom: 7px;
    }

    .detail strong {
      font-size: 20px;
    }

    /* Forecast */

    .forecast-title {
      font-size: 28px;
      margin: 35px 0 20px;
      text-align: center;
    }

    .forecast {
      display: grid;
      grid-template-columns: repeat(5, 1fr);
      gap: 15px;
    }

    .forecast-card {
      background: rgba(255,255,255,0.18);
      backdrop-filter: blur(8px);
      border-radius: 15px;
      padding: 20px;
      text-align: center;
      transition: 0.3s;
    }

    .forecast-card:hover {
      transform: translateY(-5px);
      background: rgba(255,255,255,0.25);
    }

    .forecast-card h3 {
      font-size: 16px;
      margin-bottom: 10px;
    }

    .forecast-card img {
      width: 65px;
      height: 65px;
    }

    .forecast-temp {
      font-size: 23px;
      font-weight: bold;
      margin: 8px 0;
    }

    .forecast-description {
      font-size: 13px;
      text-transform: capitalize;
      color: #e0f2fe;
    }

    /* Message */

    .message {
      text-align: center;
      margin: 20px;
      font-size: 17px;
    }

    /* Footer */

    footer {
      text-align: center;
      margin-top: 40px;
      color: #dbeafe;
    }

    /* Responsive */

    @media (max-width: 800px) {

      .forecast {
        grid-template-columns: repeat(2, 1fr);
      }

      .details {
        grid-template-columns: 1fr;
      }

      header h1 {
        font-size: 32px;
      }

    }

    @media (max-width: 500px) {

      body {
        padding: 20px 10px;
      }

      .search-box {
        flex-direction: column;
      }

      .search-box button {
        width: 100%;
      }

      .forecast {
        grid-template-columns: 1fr;
      }

      .temperature {
        font-size: 52px;
      }

    }

  </style>

</head>


<body>

  <div class="container">

    <!-- HEADER -->

    <header>

      <h1>🌤️ Weather Forecast</h1>

      <p>
        Search for any city to see the latest weather
      </p>

    </header>


    <!-- SEARCH -->

    <div class="search-box">

      <input
        type="text"
        id="cityInput"
        placeholder="Enter city name..."
        value="Lucknow"
        onkeypress="handleEnter(event)"
      >

      <button onclick="getWeather()">
        Search
      </button>

    </div>


    <!-- MESSAGE -->

    <div id="message" class="message"></div>


    <!-- CURRENT WEATHER -->

    <section class="current-weather">

      <h2 class="city" id="city">
        Loading...
      </h2>

      <p class="date" id="date"></p>

      <img
        id="weatherIcon"
        class="weather-icon"
        src=""
        alt="Weather"
      >

      <div class="temperature">
        <span id="temperature">--</span>°C
      </div>

      <div
        class="description"
        id="description">
        --
      </div>


      <!-- DETAILS -->

      <div class="details">

        <div class="detail">

          <span>💧 Humidity</span>

          <strong>
            <span id="humidity">--</span>%
          </strong>

        </div>


        <div class="detail">

          <span>💨 Wind Speed</span>

          <strong>
            <span id="wind">--</span> m/s
          </strong>

        </div>


        <div class="detail">

          <span>🌡️ Feels Like</span>

          <strong>
            <span id="feelsLike">--</span>°C
          </strong>

        </div>

      </div>

    </section>


    <!-- FORECAST -->

    <h2 class="forecast-title">
      5-Day Forecast
    </h2>

    <section
      class="forecast"
      id="forecast">
    </section>


    <!-- FOOTER -->

    <footer>

      <p>
        Weather Forecast App • Built with HTML, CSS & JavaScript
      </p>

    </footer>

  </div>


  <script>

    /*
      IMPORTANT:
      Replace the text below with your OpenWeather API key.
    */

    const API_KEY = "YOUR_API_KEY";


    // Get weather

    async function getWeather() {

      const cityInput =
        document.getElementById("cityInput");

      const city =
        cityInput.value.trim();


      if (!city) {

        showMessage("Please enter a city name.");

        return;

      }


      if (API_KEY === "YOUR_API_KEY") {

        showMessage(
          "Please add your OpenWeather API key in the code."
        );

        return;

      }


      showMessage("Loading weather...");


      try {

        // Current weather API

        const currentURL =
          `https://api.openweathermap.org/data/2.5/weather?q=${encodeURIComponent(city)}&appid=${API_KEY}&units=metric`;


        const currentResponse =
          await fetch(currentURL);


        if (!currentResponse.ok) {

          throw new Error(
            "City not found"
          );

        }


        const currentData =
          await currentResponse.json();


        // Display current weather

        displayCurrentWeather(
          currentData
        );


        // 5 day / 3 hour forecast

        const forecastURL =
          `https://api.openweathermap.org/data/2.5/forecast?q=${encodeURIComponent(city)}&appid=${API_KEY}&units=metric`;


        const forecastResponse =
          await fetch(forecastURL);


        if (!forecastResponse.ok) {

          throw new Error(
            "Forecast unavailable"
          );

        }


        const forecastData =
          await forecastResponse.json();


        displayForecast(
          forecastData
        );


        showMessage("");

      }

      catch (error) {

        showMessage(
          "❌ " + error.message +
          ". Please check the city name and API key."
        );

      }

    }


    // Display current weather

    function displayCurrentWeather(data) {

      document.getElementById("city")
        .textContent =
        `${data.name}, ${data.sys.country}`;


      document.getElementById("date")
        .textContent =
        new Date().toLocaleDateString(
          "en-IN",
          {
            weekday: "long",
            year: "numeric",
            month: "long",
            day: "numeric"
          }
        );


      document.getElementById("temperature")
        .textContent =
        Math.round(data.main.temp);


      document.getElementById("description")
        .textContent =
        data.weather[0].description;


      document.getElementById("humidity")
        .textContent =
        data.main.humidity;


      document.getElementById("wind")
        .textContent =
        data.wind.speed;


      document.getElementById("feelsLike")
        .textContent =
        Math.round(data.main.feels_like);


      document.getElementById("weatherIcon")
        .src =
        `https://openweathermap.org/img/wn/${data.weather[0].icon}@2x.png`;

    }


    // Display forecast

    function displayForecast(data) {

      const forecast =
        document.getElementById("forecast");


      forecast.innerHTML = "";


      /*
        OpenWeather's standard forecast endpoint
        returns forecasts every 3 hours.

        We select approximately one forecast
        for each day.
      */

      const dailyForecast = {};


      data.list.forEach(item => {

        const date =
          item.dt_txt.split(" ")[0];


        if (!dailyForecast[date]) {

          dailyForecast[date] = item;

        }

      });


      const days =
        Object.values(dailyForecast)
          .slice(0, 5);


      days.forEach(day => {

        const date =
          new Date(day.dt * 1000);


        const card =
          document.createElement("div");


        card.className =
          "forecast-card";


        card.innerHTML = `

          <h3>
            ${date.toLocaleDateString(
              "en-IN",
              {
                weekday: "short"
              }
            )}
          </h3>

          <p>
            ${date.toLocaleDateString(
              "en-IN",
              {
                day: "numeric",
                month: "short"
              }
            )}
          </p>

          <img
            src="https://openweathermap.org/img/wn/${day.weather[0].icon}@2x.png"
            alt="${day.weather[0].description}"
          >

          <div class="forecast-temp">
            ${Math.round(day.main.temp)}°C
          </div>

          <div class="forecast-description">
            ${day.weather[0].description}
          </div>

        `;


        forecast.appendChild(card);

      });

    }


    // Show messages

    function showMessage(text) {

      document.getElementById("message")
        .textContent = text;

    }


    // Enter key search

    function handleEnter(event) {

      if (event.key === "Enter") {

        getWeather();

      }

    }


    // Load initial weather

    getWeather();

  </script>

</body>

</html>
