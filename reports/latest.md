# FPL numerical review after GW18

Data collected: 2026-12-31T16:34:01.110450+00:00. Model: 0.2.0. Forecast events: 19, 20, 21, 22, 23, 24.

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
| Verbruggen | £5.0m | 4.36 | 24.95 | 80.2 |
| Trafford | £5.3m | 4.49 | 24.43 | 80.2 |
| Tzolakis | £4.8m | 4.32 | 23.75 | 80.2 |
| Kinsky | £4.5m | 3.07 | 22.55 | 80.2 |
| A.Becker | £5.5m | 3.89 | 21.59 | 80.2 |
| Roefs | £4.8m | 3.85 | 21.54 | 80.2 |
| Raya | £6.2m | 3.78 | 19.30 | 79.2 |
| Leno | £4.5m | 3.40 | 18.88 | 80.2 |
| Suzuki | £5.1m | 2.71 | 18.53 | 79.4 |
| Horníček | £5.0m | 2.42 | 18.00 | 80.2 |
| Kelleher | £5.0m | 3.09 | 17.43 | 63.8 |
| Petrović | £4.5m | 2.47 | 16.48 | 80.2 |
| Pickford | £5.4m | 2.51 | 15.76 | 80.2 |
| Donnarumma | £5.3m | 2.88 | 15.09 | 67.8 |
| Sels | £4.9m | 3.26 | 15.08 | 80.2 |

### Defenders

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Silva | £5.3m | 4.51 | 27.91 | 80.2 |
| De Cuyper | £5.9m | 5.18 | 27.27 | 70.9 |
| Vuskovic | £5.7m | 4.86 | 26.85 | 77.5 |
| Elvedi | £4.5m | 4.78 | 26.25 | 74.1 |
| Muharemović | £5.5m | 4.75 | 25.94 | 80.2 |
| Jacquet | £5.3m | 4.51 | 24.34 | 79.8 |
| Van den Berg | £4.9m | 4.47 | 24.07 | 71.6 |
| Branthwaite | £5.5m | 3.61 | 23.44 | 77.4 |
| Bogle | £4.9m | 4.29 | 23.32 | 73.3 |
| Hall | £5.3m | 3.34 | 23.19 | 80.1 |
| Justin | £4.6m | 4.22 | 22.93 | 69.7 |
| Van Hecke | £5.1m | 3.09 | 22.67 | 69.9 |
| Gabriel | £8.4m | 4.53 | 22.10 | 80.2 |
| Ajayi | £4.2m | 4.01 | 22.04 | 79.1 |
| Ajer | £4.8m | 4.07 | 21.41 | 72.6 |

### Midfielders

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Wirtz | £8.0m | 5.49 | 29.00 | 69.1 |
| Szoboszlai | £6.9m | 5.27 | 28.31 | 70.5 |
| Barnes | £6.8m | 4.76 | 27.98 | 77.8 |
| B.Fernandes | £11.8m | 3.60 | 26.25 | 77.7 |
| Groß | £6.4m | 5.09 | 26.07 | 79.7 |
| Gibbs-White | £7.9m | 4.83 | 25.89 | 78.1 |
| Ødegaard | £6.9m | 4.90 | 24.70 | 74.6 |
| Gomez | £5.1m | 4.58 | 24.31 | 71.1 |
| McGinn | £5.3m | 3.50 | 23.47 | 72.8 |
| Adams | £5.0m | 3.94 | 23.32 | 75.4 |
| Manzambi | £6.4m | 3.45 | 22.79 | 63.2 |
| Rogers | £8.1m | 3.69 | 22.28 | 79.9 |
| Neto | £6.6m | 3.64 | 22.00 | 73.2 |
| Dewsbury-Hall | £6.6m | 3.10 | 21.25 | 79.0 |
| Anderson | £6.2m | 3.61 | 21.03 | 76.3 |

### Forwards

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Haaland | £15.9m | 4.97 | 29.37 | 79.9 |
| N.Jackson | £7.0m | 4.19 | 27.97 | 70.2 |
| Calvert-Lewin | £6.6m | 4.68 | 27.83 | 75.6 |
| Isak | £9.1m | 5.18 | 26.46 | 71.9 |
| Havertz | £7.6m | 4.71 | 23.58 | 65.2 |
| Thiago | £8.0m | 4.69 | 22.30 | 62.5 |
| Kostoulas | £5.4m | 4.10 | 21.57 | 57.2 |
| Evanilson | £6.5m | 3.76 | 21.04 | 64.4 |
| Barry | £5.6m | 2.94 | 20.84 | 64.7 |
| Delap | £5.3m | 3.66 | 20.13 | 65.6 |
| Thomas-Asante | £5.0m | 2.66 | 18.10 | 54.8 |
| Muniz | £5.3m | 2.72 | 16.57 | 60.6 |
| Solanke | £5.8m | 2.47 | 16.48 | 56.1 |
| Fernandez-Pardo | £5.8m | 2.60 | 14.97 | 45.2 |
| Ezenwata | £4.5m | 2.43 | 14.58 | 48.5 |

## Sources

- https://fantasy.premierleague.com/api/bootstrap-static/
- https://fantasy.premierleague.com/api/fixtures/
- https://fantasy.premierleague.com/api/element-summary/{player_id}/

Run `python -m fpl_planner review --force` to refresh before a deadline. Scheduling is best-effort; there is no automated FPL buying or lineup submission.
