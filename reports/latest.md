# FPL numerical review after GW13

Data collected: 2026-12-05T14:34:12.874422+00:00. Model: 0.2.0. Forecast events: 15, 16, 17, 18, 19, 20.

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
| Verbruggen | £4.8m | 4.66 | 26.85 | 79.5 |
| Tzolakis | £4.7m | 4.40 | 25.01 | 79.5 |
| Trafford | £5.2m | 3.65 | 23.86 | 79.5 |
| Raya | £6.2m | 3.53 | 21.68 | 77.3 |
| A.Becker | £5.5m | 3.56 | 21.36 | 79.5 |
| Roefs | £4.8m | 3.82 | 21.07 | 79.5 |
| Kelleher | £5.0m | 3.56 | 20.50 | 79.5 |
| Kinsky | £4.5m | 3.23 | 18.71 | 79.5 |
| Horníček | £5.0m | 3.19 | 18.64 | 79.5 |
| Sels | £4.9m | 3.19 | 17.30 | 79.5 |
| Leno | £4.5m | 2.55 | 16.90 | 79.5 |
| Pickford | £5.5m | 2.16 | 16.89 | 79.5 |
| Petrović | £4.5m | 2.46 | 16.13 | 79.5 |
| Donnarumma | £5.4m | 2.39 | 15.97 | 79.5 |
| Suzuki | £5.1m | 2.68 | 15.25 | 77.6 |

### Defenders

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Hill | £5.8m | 4.33 | 28.15 | 79.5 |
| Gabriel | £8.2m | 4.35 | 27.52 | 79.5 |
| Jacquet | £5.2m | 4.46 | 27.30 | 78.6 |
| Silva | £5.2m | 4.09 | 26.95 | 79.5 |
| Muharemović | £5.3m | 3.95 | 26.18 | 79.5 |
| De Cuyper | £5.6m | 4.38 | 25.45 | 72.5 |
| Virgil | £6.5m | 4.06 | 24.87 | 79.5 |
| Ajer | £4.6m | 4.09 | 24.56 | 79.5 |
| Branthwaite | £5.5m | 3.32 | 24.50 | 72.8 |
| Murillo | £5.5m | 4.37 | 24.38 | 79.5 |
| Vuskovic | £5.4m | 3.96 | 22.92 | 73.2 |
| Ajayi | £4.2m | 3.96 | 22.49 | 77.0 |
| Hall | £5.1m | 3.88 | 22.46 | 79.5 |
| Konsa | £4.8m | 3.54 | 21.98 | 62.6 |
| Justin | £4.6m | 3.26 | 21.95 | 71.8 |

### Midfielders

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Wirtz | £7.9m | 4.47 | 28.25 | 74.3 |
| Barnes | £6.3m | 4.86 | 27.64 | 78.6 |
| Gibbs-White | £7.9m | 4.42 | 26.34 | 74.6 |
| Tavernier | £7.0m | 3.76 | 25.75 | 67.8 |
| Groß | £6.4m | 4.15 | 25.10 | 78.4 |
| Rudoni | £5.0m | 4.11 | 23.42 | 71.0 |
| Ødegaard | £6.6m | 3.46 | 22.33 | 73.0 |
| Gomez | £5.1m | 3.65 | 21.94 | 72.6 |
| O.Dango | £6.2m | 3.42 | 21.92 | 55.9 |
| Lewis-Potter | £5.5m | 3.30 | 21.21 | 68.8 |
| Manzambi | £6.3m | 3.64 | 20.50 | 59.9 |
| Rogers | £8.1m | 2.97 | 20.49 | 78.9 |
| Ampadu | £5.3m | 3.18 | 20.40 | 79.5 |
| Enciso | £5.5m | 3.60 | 20.33 | 76.4 |
| Neto | £6.5m | 3.03 | 20.33 | 66.5 |

### Forwards

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Haaland | £15.7m | 5.76 | 29.58 | 79.0 |
| Evanilson | £6.8m | 3.82 | 26.51 | 73.8 |
| Isak | £9.5m | 3.95 | 25.62 | 71.9 |
| Barry | £5.7m | 3.55 | 24.77 | 74.0 |
| N.Jackson | £7.2m | 4.07 | 22.67 | 69.0 |
| Calvert-Lewin | £6.2m | 3.33 | 22.16 | 76.4 |
| Havertz | £7.4m | 3.16 | 20.38 | 56.6 |
| Thomas-Asante | £5.0m | 3.08 | 17.45 | 43.6 |
| Kostoulas | £5.5m | 2.70 | 16.50 | 52.8 |
| Muniz | £5.3m | 2.72 | 16.13 | 38.1 |
| Isidor | £5.3m | 2.55 | 15.50 | 45.2 |
| Emersonn | £5.4m | 2.73 | 15.47 | 55.0 |
| Marmoush | £7.0m | 2.42 | 14.72 | 58.4 |
| Strand Larsen | £5.9m | 2.82 | 14.08 | 47.9 |
| Osula | £5.8m | 2.31 | 13.24 | 52.6 |

## Sources

- https://fantasy.premierleague.com/api/bootstrap-static/
- https://fantasy.premierleague.com/api/fixtures/
- https://fantasy.premierleague.com/api/element-summary/{player_id}/

Run `python -m fpl_planner review --force` to refresh before a deadline. Scheduling is best-effort; there is no automated FPL buying or lineup submission.
