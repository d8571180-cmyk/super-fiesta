<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Виджет погоды</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    }

    body {
      min-height: 100vh;
      display: grid;
      place-items: center;
      background: #0f172a;
      padding: 16px;
    }

    .weather-widget {
      width: 100%;
      max-width: 360px;
      background: linear-gradient(160deg, #1e293b, #0f172a);
      border: 1px solid rgba(255, 255, 255, 0.1);
      border-radius: 24px;
      padding: 22px;
      color: #f8fafc;
      box-shadow: 0 20px 40px rgba(0, 0, 0, 0.45);
    }

    .search-form {
      display: flex;
      gap: 8px;
      margin-bottom: 20px;
    }

    .search-form input {
      flex: 1;
      background: rgba(255, 255, 255, 0.08);
      border: 1px solid rgba(255, 255, 255, 0.12);
      border-radius: 12px;
      padding: 10px 14px;
      color: #fff;
      font-size: 14px;
      outline: none;
    }

    .search-form input::placeholder {
      color: #94a3b8;
    }

    .search-form button {
      background: #38bdf8;
      color: #0f172a;
      border: none;
      border-radius: 12px;
      padding: 0 16px;
      font-weight: 600;
      font-size: 14px;
      cursor: pointer;
      transition: opacity 0.2s;
    }

    .search-form button:hover {
      opacity: 0.9;
    }

    .city-name {
      font-size: 20px;
      font-weight: 700;
    }

    .condition {
      font-size: 14px;
      color: #94a3b8;
      margin-top: 2px;
    }

    .current {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin: 18px 0;
    }

    .temp {
      font-size: 52px;
      font-weight: 800;
      line-height: 1;
      letter-spacing: -2px;
    }

    .icon-badge {
      font-size: 48px;
    }

    .details {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
      background: rgba(255, 255, 255, 0.05);
      border-radius: 16px;
      padding: 12px;
      margin-bottom: 18px;
      font-size: 13px;
    }

    .detail-item span {
      display: block;
      color: #94a3b8;
      font-size: 11px;
      margin-bottom: 2px;
    }

    .forecast {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      text-align: center;
    }

    .forecast-day {
      background: rgba(255, 255, 255, 0.05);
      border-radius: 14px;
      padding: 10px 6px;
      font-size: 12px;
    }

    .forecast-day .day {
      color: #94a3b8;
      margin-bottom: 4px;
    }

    .forecast-day .f-icon {
      font-size: 20px;
      margin: 4px 0;
    }

    .forecast-day .f-temp {
      font-weight: 600;
    }

    .status {
      font-size: 13px;
      color: #f87171;
      min-height: 18px;
      margin-bottom: 8px;
    }
  </style>
</head>
<body>
  <div class="weather-widget">
    <form class="search-form" id="searchForm">
      <input type="text" id="cityInput" placeholder="Введите город (например, Москва)" required />
      <button type="submit">Найти</button>
    </form>

    <div class="status" id="status"></div>

    <div class="city-name" id="cityName">Загрузка...</div>
    <div class="condition" id="condition">—</div>

    <div class="current">
      <div class="temp" id="temp">--°</div>
      <div class="icon-badge" id="icon">⛅</div>
    </div>

    <div class="details">
      <div class="detail-item">
        <span>Влажность</span>
        <strong id="humidity">--%</strong>
      </div>
      <div class="detail-item">
        <span>Ветер</span>
        <strong id="wind">-- км/ч</strong>
      </div>
    </div>

    <div class="forecast" id="forecast"></div>
  </div>

  <script>
    const weatherCodes = {
      0: ["Ясно", "☀️"],
      1: ["Преимущественно ясно", "🌤️"],
      2: ["Переменная облачность", "⛅"],
      3: ["Пасмурно", "☁️"],
      45: ["Туман", "🌫️"],
      48: ["Изморозь", "🌫️"],
      51: ["Лёгкая морось", "🌦️"],
      61: ["Небольшой дождь", "🌧️"],
      63: ["Дождь", "🌧️"],
      65: ["Сильный дождь", "⛈️"],
      71: ["Небольшой снег", "🌨️"],
      73: ["Снег", "❄️"],
      75: ["Сильный снег", "❄️"],
      80: ["Ливень", "🌦️"],
      95: ["Гроза", "⛈️"]
    };

    const form = document.getElementById("searchForm");
    const cityInput = document.getElementById("cityInput");
    const statusEl = document.getElementById("status");

    function getWeatherInfo(code) {
      return weatherCodes[code] || ["Облачно", "🌥️"];
    }

    function formatDay(dateStr) {
      const date = new Date(dateStr + "T00:00:00");
      return date.toLocaleDateString("ru-RU", { weekday: "short" });
    }

    async function loadWeather(cityQuery) {
      statusEl.textContent = "";
      try {
        const geoRes = await fetch(
          `https://geocoding-api.open-meteo.com/v1/search?name=${encodeURIComponent(cityQuery)}&count=1&language=ru`
        );
        const geoData = await geoRes.json();

        if (!geoData.results || geoData.results.length === 0) {
          statusEl.textContent = "Город не найден";
          return;
        }

        const place = geoData.results[0];
        const weatherRes = await fetch(
          `https://api.open-meteo.com/v1/forecast?latitude=${place.latitude}&longitude=${place.longitude}&current=temperature_2m,relative_humidity_2m,weather_code,wind_speed_10m&daily=weather_code,temperature_2m_max,temperature_2m_min&timezone=auto`
        );
        const weatherData = await weatherRes.json();

        const current = weatherData.current;
        const [desc, icon] = getWeatherInfo(current.weather_code);

        document.getElementById("cityName").textContent = place.name;
        document.getElementById("condition").textContent = desc;
        document.getElementById("temp").textContent = `${Math.round(current.temperature_2m)}°`;
        document.getElementById("icon").textContent = icon;
        document.getElementById("humidity").textContent = `${current.relative_humidity_2m}%`;
        document.getElementById("wind").textContent = `${Math.round(current.wind_speed_10m)} км/ч`;

        const forecastEl = document.getElementById("forecast");
        forecastEl.innerHTML = "";

        for (let i = 1; i <= 3; i++) {
          const [, fIcon] = getWeatherInfo(weatherData.daily.weather_code[i]);
          const maxT = Math.round(weatherData.daily.temperature_2m_max[i]);
          const minT = Math.round(weatherData.daily.temperature_2m_min[i]);

          const card = document.createElement("div");
          card.className = "forecast-day";
          card.innerHTML = `
            <div class="day">${formatDay(weatherData.daily.time[i])}</div>
            <div class="f-icon">${fIcon}</div>
            <div class="f-temp">${maxT}° / ${minT}°</div>
          `;
          forecastEl.appendChild(card);
        }
      } catch (err) {
        statusEl.textContent = "Ошибка загрузки данных";
      }
    }

    form.addEventListener("submit", (e) => {
      e.preventDefault();
      const query = cityInput.value.trim();
      if (query) loadWeather(query);
    });

    // Город по умолчанию при открытии
    loadWeather("Москва");
  </script>
</body>
</html>
