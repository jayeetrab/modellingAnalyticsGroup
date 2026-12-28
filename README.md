# Last-mile delivery optimiser

Plans delivery routes that produce the least CO2, using Amazon last-mile route data. This was an MSc Business Analytics group project at the University of Bristol.

## How it works

It treats the problem as a capacitated vehicle routing problem and solves it as a mixed-integer linear programme.

1. Load one route from the dataset, with up to 25 customers.
2. Work out the straight-line (haversine) distance between every pair of stops.
3. Choose the routes with the lowest total emissions, where every customer is visited once and no van is over capacity.
4. Report each route's stops, distance and CO2.

## Run it

```bash
pip install "pulp<3"
python main.py
```

## Settings

These are in `config.py`:

| Setting | Default |
|---|---|
| Customers | 25 |
| Vehicles | 4 |
| Vehicle capacity | 60 units |
| Emissions | 0.25 kg CO2 per km |

## Files

| File | Purpose |
|---|---|
| `data_loader.py` | Loads and prepares one route |
| `distance.py` | Calculates distances between stops |
| `model.py` | Defines the optimisation model |
| `solver.py` | Extracts routes and calculates emissions |
| `main.py` | Runs everything |

## Limits

Distances are straight lines rather than road distances, and emissions are a fixed rate per km. Treat the results as comparisons between routes, not exact figures.
