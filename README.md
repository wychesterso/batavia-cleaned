# V2

Notes:
* Added column "month" to identify which of the 3 months the replicate/treatment is from.
* 2nd month nutrient data is sus -- acid consumption is missing entirely, and nutrient solution addition is abnormally low and has missing timestamp

Stats:
* 3 months
* Each month has 4-6 replicate/treatment combinations
* Each combination has 10-12 plants
* 193 plants total

# V1

Parsed from the Batavia lettuce growth dataset.

Each row represents **one plant** grown under one **replicate & treatment**.

Stats:
* 3 replicates, 2 treatments each
* 72 plants total

---

## Cleaned Dataset

### Identifiers

* **replicate** – Experimental replicate (1–3)
* **treatment** – Treatment group (T1, T2)
* **plant_no** – Plant id within each replicate/treatment (1–12)

---

### Environmental Variables

Aggregated statistics from daily water and air quality measurements during the growth period.

mean / std / min / max for each of the following:

* **avg_EC** – Electrical conductivity of nutrient solution
* **avg_TDS** – Total dissolved solids
* **avg_water_temp** – Water temperature
* **avg_pH** – Nutrient solution pH
* **avg_air_temp** – Air temperature
* **avg_lux** – Light intensity
* **avg_RH** – Relative humidity

---

### Nutrients

Cumulative inputs over the experiment:

* **total_nutrient_ml** – Total nutrient solution (A+B) added (mL)
* **total_acid_ml** – Total acid used for pH adjustment (mL)
* **total_water_L** – Total water added (L)

---

### Plant Growth Outcomes

Harvest measurements (what we are predicting):

* **total_weight** – Total plant biomass (g)
* **plant_height** – Plant height (cm)
* **head_diameter** – Average head diameter (cm)
* **num_leaves** – Number of leaves

These are also available but I excluded for now:

* Shoot length (cm)
* Root length (cm)
* Stem diameter (cm)
* Shoot weight before removing wilted leaves (g)
* Shoot weight after removing wilted leaves (g)
* Root weight (g)

# Source
Original data sourced from https://data.mendeley.com/datasets/g6cm3v3wdp/5

Shalash, Omar; Hassan, Nayira; Métwalli, Ahmed; Elhefny, Alia (2025), “HydroGrowNet of Batavia Dataset”, Mendeley Data, V5, doi: 10.17632/g6cm3v3wdp.5
