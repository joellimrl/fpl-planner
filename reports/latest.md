# FPL numerical review after GW18

Data collected: 2027-01-01T20:56:23.742088+00:00. Model: 0.2.0. Forecast events: 20, 21, 22, 23, 24, 25.

This public report contains league-wide research only, never a private squad or personalised transfer plan.

## Model limitations

- Uncalibrated v1 statistical model; no demonstrated predictive advantage.
- Current availability flags are applied throughout the horizon; return dates are not inferred.
- Opponent adjustment uses smoothed match goals, not a fitted xG team model.
- xA approximates FPL assists; bonus, saves and threshold probabilities use smoothed historical rates.
- Forecasts use complete, data-checked gameweeks only; no cup workload or training news.
- Optimiser ignores automatic substitutions and vice-captain fallback; bench points are not counted.
- Future prices are held constant; no chip optimisation; max two transfers per gameweek.

## Retrospective forecast check

Retrospective check of historical rows, not a decision backtest: current player clubs/positions and current data revisions can leak metadata. Historical injuries, prices and squad finances are unavailable. Availability is neutralised. No predictive superiority is claimed.

Observations: 1109; model MAE: 1.9017; four-week points-average MAE: 2.0343. Lower error is better; this is not an unbiased strategy comparison.

## Rankings by position

Projected points are model estimates, not guarantees. All horizon totals are unmultiplied player points; they are not squad gains.

### Goalkeepers

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Verbruggen | £5.0m | 4.41 | 24.70 | 80.2 |
| Trafford | £5.3m | 3.74 | 24.19 | 80.2 |
| Tzolakis | £4.8m | 4.12 | 24.01 | 80.2 |
| Kinsky | £4.5m | 4.03 | 22.84 | 80.2 |
| A.Becker | £5.5m | 3.82 | 21.33 | 80.2 |
| Roefs | £4.8m | 3.54 | 21.25 | 80.2 |
| Leno | £4.5m | 3.68 | 19.17 | 80.2 |
| Raya | £6.2m | 3.09 | 19.05 | 79.2 |
| Suzuki | £5.1m | 3.08 | 18.81 | 79.4 |
| Horníček | £5.0m | 2.98 | 18.29 | 80.2 |
| Kelleher | £5.0m | 2.58 | 17.23 | 63.8 |
| Petrović | £4.5m | 2.00 | 16.18 | 80.2 |
| Pickford | £5.4m | 2.53 | 16.05 | 80.2 |
| Walton | £4.4m | 2.91 | 15.02 | 76.1 |
| Rushworth | £4.4m | 2.56 | 14.91 | 80.2 |

### Defenders

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Silva | £5.3m | 3.56 | 27.48 | 80.2 |
| De Cuyper | £5.9m | 4.80 | 26.79 | 70.9 |
| Vuskovic | £5.7m | 4.72 | 26.51 | 77.5 |
| Elvedi | £4.6m | 4.03 | 25.95 | 74.1 |
| Muharemović | £5.6m | 3.96 | 25.63 | 80.2 |
| Jacquet | £5.4m | 4.19 | 23.97 | 79.8 |
| Branthwaite | £5.5m | 3.92 | 23.77 | 77.4 |
| Van den Berg | £4.9m | 3.47 | 23.72 | 71.6 |
| Hall | £5.3m | 3.96 | 23.58 | 80.1 |
| Bogle | £5.0m | 3.53 | 22.99 | 73.3 |
| Van Hecke | £5.1m | 3.98 | 22.98 | 69.9 |
| Justin | £4.6m | 3.47 | 22.61 | 69.7 |
| Ajayi | £4.2m | 3.80 | 22.37 | 79.1 |
| Gabriel | £8.4m | 3.47 | 21.73 | 80.2 |
| Ajer | £4.8m | 3.00 | 21.05 | 72.6 |

### Midfielders

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Wirtz | £8.1m | 4.54 | 28.59 | 69.1 |
| Barnes | £6.8m | 5.08 | 28.35 | 77.8 |
| Szoboszlai | £6.9m | 4.48 | 27.96 | 70.5 |
| B.Fernandes | £11.8m | 4.76 | 26.49 | 77.7 |
| Groß | £6.4m | 4.41 | 25.65 | 79.7 |
| Gibbs-White | £7.9m | 4.34 | 25.51 | 78.1 |
| Ødegaard | £6.9m | 3.90 | 24.36 | 74.6 |
| Gomez | £5.1m | 4.11 | 24.00 | 71.1 |
| McGinn | £5.3m | 3.63 | 23.72 | 72.8 |
| Adams | £5.0m | 3.49 | 23.17 | 75.4 |
| Manzambi | £6.4m | 3.56 | 23.00 | 63.2 |
| Rogers | £8.2m | 3.99 | 22.06 | 79.9 |
| Neto | £6.6m | 4.00 | 21.75 | 73.2 |
| Dewsbury-Hall | £6.6m | 3.78 | 21.43 | 79.0 |
| Rudoni | £5.0m | 3.76 | 20.98 | 62.1 |

### Forwards

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Haaland | £15.9m | 4.41 | 29.07 | 79.9 |
| N.Jackson | £7.0m | 4.29 | 28.25 | 70.2 |
| Calvert-Lewin | £6.6m | 4.46 | 27.47 | 75.6 |
| Isak | £9.0m | 4.00 | 26.00 | 71.9 |
| Havertz | £7.6m | 3.71 | 23.25 | 65.2 |
| Thiago | £8.0m | 3.10 | 21.89 | 62.5 |
| Kostoulas | £5.4m | 3.61 | 21.31 | 57.2 |
| Barry | £5.6m | 3.79 | 21.01 | 64.7 |
| Evanilson | £6.5m | 2.87 | 20.79 | 64.4 |
| Delap | £5.3m | 3.34 | 19.88 | 65.6 |
| Thomas-Asante | £5.0m | 3.37 | 18.27 | 54.8 |
| Muniz | £5.3m | 2.65 | 16.75 | 60.6 |
| Solanke | £5.8m | 2.70 | 16.66 | 56.1 |
| Fernandez-Pardo | £5.8m | 2.74 | 15.16 | 45.2 |
| Ezenwata | £4.5m | 2.75 | 14.40 | 48.5 |

## Sources

- https://fantasy.premierleague.com/api/bootstrap-static/
- https://fantasy.premierleague.com/api/fixtures/
- https://fantasy.premierleague.com/api/element-summary/{player_id}/

Run `python -m fpl_planner review --force` to refresh before a deadline. Scheduling is best-effort; there is no automated FPL buying or lineup submission.
