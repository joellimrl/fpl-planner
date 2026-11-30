# FPL numerical review after GW12

Data collected: 2026-11-30T15:51:19.449103+00:00. Model: 0.2.0. Forecast events: 13, 14, 15, 16, 17, 18.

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

Observations: 955; model MAE: 1.98; four-week points-average MAE: 2.162. Lower error is better; this is not an unbiased strategy comparison.

## Rankings by position

Projected points are model estimates, not guarantees. All horizon totals are unmultiplied player points; they are not squad gains.

### Goalkeepers

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Trafford | £5.1m | 3.72 | 25.30 | 79.3 |
| Tzolakis | £4.7m | 4.65 | 24.96 | 79.3 |
| Verbruggen | £4.8m | 3.40 | 23.14 | 79.3 |
| Raya | £6.2m | 3.08 | 21.86 | 76.6 |
| A.Becker | £5.5m | 4.27 | 21.44 | 79.3 |
| Horníček | £5.0m | 3.80 | 21.29 | 79.3 |
| Roefs | £4.8m | 3.10 | 21.07 | 79.3 |
| Kelleher | £5.0m | 3.27 | 19.77 | 79.3 |
| Kinsky | £4.5m | 3.70 | 18.99 | 79.3 |
| Pickford | £5.5m | 2.83 | 17.98 | 79.3 |
| Leno | £4.5m | 3.13 | 17.71 | 79.3 |
| Suzuki | £5.1m | 3.08 | 16.55 | 77.0 |
| Lammens | £4.7m | 2.32 | 15.98 | 79.3 |
| Sels | £5.0m | 2.37 | 15.28 | 79.3 |
| Petrović | £4.5m | 2.09 | 15.07 | 79.3 |

### Defenders

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Hill | £5.7m | 4.19 | 28.13 | 79.3 |
| Muharemović | £5.2m | 4.06 | 27.49 | 79.3 |
| Gabriel | £8.1m | 3.57 | 25.87 | 79.3 |
| Van Hecke | £5.3m | 4.94 | 25.68 | 79.3 |
| Silva | £5.1m | 3.74 | 25.57 | 79.3 |
| Konsa | £4.9m | 3.57 | 25.31 | 74.7 |
| Jacquet | £5.1m | 4.97 | 25.12 | 78.2 |
| Ajer | £4.5m | 3.97 | 25.08 | 79.3 |
| Virgil | £6.4m | 4.97 | 25.01 | 79.3 |
| Justin | £4.6m | 3.62 | 24.91 | 78.0 |
| De Cuyper | £5.6m | 3.55 | 24.56 | 74.5 |
| Hall | £5.1m | 4.46 | 24.30 | 79.2 |
| Branthwaite | £5.5m | 3.68 | 22.93 | 71.2 |
| Elvedi | £4.5m | 3.34 | 22.77 | 68.8 |
| Murillo | £5.5m | 3.36 | 21.77 | 79.2 |

### Midfielders

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Tavernier | £6.8m | 4.52 | 29.43 | 76.0 |
| Wirtz | £7.6m | 4.86 | 26.40 | 73.0 |
| Groß | £6.4m | 3.83 | 24.44 | 78.0 |
| Barnes | £6.0m | 4.54 | 23.48 | 78.2 |
| McAtee | £5.5m | 3.65 | 23.24 | 72.5 |
| B.Fernandes | £11.6m | 3.50 | 22.64 | 72.3 |
| Gibbs-White | £7.8m | 3.41 | 22.41 | 73.3 |
| Dewsbury-Hall | £6.7m | 3.64 | 21.89 | 75.8 |
| Manzambi | £6.2m | 3.57 | 21.67 | 56.8 |
| Gomez | £5.1m | 3.37 | 21.51 | 72.9 |
| Rudoni | £5.0m | 3.81 | 21.19 | 69.0 |
| Ødegaard | £6.7m | 3.06 | 21.15 | 71.5 |
| Kamara | £5.0m | 3.49 | 20.99 | 77.8 |
| Lewis-Potter | £5.5m | 3.20 | 20.86 | 68.6 |
| Rayan | £6.3m | 3.12 | 20.61 | 75.5 |

### Forwards

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Haaland | £15.7m | 4.44 | 28.84 | 78.7 |
| Evanilson | £6.7m | 4.37 | 28.31 | 74.6 |
| Isak | £9.4m | 4.77 | 26.04 | 70.2 |
| N.Jackson | £7.3m | 4.07 | 25.27 | 69.6 |
| Barry | £5.7m | 4.25 | 25.19 | 74.3 |
| McBurnie | £5.5m | 4.41 | 24.63 | 77.5 |
| Calvert-Lewin | £6.1m | 3.85 | 23.89 | 75.6 |
| Havertz | £7.4m | 3.23 | 21.97 | 66.7 |
| Delap | £5.3m | 2.62 | 17.15 | 69.6 |
| Strand Larsen | £5.9m | 2.79 | 16.24 | 53.4 |
| Solanke | £5.8m | 2.81 | 15.66 | 54.8 |
| Kostoulas | £5.7m | 2.39 | 14.95 | 52.1 |
| Marmoush | £7.0m | 2.58 | 14.62 | 55.1 |
| Emersonn | £5.4m | 2.60 | 14.38 | 53.3 |
| Gonzalo | £5.7m | 2.28 | 14.05 | 58.8 |

## Sources

- https://fantasy.premierleague.com/api/bootstrap-static/
- https://fantasy.premierleague.com/api/fixtures/
- https://fantasy.premierleague.com/api/element-summary/{player_id}/

Run `python -m fpl_planner review --force` to refresh before a deadline. Scheduling is best-effort; there is no automated FPL buying or lineup submission.
