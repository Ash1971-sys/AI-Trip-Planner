# AI Trip Planner

## Overview

Plan a trip around a festival instead of starting with a destination. This command-line prototype filters festivals by month or country and suggests an itinerary based on your preferences and budget.

## Tech stack

Python 3 and the standard library. The [festival data](OneDrive/Desktop/Ai-Trip-planner--main/festival_data.py) and [planning logic](OneDrive/Desktop/Ai-Trip-planner--main/trip_planner.py) are bundled with the application.

## Quick start

```sh
git clone https://github.com/Ash1971-sys/AI-Trip-Planner.git
cd AI-Trip-Planner/OneDrive/Desktop/Ai-Trip-planner--main
python main.py
```

## Preview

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

The dates come from the bundled data. Costs are estimates. The prototype does not check live availability or make bookings.
