# Air Quality Index Forecast Dashboard

> Built by Sahasra Mallidi, a Grade 10 student interested in AI, engineering, and public health.  
> I started this project because I wanted to know whether tomorrow’s air would actually be safe to breathe — and along the way, I learned that building something useful is much messier than it looks online.

This project combines live environmental data, time-series forecasting, and an interactive web dashboard to predict future air quality conditions for cities around the world.

---

# Overview

This dashboard predicts future air quality using real PM2.5 pollution data and machine learning forecasting models.

Users can:
- Select a city
- View current PM2.5 pollution levels
- Forecast AQI for the next 24–168 hours
- See health risk categories and advisories
- Understand whether future air conditions may be safe, moderate, or unhealthy

The project was designed to make air quality forecasting easier to understand for everyday users, not just people familiar with environmental science.

---

# Why I Built This

I became interested in air pollution after reading about how poor air quality contributes to millions of deaths worldwide every year.

Most AQI apps only show the current air quality, but by the time someone checks it, they may already be outside exercising, commuting, or spending time in unhealthy conditions.

I wanted to build something more proactive:

> What if people could see dangerous air quality coming before it happened?

That question became the foundation for this project.

---

# My Development Journey

## Attempt 1 — One Forecasting Model for Every City

My first approach was simple:
- Train an ARIMA model on a PM2.5 dataset
- Use that model to predict AQI for any city

I used the UCI Beijing PM2.5 dataset because it contained several years of hourly pollution data.

At first, everything seemed to work.

Then I realized a major problem:
the dataset only contained pollution data from China.

That meant if a user selected New York or Mumbai, the forecasts would still be influenced by Beijing’s climate, pollution patterns, and geography. The predictions might look realistic, but scientifically they would not make sense.

That forced me to redesign the entire system.

---

## Attempt 2 — Dynamic City-Specific Forecasting

Instead of training one global model, the dashboard now:
1. Fetches recent PM2.5 data for the selected city using the OpenAQ API
2. Trains the model using that city’s actual historical data
3. Generates a city-specific forecast

This means:
- New York forecasts use New York data
- Delhi forecasts use Delhi data
- Tokyo forecasts use Tokyo data

The forecasts became much more realistic and location-aware.

---

## API Problems and Debugging

One of the biggest issues happened when I discovered the OpenAQ API version I was using had been deprecated.

The dashboard still displayed charts because it silently fell back to placeholder data, so I initially thought everything was working correctly.

After adding logging, I found the API response:

```json
{"detail": "Not Found"}
```

I migrated the project from OpenAQ v2 to OpenAQ v3 and redesigned the sensor lookup logic using geographic bounding boxes.

```python
CITIES = {
    "New Delhi, India": {"bbox": "76.8,28.4,77.4,28.9"},
    "New York, USA":    {"bbox": "-74.3,40.5,-73.7,40.9"},
}
```

I also added filtering logic to ignore inactive sensors with outdated readings.

### What I Learned
A request that does not crash is not automatically successful. Always inspect the actual data returned.

---

## Working With Messy Data

When building the offline historical-data pipeline, I assumed the dataset contained:
- A `datetime` column
- A `pm25` column

It had neither.

Instead:
- Time was split into `year`, `month`, `day`, and `hour`
- PM2.5 readings were stored across multiple monitoring station columns

I fixed this by rebuilding the datetime values and averaging all PM2.5 station columns into one feature.

```python
df["datetime"] = pd.to_datetime(
    dict(year=df["year"], month=df["month"], day=df["day"], hour=df["hour"])
)

pm_cols = [c for c in df.columns if c.startswith("PM_")]
df["pm25"] = df[pm_cols].mean(axis=1)
```

### What I Learned
Always inspect the dataset before writing the processing pipeline.

---

## When the Forecasting Model Failed

ARIMA models require enough historical data to detect repeating patterns.

Some cities only had around 30 hours of recent data available, which caused the seasonal forecasting model to fail.

To solve this, I created a fallback cascade of progressively simpler models:

```python
_CANDIDATE_CONFIGS = [
    ((1, 1, 1), (1, 0, 0, 24)),
    ((1, 1, 1), (0, 1, 0, 24)),
    ((2, 1, 2), (0, 0, 0, 0)),
    ((1, 1, 0), (0, 0, 0, 0)),
]
```

