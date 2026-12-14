# AI Trip Planner

A Python command-line prototype for planning a trip around local festivals. Browse events by country or month, compare seasonal highlights or answer prompts to build a personalized itinerary.

**Key technologies** · Python 3, the standard library and a bundled festival dataset.

## How to run

From the repository root, run these commands with Python 3 installed.

```sh
cd OneDrive/Desktop/Ai-Trip-planner--main
python main.py
```

The prototype uses the Python standard library. Start by exploring festivals for a month, then use a destination from the results when planning a trip.

## Sample output

Choose **2** (Explore World Festivals), then **1** (Month), and enter **March**. The first two results in the bundled dataset are shown below.

```text
🎪 Festivals in March:
==================================================

🎭 Holi Festival
   🌍 Country: India
   📝 Description: Festival of Colors
   💰 Budget: budget-friendly
------------------------------

🎭 Cherry Blossom Festival
   🌍 Country: Japan
   📝 Description: Beautiful pink sakura blooms
   💰 Budget: moderate
------------------------------
```

## How it works

| File | Responsibility |
| --- | --- |
| [main.py](OneDrive/Desktop/Ai-Trip-planner--main/main.py) | Displays the menu and collects travel preferences |
| [trip_planner.py](OneDrive/Desktop/Ai-Trip-planner--main/trip_planner.py) | Builds the itinerary and estimates costs |
| [festival_data.py](OneDrive/Desktop/Ai-Trip-planner--main/festival_data.py) | Supplies festival listings for the country and month filters |

Dates come from the bundled data. Costs are estimates and can vary between runs. The prototype does not make reservations or check live availability.
