# FPL numerical review after GW16

Data collected: 2026-12-22T17:00:07.127013+00:00. Model: 0.2.0. Forecast events: 17, 18, 19, 20, 21, 22.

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

Observations: 1077; model MAE: 1.9715; four-week points-average MAE: 2.0896. Lower error is better; this is not an unbiased strategy comparison.

## Rankings by position

Projected points are model estimates, not guarantees. All horizon totals are unmultiplied player points; they are not squad gains.

### Goalkeepers

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Tzolakis | £4.7m | 4.50 | 27.21 | 80.0 |
| Verbruggen | £5.0m | 4.75 | 26.76 | 80.0 |
| Trafford | £5.2m | 3.79 | 24.96 | 80.0 |
| Raya | £6.2m | 3.32 | 20.88 | 78.7 |
| A.Becker | £5.5m | 3.28 | 20.72 | 80.0 |
| Leno | £4.5m | 3.08 | 20.21 | 80.0 |
| Roefs | £4.8m | 3.28 | 19.18 | 80.0 |
| Kinsky | £4.5m | 3.23 | 18.00 | 80.0 |
| Horníček | £5.0m | 2.63 | 17.54 | 80.0 |
| Suzuki | £5.1m | 2.81 | 16.75 | 78.9 |
| Pickford | £5.5m | 3.43 | 16.44 | 80.0 |
| Donnarumma | £5.4m | 2.43 | 16.32 | 80.0 |
| Sels | £4.9m | 2.49 | 15.26 | 80.0 |
| Petrović | £4.5m | 2.76 | 15.20 | 80.0 |
| Rushworth | £4.4m | 2.18 | 14.93 | 80.0 |

### Defenders

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| De Cuyper | £5.8m | 4.93 | 28.46 | 72.9 |
| Silva | £5.3m | 4.68 | 28.41 | 80.0 |
| Muharemović | £5.4m | 4.12 | 27.03 | 80.0 |
| Jacquet | £5.3m | 3.96 | 26.20 | 79.4 |
| Hill | £5.9m | 4.32 | 25.65 | 80.0 |
| Ajayi | £4.2m | 4.13 | 25.13 | 78.5 |
| Branthwaite | £5.5m | 4.92 | 25.08 | 76.0 |
| Hall | £5.2m | 3.87 | 25.01 | 79.9 |
| Vuskovic | £5.6m | 4.37 | 24.82 | 76.3 |
| Gabriel | £8.3m | 4.00 | 23.89 | 80.0 |
| Elvedi | £4.5m | 3.37 | 22.35 | 73.7 |
| Mendy | £4.1m | 3.59 | 21.84 | 69.8 |
| Ajer | £4.7m | 3.81 | 21.31 | 69.3 |
| Hume | £4.1m | 3.40 | 20.91 | 74.4 |
| Bogle | £4.9m | 3.11 | 20.81 | 70.2 |

### Midfielders

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Wirtz | £8.1m | 4.05 | 28.65 | 76.1 |
| B.Fernandes | £11.7m | 4.88 | 27.73 | 76.5 |
| Barnes | £6.5m | 4.49 | 27.36 | 77.7 |
| Gomez | £5.0m | 4.39 | 26.59 | 73.1 |
| Groß | £6.4m | 4.35 | 26.52 | 79.3 |
| Ødegaard | £6.8m | 4.42 | 24.25 | 72.1 |
| Gibbs-White | £8.0m | 4.45 | 24.02 | 77.0 |
| Rudoni | £5.1m | 4.17 | 23.36 | 71.2 |
| Tavernier | £6.8m | 3.44 | 22.48 | 67.9 |
| Dewsbury-Hall | £6.7m | 4.02 | 22.27 | 78.3 |
| Rogers | £8.0m | 3.84 | 21.99 | 79.6 |
| Adams | £5.0m | 3.52 | 21.91 | 73.3 |
| Neto | £6.6m | 3.81 | 21.86 | 71.5 |
| Manzambi | £6.2m | 3.27 | 21.24 | 57.9 |
| Anderson | £6.2m | 3.51 | 21.06 | 74.5 |

### Forwards

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Haaland | £15.9m | 5.23 | 30.46 | 79.7 |
| Calvert-Lewin | £6.5m | 4.81 | 29.48 | 78.2 |
| N.Jackson | £7.1m | 3.79 | 25.76 | 70.2 |
| Isak | £9.2m | 3.39 | 24.89 | 69.5 |
| Barry | £5.7m | 4.31 | 24.23 | 73.4 |
| Evanilson | £6.8m | 3.46 | 23.23 | 70.8 |
| Havertz | £7.4m | 4.18 | 22.51 | 62.4 |
| Delap | £5.3m | 3.86 | 20.71 | 59.5 |
| Thomas-Asante | £5.0m | 3.59 | 19.45 | 55.5 |
| Thiago | £7.8m | 3.30 | 17.91 | 55.1 |
| Kostoulas | £5.4m | 2.82 | 17.42 | 52.7 |
| Solanke | £5.8m | 2.96 | 16.79 | 60.0 |
| Muniz | £5.3m | 2.58 | 16.74 | 52.4 |
| Fernandez-Pardo | £5.8m | 2.19 | 13.18 | 32.2 |
| Mateta | £6.4m | 2.03 | 12.98 | 32.9 |

## Sources

- https://fantasy.premierleague.com/api/bootstrap-static/
- https://fantasy.premierleague.com/api/fixtures/
- https://fantasy.premierleague.com/api/element-summary/{player_id}/

Run `python -m fpl_planner review --force` to refresh before a deadline. Scheduling is best-effort; there is no automated FPL buying or lineup submission.
