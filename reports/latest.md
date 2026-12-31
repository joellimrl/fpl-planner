# FPL numerical review after GW17

Data collected: 2026-12-31T00:32:38.258489+00:00. Model: 0.2.0. Forecast events: 19, 20, 21, 22, 23, 24.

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

Observations: 1094; model MAE: 1.9398; four-week points-average MAE: 2.0404. Lower error is better; this is not an unbiased strategy comparison.

## Rankings by position

Projected points are model estimates, not guarantees. All horizon totals are unmultiplied player points; they are not squad gains.

### Goalkeepers

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Tzolakis | £4.8m | 4.73 | 26.56 | 80.1 |
| Verbruggen | £5.0m | 4.61 | 26.22 | 80.1 |
| Trafford | £5.3m | 4.55 | 25.08 | 80.1 |
| Kinsky | £4.5m | 2.99 | 22.42 | 80.1 |
| A.Becker | £5.5m | 3.75 | 20.64 | 80.1 |
| Raya | £6.2m | 3.78 | 19.76 | 79.0 |
| Leno | £4.5m | 3.51 | 19.25 | 80.1 |
| Suzuki | £5.1m | 2.89 | 19.18 | 79.1 |
| Roefs | £4.8m | 3.24 | 18.54 | 80.1 |
| Donnarumma | £5.3m | 3.29 | 17.40 | 80.1 |
| Horníček | £5.0m | 2.37 | 17.15 | 80.1 |
| Kelleher | £5.0m | 2.89 | 16.55 | 60.6 |
| Petrović | £4.5m | 2.45 | 16.47 | 80.1 |
| Pickford | £5.4m | 2.71 | 16.22 | 80.1 |
| Rushworth | £4.4m | 2.10 | 14.62 | 80.1 |

### Defenders

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| De Cuyper | £5.9m | 5.61 | 28.76 | 72.8 |
| Silva | £5.3m | 4.23 | 26.70 | 80.1 |
| Muharemović | £5.5m | 4.83 | 26.62 | 80.1 |
| Vuskovic | £5.7m | 4.76 | 25.95 | 77.0 |
| Jacquet | £5.3m | 4.73 | 25.58 | 79.6 |
| Ajayi | £4.2m | 4.49 | 25.24 | 78.8 |
| Branthwaite | £5.5m | 4.00 | 24.99 | 76.8 |
| Elvedi | £4.5m | 4.39 | 24.19 | 74.8 |
| Bogle | £4.9m | 4.30 | 23.64 | 71.9 |
| Van Hecke | £5.1m | 3.17 | 23.21 | 67.8 |
| Hall | £5.3m | 3.36 | 22.77 | 80.0 |
| Van den Berg | £4.9m | 4.07 | 22.35 | 69.9 |
| Gabriel | £8.4m | 4.46 | 22.25 | 80.1 |
| Ajer | £4.8m | 4.14 | 22.00 | 71.1 |
| Justin | £4.6m | 3.87 | 21.09 | 71.6 |

### Midfielders

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Groß | £6.4m | 5.24 | 26.35 | 79.5 |
| Szoboszlai | £6.9m | 4.84 | 26.18 | 68.6 |
| B.Fernandes | £11.8m | 3.58 | 25.74 | 77.2 |
| Barnes | £6.8m | 4.42 | 25.69 | 77.3 |
| Wirtz | £8.0m | 4.75 | 25.45 | 67.0 |
| Gibbs-White | £7.9m | 4.55 | 24.38 | 77.6 |
| Gomez | £5.1m | 4.64 | 24.20 | 71.6 |
| Manzambi | £6.4m | 3.73 | 24.10 | 61.5 |
| Ødegaard | £6.9m | 4.63 | 23.41 | 73.5 |
| Adams | £5.0m | 3.77 | 22.58 | 74.5 |
| Anderson | £6.2m | 3.76 | 21.99 | 75.5 |
| Dewsbury-Hall | £6.6m | 3.26 | 21.82 | 78.6 |
| Tavernier | £6.6m | 3.65 | 21.55 | 69.9 |
| Neto | £6.6m | 3.52 | 21.44 | 73.0 |
| Rogers | £8.1m | 3.47 | 21.12 | 79.8 |

### Forwards

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Haaland | £15.9m | 5.41 | 31.89 | 79.8 |
| N.Jackson | £7.0m | 4.47 | 29.46 | 69.9 |
| Calvert-Lewin | £6.6m | 4.93 | 29.05 | 78.5 |
| Isak | £9.1m | 5.29 | 27.48 | 71.3 |
| Havertz | £7.6m | 4.76 | 24.14 | 64.6 |
| Barry | £5.6m | 3.37 | 23.42 | 74.6 |
| Evanilson | £6.5m | 3.55 | 20.57 | 63.6 |
| Kostoulas | £5.4m | 3.87 | 19.88 | 54.3 |
| Delap | £5.3m | 3.52 | 19.40 | 62.8 |
| Thiago | £8.0m | 3.84 | 18.13 | 59.1 |
| Solanke | £5.8m | 2.76 | 18.11 | 63.3 |
| Thomas-Asante | £5.0m | 2.56 | 17.63 | 51.6 |
| Muniz | £5.3m | 2.67 | 16.25 | 56.9 |
| Fernandez-Pardo | £5.8m | 2.51 | 14.33 | 40.1 |
| Isidor | £5.3m | 2.05 | 13.14 | 37.4 |

## Sources

- https://fantasy.premierleague.com/api/bootstrap-static/
- https://fantasy.premierleague.com/api/fixtures/
- https://fantasy.premierleague.com/api/element-summary/{player_id}/

Run `python -m fpl_planner review --force` to refresh before a deadline. Scheduling is best-effort; there is no automated FPL buying or lineup submission.
