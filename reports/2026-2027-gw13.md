# FPL numerical review after GW13

Data collected: 2026-12-05T04:32:15.063906+00:00. Model: 0.2.0. Forecast events: 14, 15, 16, 17, 18, 19.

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

Observations: 995; model MAE: 1.9334; four-week points-average MAE: 2.1168. Lower error is better; this is not an unbiased strategy comparison.

## Rankings by position

Projected points are model estimates, not guarantees. All horizon totals are unmultiplied player points; they are not squad gains.

### Goalkeepers

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Verbruggen | £4.8m | 4.48 | 27.05 | 79.5 |
| Tzolakis | £4.7m | 3.79 | 24.52 | 79.5 |
| Trafford | £5.2m | 4.17 | 24.37 | 79.5 |
| Raya | £6.2m | 3.59 | 22.00 | 77.3 |
| Roefs | £4.8m | 3.15 | 20.97 | 79.5 |
| Kelleher | £5.0m | 3.02 | 20.44 | 79.5 |
| A.Becker | £5.5m | 2.86 | 20.31 | 79.5 |
| Horníček | £5.0m | 4.12 | 19.42 | 79.5 |
| Kinsky | £4.5m | 3.31 | 18.50 | 79.5 |
| Pickford | £5.5m | 3.29 | 17.25 | 79.5 |
| Petrović | £4.5m | 2.94 | 16.96 | 79.5 |
| Sels | £4.9m | 2.27 | 16.75 | 79.5 |
| Leno | £4.5m | 2.98 | 16.70 | 79.5 |
| Donnarumma | £5.4m | 2.05 | 15.47 | 79.5 |
| Suzuki | £5.1m | 2.96 | 15.45 | 77.6 |

### Defenders

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Hill | £5.8m | 4.92 | 29.08 | 79.5 |
| Silva | £5.2m | 4.71 | 27.92 | 79.5 |
| Gabriel | £8.2m | 4.22 | 27.76 | 79.5 |
| Muharemović | £5.3m | 4.76 | 26.87 | 79.5 |
| Jacquet | £5.2m | 3.94 | 26.31 | 78.6 |
| De Cuyper | £5.6m | 4.09 | 25.61 | 72.5 |
| Branthwaite | £5.5m | 4.56 | 24.74 | 72.8 |
| Ajer | £4.6m | 3.64 | 24.72 | 79.5 |
| Virgil | £6.5m | 3.53 | 23.87 | 79.5 |
| Murillo | £5.5m | 3.29 | 23.74 | 79.5 |
| Hall | £5.1m | 4.81 | 23.19 | 79.5 |
| Vuskovic | £5.4m | 3.74 | 23.07 | 73.2 |
| Justin | £4.6m | 4.10 | 22.63 | 71.8 |
| Elvedi | £4.5m | 4.03 | 22.53 | 68.9 |
| Konsa | £4.8m | 3.51 | 22.20 | 62.6 |

### Midfielders

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Wirtz | £7.9m | 4.82 | 28.20 | 74.3 |
| Barnes | £6.3m | 5.03 | 27.60 | 78.6 |
| Tavernier | £7.0m | 4.23 | 26.27 | 67.8 |
| Gibbs-White | £7.9m | 3.81 | 25.97 | 74.6 |
| Groß | £6.4m | 3.93 | 25.08 | 78.4 |
| Rudoni | £5.0m | 4.25 | 23.55 | 71.0 |
| O.Dango | £6.2m | 3.50 | 22.28 | 55.9 |
| Ødegaard | £6.6m | 3.17 | 22.24 | 73.0 |
| Gomez | £5.1m | 3.47 | 21.94 | 72.6 |
| Lewis-Potter | £5.5m | 3.37 | 21.57 | 68.8 |
| Manzambi | £6.3m | 4.22 | 21.33 | 59.9 |
| Ampadu | £5.3m | 3.82 | 20.82 | 79.5 |
| Rayan | £6.3m | 3.30 | 20.50 | 74.6 |
| B.Fernandes | £11.6m | 3.80 | 20.26 | 73.7 |
| Mainoo | £5.5m | 3.50 | 19.94 | 61.6 |

### Forwards

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Haaland | £15.7m | 4.47 | 29.66 | 79.0 |
| Evanilson | £6.8m | 4.30 | 26.99 | 73.8 |
| Isak | £9.5m | 4.60 | 25.82 | 71.9 |
| Barry | £5.7m | 4.25 | 24.44 | 74.0 |
| N.Jackson | £7.2m | 4.85 | 23.81 | 69.0 |
| Calvert-Lewin | £6.2m | 4.55 | 22.87 | 76.4 |
| Havertz | £7.4m | 2.87 | 20.24 | 56.6 |
| Thomas-Asante | £5.0m | 3.23 | 17.56 | 43.6 |
| Kostoulas | £5.5m | 2.58 | 16.46 | 52.8 |
| Muniz | £5.3m | 2.77 | 16.17 | 38.1 |
| Isidor | £5.3m | 2.44 | 15.61 | 45.2 |
| Emersonn | £5.4m | 2.25 | 14.77 | 55.0 |
| Marmoush | £7.0m | 2.40 | 14.63 | 58.4 |
| Strand Larsen | £5.9m | 2.29 | 13.75 | 47.9 |
| Gonzalo | £5.7m | 2.28 | 13.17 | 52.1 |

## Sources

- https://fantasy.premierleague.com/api/bootstrap-static/
- https://fantasy.premierleague.com/api/fixtures/
- https://fantasy.premierleague.com/api/element-summary/{player_id}/

Run `python -m fpl_planner review --force` to refresh before a deadline. Scheduling is best-effort; there is no automated FPL buying or lineup submission.