If the more advanced model fails, the system automatically tries simpler configurations until one works successfully.

### What I Learned
Good engineering is not just about ideal scenarios. It is about building systems that still function under imperfect conditions.

---

## Streamlit Caching Bug

Another difficult issue occurred when changing cities in the dashboard:
- The graph updated correctly
- But the AQI summary cards still displayed stale values

The issue turned out to be related to Streamlit caching.

I discovered that Streamlit ignores function parameters beginning with underscores when building cache keys. Because my DataFrame parameter was named `_df`, the cache never refreshed correctly.

I redesigned the caching system so only simple parameters crossed cache boundaries.

### What I Learned
Framework features are powerful, but assumptions can create difficult bugs. Reading documentation carefully matters.

---

## Designing for Real Users

At one point I realized:
most users would not understand what PM2.5 or AQI numbers actually mean.

To make the dashboard more accessible, I added:
- AQI health category explanations
- Color-coded warnings
- Health advisory banners
- PM2.5 educational descriptions

For example:

> “AQI forecast to reach ‘Unhealthy’ tomorrow. Sensitive groups should reduce prolonged outdoor activity.”

This helped transform the project from a technical experiment into something more user-focused.

---

## Building a Synthetic Data Backup

After experiencing multiple API failures, I added a synthetic data generator as a final fallback system.

If no live or historical data is available, the dashboard generates realistic PM2.5 patterns using:
- Seasonal pollution trends
- Weekly traffic cycles
- Daily rush-hour peaks
- Random environmental variation

This keeps the application functional even during outages.

### What I Learned
Reliable systems need backup plans. A working fallback is better than a broken “real” system.

---

# How I Used AI

I used Claude AI throughout this project, but mainly as a learning and debugging assistant rather than a code generator.

I used AI to:
- Understand forecasting concepts
- Learn why bugs were happening
- Explore ARIMA model behavior
- Improve my debugging process

For example:
- I asked why time-series models require minimum data lengths
- I asked how Streamlit generates cache keys internally

Instead of asking:
> “Fix this for me”

I tried to ask:
> “Help me understand why this is happening”

That approach helped me learn much more deeply from each issue.

---

# Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Main programming language |
| Streamlit | Interactive dashboard |
| ARIMA (statsmodels) | Time-series forecasting |
| Plotly | Data visualization |
| OpenAQ v3 API | Live PM2.5 sensor data |
| pandas | Data cleaning and processing |
| UCI PM2.5 Dataset | Historical backup dataset |
| Claude AI | Learning concepts and debugging |

---

# Getting Started

## Clone the Repository

```bash
git clone <repo-url>
cd aqi-forecast-dashboard
```

## Install Dependencies

```bash
pip install -r requirements.txt
```

## Run the Dashboard

```bash
streamlit run dashboard/app.py
```

The dashboard will open locally at:

```text
http://localhost:8501
```

---

# Using Historical Data Only

The dashboard can run fully offline using the included UCI historical dataset.

---

# Using Live OpenAQ Data

Create a free OpenAQ account and add your API key to a `.env` file:

```env
OPENAQ_API_KEY=your_key_here
```

---

# Future Improvements

If I continue developing this project, I would like to:
- Add deep learning forecasting models such as LSTMs
- Include weather variables like humidity and wind speed
- Deploy the dashboard publicly online
- Add AQI notification alerts
- Compare forecasting accuracy across multiple models

---

# Key Lessons I Learned

1. Always inspect the dataset before writing processing code  
2. A technically correct model is not always meaningful for the real-world problem  
3. Fallback systems are essential for reliability  
4. Documentation matters more than assumptions  
5. Good software design includes thinking about users, not just algorithms  

---

# Data Sources

- OpenAQ API: https://api.openaq.org
- UCI Beijing PM2.5 Dataset: https://archive.ics.uci.edu/dataset/381/beijing+pm2+5+data
- US EPA AQI Documentation: https://www.airnow.gov/sites/default/files/2020-05/aqi-technical-assistance-document-sept2018.pdf

---

# License

MIT License