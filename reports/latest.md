# FPL numerical review after GW17

Data collected: 2026-12-29T04:46:04.602987+00:00. Model: 0.2.0. Forecast events: 18, 19, 20, 21, 22, 23.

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
| Tzolakis | £4.7m | 4.64 | 27.51 | 80.1 |
| Verbruggen | £5.0m | 4.62 | 26.24 | 80.1 |
| Trafford | £5.2m | 4.01 | 24.76 | 80.1 |
| Kinsky | £4.5m | 3.19 | 21.79 | 80.1 |
| A.Becker | £5.5m | 2.78 | 20.54 | 80.1 |
| Raya | £6.2m | 3.72 | 20.03 | 79.0 |
| Leno | £4.5m | 3.10 | 19.48 | 80.1 |
| Suzuki | £5.1m | 3.06 | 18.97 | 79.1 |
| Roefs | £4.8m | 2.96 | 18.67 | 80.1 |
| Horníček | £5.0m | 3.52 | 17.50 | 80.1 |
| Donnarumma | £5.3m | 3.02 | 17.19 | 80.1 |
| Kelleher | £5.0m | 2.90 | 16.50 | 60.6 |
| Petrović | £4.5m | 2.57 | 16.41 | 80.1 |
| Pickford | £5.5m | 2.40 | 15.84 | 80.1 |
| Rushworth | £4.4m | 2.13 | 14.60 | 80.1 |

### Defenders

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| De Cuyper | £5.8m | 4.68 | 28.62 | 72.8 |
| Silva | £5.3m | 4.62 | 27.28 | 80.1 |
| Hill | £6.0m | 4.41 | 26.50 | 80.1 |
| Ajayi | £4.2m | 4.32 | 26.26 | 78.8 |
| Muharemović | £5.5m | 4.10 | 26.15 | 80.1 |
| Vuskovic | £5.6m | 4.43 | 25.91 | 77.0 |
| Jacquet | £5.3m | 3.47 | 25.60 | 79.6 |
| Branthwaite | £5.5m | 3.92 | 24.60 | 76.8 |
| Elvedi | £4.5m | 3.73 | 23.76 | 74.8 |
| Hall | £5.2m | 4.50 | 23.16 | 80.0 |
| Bogle | £4.9m | 3.51 | 23.09 | 71.9 |
| Gabriel | £8.4m | 4.16 | 22.60 | 80.1 |
| Van den Berg | £4.9m | 3.99 | 22.43 | 69.9 |
| Van Hecke | £5.1m | 3.22 | 22.40 | 67.8 |
| Ajer | £4.8m | 3.99 | 22.17 | 71.1 |

### Midfielders

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Szoboszlai | £6.9m | 3.90 | 26.45 | 68.6 |
| Groß | £6.4m | 3.96 | 26.13 | 79.5 |
| Barnes | £6.7m | 4.54 | 25.92 | 77.3 |
| Wirtz | £8.1m | 3.75 | 25.74 | 67.0 |
| B.Fernandes | £11.7m | 4.86 | 25.55 | 77.2 |
| Gibbs-White | £7.9m | 3.87 | 24.44 | 77.6 |
| Gomez | £5.1m | 3.74 | 24.04 | 71.6 |
| Manzambi | £6.3m | 3.70 | 23.96 | 61.5 |
| Ødegaard | £6.8m | 4.04 | 23.67 | 73.5 |
| Adams | £5.0m | 3.98 | 23.02 | 74.5 |
| Tavernier | £6.7m | 4.02 | 22.39 | 69.9 |
| Anderson | £6.2m | 3.80 | 21.90 | 75.5 |
| Dewsbury-Hall | £6.6m | 3.70 | 21.72 | 78.6 |
| Neto | £6.6m | 3.77 | 21.49 | 73.0 |
| Rogers | £8.1m | 3.71 | 21.17 | 79.8 |

### Forwards

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Haaland | £15.9m | 5.68 | 31.74 | 79.8 |
| N.Jackson | £7.0m | 4.38 | 29.26 | 69.9 |
| Calvert-Lewin | £6.5m | 4.00 | 28.29 | 78.5 |
| Isak | £9.1m | 3.98 | 27.96 | 71.3 |
| Havertz | £7.5m | 4.09 | 24.38 | 64.6 |
| Barry | £5.7m | 4.05 | 23.36 | 74.6 |
| Evanilson | £6.6m | 3.96 | 21.55 | 63.6 |
| Kostoulas | £5.4m | 2.97 | 19.72 | 54.3 |
| Delap | £5.3m | 3.11 | 19.46 | 62.8 |
| Thiago | £7.9m | 3.41 | 18.72 | 59.1 |
| Solanke | £5.8m | 2.46 | 17.30 | 63.3 |
| Thomas-Asante | £5.0m | 2.72 | 17.00 | 51.6 |
| Muniz | £5.3m | 2.54 | 15.99 | 56.9 |
| Fernandez-Pardo | £5.8m | 2.47 | 14.42 | 40.1 |
| Isidor | £5.3m | 2.38 | 13.30 | 37.4 |

## Sources

- https://fantasy.premierleague.com/api/bootstrap-static/
- https://fantasy.premierleague.com/api/fixtures/
- https://fantasy.premierleague.com/api/element-summary/{player_id}/

Run `python -m fpl_planner review --force` to refresh before a deadline. Scheduling is best-effort; there is no automated FPL buying or lineup submission.
