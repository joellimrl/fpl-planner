# FPL numerical review after GW16

Data collected: 2026-12-26T15:47:35.541054+00:00. Model: 0.2.0. Forecast events: 18, 19, 20, 21, 22, 23.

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
| Tzolakis | £4.7m | 4.56 | 27.27 | 80.0 |
| Verbruggen | £5.0m | 4.63 | 26.19 | 80.0 |
| Trafford | £5.2m | 4.15 | 25.61 | 80.0 |
| A.Becker | £5.5m | 2.91 | 21.23 | 80.0 |
| Leno | £4.5m | 3.27 | 20.44 | 80.0 |
| Raya | £6.2m | 3.75 | 20.38 | 78.7 |
| Roefs | £4.8m | 3.09 | 19.25 | 80.0 |
| Kinsky | £4.5m | 2.73 | 18.50 | 80.0 |
| Horníček | £5.0m | 3.45 | 17.53 | 80.0 |
| Suzuki | £5.1m | 2.76 | 16.99 | 78.9 |
| Donnarumma | £5.3m | 2.85 | 16.46 | 80.0 |
| Petrović | £4.5m | 2.44 | 15.62 | 80.0 |
| Pickford | £5.5m | 2.39 | 15.56 | 80.0 |
| Rushworth | £4.4m | 2.22 | 15.35 | 80.0 |
| Sels | £4.9m | 2.26 | 14.78 | 80.0 |

### Defenders

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Silva | £5.3m | 4.99 | 29.17 | 80.0 |
| Muharemović | £5.5m | 4.36 | 27.85 | 80.0 |
| De Cuyper | £5.8m | 4.58 | 27.83 | 72.9 |
| Jacquet | £5.3m | 3.70 | 26.90 | 79.4 |
| Hill | £6.0m | 4.40 | 26.28 | 80.0 |
| Ajayi | £4.2m | 4.13 | 25.49 | 78.5 |
| Hall | £5.2m | 4.69 | 24.84 | 79.9 |
| Vuskovic | £5.6m | 4.17 | 24.27 | 76.3 |
| Branthwaite | £5.5m | 3.86 | 24.02 | 76.0 |
| Gabriel | £8.3m | 4.17 | 23.10 | 80.0 |
| Elvedi | £4.5m | 3.61 | 23.09 | 73.7 |
| Mendy | £4.1m | 3.60 | 22.10 | 69.8 |
| Bogle | £4.9m | 3.26 | 21.64 | 70.2 |
| Ajer | £4.7m | 3.85 | 21.52 | 69.3 |
| Justin | £4.6m | 3.29 | 21.20 | 69.9 |

### Midfielders

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Wirtz | £8.1m | 4.30 | 29.32 | 76.1 |
| B.Fernandes | £11.7m | 5.20 | 27.05 | 76.5 |
| Barnes | £6.6m | 4.64 | 26.77 | 77.7 |
| Gomez | £5.1m | 4.13 | 26.40 | 73.1 |
| Groß | £6.4m | 4.03 | 26.30 | 79.3 |
| Gibbs-White | £8.0m | 3.74 | 23.66 | 77.0 |
| Ødegaard | £6.8m | 3.90 | 23.48 | 72.1 |
| Tavernier | £6.8m | 4.15 | 22.96 | 67.9 |
| Adams | £5.0m | 3.85 | 22.20 | 73.3 |
| Manzambi | £6.2m | 3.41 | 22.10 | 57.9 |
| Rogers | £8.0m | 3.86 | 21.77 | 79.6 |
| Neto | £6.6m | 3.83 | 21.64 | 71.5 |
| Dewsbury-Hall | £6.7m | 3.68 | 21.60 | 78.3 |
| Szoboszlai | £6.9m | 3.12 | 21.27 | 66.4 |
| Lewis-Potter | £5.7m | 3.70 | 21.09 | 65.6 |

### Forwards

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Calvert-Lewin | £6.5m | 4.28 | 30.32 | 78.2 |
| Haaland | £15.9m | 5.38 | 30.22 | 79.7 |
| N.Jackson | £7.0m | 4.06 | 27.31 | 70.2 |
| Isak | £9.2m | 3.74 | 25.51 | 69.5 |
| Evanilson | £6.7m | 4.39 | 23.74 | 70.8 |
| Barry | £5.7m | 4.07 | 23.47 | 73.4 |
| Havertz | £7.5m | 3.55 | 21.80 | 62.4 |
| Delap | £5.3m | 3.26 | 20.46 | 59.5 |
| Thomas-Asante | £5.0m | 3.02 | 18.64 | 55.5 |
| Thiago | £7.9m | 3.25 | 18.24 | 55.1 |
| Kostoulas | £5.4m | 2.63 | 17.35 | 52.7 |
| Muniz | £5.3m | 2.70 | 16.99 | 52.4 |
| Solanke | £5.8m | 2.44 | 16.93 | 60.0 |
| Isidor | £5.3m | 2.63 | 14.45 | 40.9 |
| Fernandez-Pardo | £5.8m | 2.19 | 12.92 | 32.2 |

## Sources

- https://fantasy.premierleague.com/api/bootstrap-static/
- https://fantasy.premierleague.com/api/fixtures/
- https://fantasy.premierleague.com/api/element-summary/{player_id}/

Run `python -m fpl_planner review --force` to refresh before a deadline. Scheduling is best-effort; there is no automated FPL buying or lineup submission.
