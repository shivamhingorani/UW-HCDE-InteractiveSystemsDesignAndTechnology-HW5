# Homework 5 — RESTful APIs and Web Data

**Course:** HCDE 310: Interactive Systems Design and Technology  
**Institution:** University of Washington  
**Term:** Autumn 2020

---

## Overview

An introduction to consuming REST APIs in Python: constructing URLs with query parameters, fetching remote data with `urllib`, parsing JSON responses, handling HTTP errors, and writing a standalone application that calls a third-party API of your own choosing.

### `hw5exercises.py` — Sunrise/Sunset API Exercises

A guided walkthrough of the full REST API request cycle using the [Sunrise-Sunset.org API](https://sunrise-sunset.org/api), which returns sunrise, sunset, and day-length data for any latitude/longitude and date.

**Exercises 1a–1b — URL construction.** Encodes `lat`/`lng` parameters into a query string with `urllib.parse.urlencode()`, then concatenates the string onto the base URL.

**Exercise 2 — Fetching data.** Opens the constructed URL with `urllib.request.urlopen()` and reads the raw response bytes.

**Exercise 3 — JSON parsing.** Converts the response string to a Python dictionary with `json.loads()` and pretty-prints it with `json.dumps(sort_keys=True, indent=2)`.

**Exercise 4 — Field extraction.** Pulls the `sunrise`, `sunset`, and `day_length` fields out of the nested results dictionary and prints them.

**Exercise 5a — `get_day_data()`.** Generalizes the above into a reusable function accepting `lat`, `lng`, `date` (optional), and `formatted` (defaults to `0` for ISO 8601 output). Builds and fires the request, returning the parsed JSON dictionary.

**Exercise 5b — `compare_day_lengths()`.** Compares the day length between two dates at a given location by calling `get_day_data()` twice, computing the difference in seconds, and printing a natural-language sentence (`"will be N seconds shorter/longer than"`).

**Exercises 6a–6d — Error handling.** Wraps `urlopen()` calls in `try/except` blocks for `urllib.error.URLError`, distinguishing network failures (`reason`) from HTTP errors (`code`). Implements `get_day_data_safe()` and `compare_day_lengths_safe()` as error-tolerant wrappers that return `None` and print diagnostic messages on failure.

### `hw5application.py` — Best Buy Developer API

A standalone application built on the Best Buy Developer API that searches Best Buy's inventory for Apple products and prints a price list for each.

**`bestBuyREST(product, manufacturer, ...)`** — Constructs a Best Buy API search URL, limiting results to a curated set of fields (name, price, availability, ratings, image, etc.) and firing it through a `safe_get()` wrapper. Returns the `products` list from the JSON response, or `None` on error.

**`priceSheet(searchResults)`** — Takes a list of product dictionaries and formats them as a `{name: "$price"}` JSON map using `pretty()`. Returns `None` if the input is `None`.

The script loops over five Apple product categories (`mac`, `ipad`, `iphone`, `watch`, `airpods`), prints the top-10 price results for each, and inserts a `time.sleep(1)` between calls to avoid triggering the API's rate limiter.

### `hw5writeup.md` — Application Write-Up

A short write-up describing the Best Buy API application: what the two functions do, how they compose, and what the expected output looks like, with a sample run showing prices for Mac, iPad, iPhone, Watch, and AirPods results.

---

## Repository Structure

```
HW5/
├── README.md         ← you are here
├── hw5writeup.md     ← written description of the application and its output
└── src/              ← private submodule (source code)
```

> **A note on academic integrity:** Source code is kept private to protect the integrity of UW's HCDE 310 course. If you are a recruiter or collaborator and would like to review the code, please reach out directly.

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Python 3 | Runtime |
| `urllib.parse` | Encoding query parameters into URL strings |
| `urllib.request` | Fetching data from REST API endpoints |
| `urllib.error` | Catching HTTP and network errors gracefully |
| `json` (stdlib) | Parsing JSON API responses |
| `time.sleep()` | Rate-limit compliance between Best Buy API calls |
| Sunrise-Sunset.org API | Exercise data source (no auth required) |
| Best Buy Developer API | Application data source (API key required) |
