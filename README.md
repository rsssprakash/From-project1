# From-project1
## old code

import os
import requests
from dotenv import load_dotenv

load_dotenv()

API_KEY = os.getenv("OWM_API_KEY").strip()
CITY = os.getenv("CITY", "Bengaluru")

URL = "https://api.openweathermap.org/data/2.5/weather"
params = {"q": CITY, "units": "metric", "appid": API_KEY}

try:
    response = requests.get(URL, params=params, timeout=10)
    response.raise_for_status()
    data = response.json()
    temp = data["main"]["temp"]
    feels_like = data["main"]["feels_like"]
    description = data["weather"][0]["description"]
    print(f"{CITY}: {temp}°C (feels like {feels_like}°C) — {description}")
except requests.exceptions.HTTPError as e:
    print("HTTP error:", e)
except requests.exceptions.RequestException as e:
    print("Request error:", e)

