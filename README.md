# 2.12-File-Heading-Text-CSV-JSON-
1. Write 5 Spotify Songs to my_fav_songs.txt
Open my_fav_songs.txt in write mode ("w") with UTF-8 encoding and write each song followed by \n:

Python
fav_songs = [
    "Blinding Lights",
    "Midnight City",
    "Kesariya",
    "Levitating",
    "Tum Se Hi",
]

with open("my_fav_songs.txt", "w", encoding="utf-8") as f:
    for song in fav_songs:
        f.write(f"{song}\n")
2. Read my_fav_songs.txt and Print Each Song in Uppercase
Read line by line, strip trailing newlines with .rstrip("\n"), and print .upper():

Python
with open("my_fav_songs.txt", "r", encoding="utf-8") as f:
    for line in f:
        song = line.rstrip("\n")
        if song:
            print(song.upper())
3. Parse IPL Scores from CSV with csv.reader and Calculate Strike Rate
Create a sample ipl_scores.csv file (if you don't already have one) and read it with csv.reader. Convert Runs and Balls to numbers, guard against balls == 0, and round strike rate ((runs / balls) * 100) to 2 decimal places:

Python
import csv

sample_csv = """Player,Runs,Balls
Virat Kohli,72,46
Rohit Sharma,45,28
Hardik Pandya,38,19
Suryakumar Yadav,61,31
Jasprit Bumrah,6,5
"""

with open("ipl_scores.csv", "w", encoding="utf-8", newline="") as f:
    f.write(sample_csv)

with open("ipl_scores.csv", "r", encoding="utf-8", newline="") as f:
    reader = csv.reader(f)
    header = next(reader, None)  # Skip header row: Player, Runs, Balls

    for row in reader:
        if not row:
            continue
        player = row[0].strip()
        runs = int(row[1])
        balls = int(row[2])
        strike_rate = round((runs / balls) * 100, 2) if balls > 0 else 0.0
        print(f"{player}: {strike_rate:.2f}")
4. Load zomato_restaurants.json and Filter Ratings Above 4.0
Create a sample zomato_restaurants.json file if needed, parse it with json.load(), and print every restaurant with rating > 4.0:

Python
import json

sample_restaurants = [
    {"name": "Spice Route", "cuisine": "North Indian", "rating": 4.5},
    {"name": "Quick Bite Express", "cuisine": "Fast Food", "rating": 3.8},
    {"name": "Urban Tadka", "cuisine": "Gujarati", "rating": 4.2},
    {"name": "Pasta Corner", "cuisine": "Italian", "rating": 4.0},
    {"name": "Royal Biryani House", "cuisine": "Mughlai", "rating": 4.7},
]

with open("zomato_restaurants.json", "w", encoding="utf-8") as f:
    json.dump(sample_restaurants, f, indent=2)

with open("zomato_restaurants.json", "r", encoding="utf-8") as f:
    restaurants = json.load(f)

for r in restaurants:
    if r.get("rating", 0) > 4.0:
        print(r["name"])
5. Check File Existence and Print Absolute Path with pathlib
Use Path("my_fav_songs.txt") and .exists() with .resolve() to get the full path:

Python
from pathlib import Path

file_path = Path("my_fav_songs.txt")

if file_path.exists():
    print(file_path.resolve())
else:
    print("File not found")

1. Missing or Unreadable Files (FileNotFoundError, OSError)
Catch FileNotFoundError when a file may not exist yet, and OSError for broader filesystem or permission issues:

Python
from pathlib import Path


def read_song_list(filepath):
    path = Path(filepath)
    try:
        content = path.read_text(encoding="utf-8")
    except FileNotFoundError:
        print(f"Missing file: {path.resolve()}")
        return []
    except OSError as exc:
        print(f"Could not read {path}: {exc}")
        return []

    return [line.strip() for line in content.splitlines() if line.strip()]
2. Reading CSVs Safely with csv.DictReader
csv.DictReader maps each row to a dictionary using the header row as keys. That makes column access clearer than numeric indices (row[0]), while still letting you catch bad numeric conversions (ValueError), missing keys (KeyError), or csv.Error on broken quotes/delimiters:

Python
import csv
from pathlib import Path


def load_strike_rates(filepath):
    results = []
    path = Path(filepath)

    try:
        with path.open("r", encoding="utf-8", newline="") as f:
            reader = csv.DictReader(f)
            for row_num, row in enumerate(reader, start=2):
                try:
                    player = row["Player"].strip()
                    runs = int(row["Runs"])
                    balls = int(row["Balls"])
                    if balls <= 0:
                        raise ZeroDivisionError("Balls must be greater than 0")
                    sr = round((runs / balls) * 100, 2)
                    results.append({"player": player, "strike_rate": sr})
                except (KeyError, TypeError, ValueError, ZeroDivisionError) as exc:
                    print(f"Skipping malformed CSV row {row_num}: {exc}")
    except FileNotFoundError:
        print(f"CSV file not found: {path}")
    except (OSError, csv.Error) as exc:
        print(f"CSV error in {path}: {exc}")

    return results
3. Catching json.JSONDecodeError on Malformed JSON
json.load() raises json.JSONDecodeError (a subclass of ValueError) when syntax is invalid—such as trailing commas, single quotes instead of double quotes, or truncated output:

Python
import json
from pathlib import Path


def load_top_restaurants(filepath, min_rating=4.0):
    path = Path(filepath)
    try:
        with path.open("r", encoding="utf-8") as f:
            data = json.load(f)
    except FileNotFoundError:
        print(f"JSON file not found: {path}")
        return []
    except json.JSONDecodeError as exc:
        print(f"Malformed JSON at line {exc.lineno}, col {exc.colno}: {exc.msg}")
        return []
    except OSError as exc:
        print(f"Failed reading {path}: {exc}")
        return []

    if not isinstance(data, list):
        print("Expected top-level JSON array of restaurant objects.")
        return []

    top = []
    for item in data:
        if not isinstance(item, dict):
            continue
        rating = item.get("rating")
        if isinstance(rating, (int, float)) and rating > min_rating:
            top.append(item.get("name", "Unknown"))
    return top
Practical Guidelines for try/except in Data Code
Keep try blocks focused: Put only the code that can fail in the try block so you do not accidentally mask bugs in unrelated logic.

Catch specific exceptions first: Handle FileNotFoundError and json.JSONDecodeError explicitly before a broader OSError, and avoid bare except: blocks that swallow KeyboardInterrupt or typos.

Decide between skip and fail-fast: In exploratory or batch ingestion scripts, logging and skipping a bad row/file keeps the rest of the run moving; in strict data validation, raising a clear error after logging is often safer.    
