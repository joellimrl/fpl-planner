# FPL numerical review after GW14

Data collected: 2026-12-07T15:51:00.010747+00:00. Model: 0.2.0. Forecast events: 15, 16, 17, 18, 19, 20.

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

Observations: 1031; model MAE: 1.9054; four-week points-average MAE: 2.0992. Lower error is better; this is not an unbiased strategy comparison.

## Rankings by position

Projected points are model estimates, not guarantees. All horizon totals are unmultiplied player points; they are not squad gains.

### Goalkeepers

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Tzolakis | £4.7m | 4.97 | 28.55 | 79.7 |
| Verbruggen | £4.8m | 4.90 | 28.47 | 79.7 |
| Roefs | £4.8m | 4.22 | 22.82 | 79.7 |
| Trafford | £5.2m | 3.55 | 22.61 | 79.7 |
| Kelleher | £5.0m | 3.84 | 22.50 | 79.7 |
| Raya | £6.2m | 3.66 | 21.78 | 77.8 |
| A.Becker | £5.5m | 3.56 | 21.45 | 79.7 |
| Kinsky | £4.5m | 3.24 | 19.25 | 79.7 |
| Horníček | £5.0m | 3.07 | 17.76 | 79.7 |
| Sels | £4.9m | 3.22 | 17.30 | 79.7 |
| Leno | £4.5m | 2.62 | 17.28 | 79.7 |
| Pickford | £5.5m | 2.28 | 17.13 | 79.7 |
| Donnarumma | £5.4m | 2.46 | 16.65 | 79.7 |
| Lammens | £4.7m | 2.45 | 15.92 | 79.7 |
| Petrović | £4.5m | 2.39 | 15.51 | 79.7 |

### Defenders

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Gabriel | £8.2m | 4.59 | 28.15 | 79.7 |
| Murillo | £5.5m | 4.93 | 27.73 | 79.7 |
| De Cuyper | £5.7m | 4.62 | 26.99 | 70.5 |
| Muharemović | £5.3m | 4.15 | 26.58 | 79.7 |
| Hill | £5.8m | 4.00 | 26.01 | 79.7 |
| Silva | £5.2m | 3.90 | 25.99 | 79.7 |
| Vuskovic | £5.4m | 4.38 | 25.55 | 74.5 |
| Branthwaite | £5.5m | 3.46 | 25.11 | 74.1 |
| Jacquet | £5.2m | 4.06 | 24.94 | 78.9 |
| Ajayi | £4.2m | 4.29 | 24.57 | 77.6 |
| Ajer | £4.6m | 3.98 | 24.22 | 79.7 |
| Elvedi | £4.5m | 3.75 | 24.09 | 70.8 |
| Virgil | £6.5m | 3.73 | 22.90 | 79.7 |
| Konsa | £4.8m | 3.70 | 22.38 | 65.6 |
| Mukiele | £5.3m | 3.99 | 22.03 | 70.2 |

### Midfielders

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Wirtz | £8.0m | 4.15 | 26.25 | 74.2 |
| Barnes | £6.4m | 4.67 | 26.25 | 78.9 |
| Gibbs-White | £7.9m | 4.33 | 26.16 | 75.5 |
| Rudoni | £5.1m | 4.46 | 25.03 | 72.6 |
| Groß | £6.4m | 4.10 | 24.66 | 78.8 |
| Tavernier | £7.0m | 3.58 | 24.64 | 67.7 |
| Dewsbury-Hall | £6.7m | 3.50 | 24.07 | 77.3 |
| B.Fernandes | £11.6m | 4.58 | 23.37 | 74.8 |
| Gomez | £5.1m | 3.62 | 21.70 | 72.2 |
| O.Dango | £6.2m | 3.36 | 21.55 | 60.0 |
| Ødegaard | £6.6m | 3.38 | 21.46 | 70.1 |
| Lewis-Potter | £5.5m | 3.30 | 21.22 | 67.3 |
| Garner | £6.0m | 3.15 | 21.12 | 76.9 |
| Neto | £6.5m | 3.14 | 21.12 | 67.7 |
| Rogers | £8.0m | 3.00 | 20.93 | 79.2 |

### Forwards

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Haaland | £15.8m | 5.50 | 28.52 | 79.3 |
| Barry | £5.7m | 3.74 | 26.24 | 75.1 |
| Evanilson | £6.8m | 3.64 | 25.52 | 75.0 |
| Calvert-Lewin | £6.3m | 3.93 | 25.42 | 77.1 |
| Isak | £9.4m | 3.70 | 23.94 | 69.5 |
| N.Jackson | £7.1m | 3.79 | 20.88 | 66.4 |
| McBurnie | £5.6m | 3.38 | 20.61 | 65.5 |
| Havertz | £7.4m | 3.07 | 19.63 | 56.3 |
| Thomas-Asante | £5.0m | 3.17 | 17.68 | 48.0 |
| Isidor | £5.3m | 2.56 | 15.87 | 49.6 |
| Thiago | £7.7m | 2.34 | 15.79 | 46.3 |
| Muniz | £5.3m | 2.67 | 15.73 | 45.1 |
| Emersonn | £5.3m | 2.71 | 15.43 | 56.9 |
| Kostoulas | £5.5m | 2.47 | 14.97 | 46.1 |
| Solanke | £5.8m | 2.18 | 13.61 | 51.7 |

## Sources

- https://fantasy.premierleague.com/api/bootstrap-static/
- https://fantasy.premierleague.com/api/fixtures/
- https://fantasy.premierleague.com/api/element-summary/{player_id}/

Run `python -m fpl_planner review --force` to refresh before a deadline. Scheduling is best-effort; there is no automated FPL buying or lineup submission.
