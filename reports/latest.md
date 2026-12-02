# FPL numerical review after GW12

Data collected: 2026-12-02T04:45:34.689914+00:00. Model: 0.2.0. Forecast events: 14, 15, 16, 17, 18, 19.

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
| Trafford | £5.1m | 4.41 | 26.25 | 79.3 |
| Tzolakis | £4.7m | 3.81 | 25.05 | 79.3 |
| Verbruggen | £4.8m | 3.96 | 23.81 | 79.3 |
| Raya | £6.2m | 3.70 | 22.54 | 76.6 |
| Roefs | £4.8m | 3.31 | 21.57 | 79.3 |
| A.Becker | £5.5m | 3.00 | 21.04 | 79.3 |
| Horníček | £5.0m | 4.31 | 20.45 | 79.3 |
| Kelleher | £5.0m | 2.98 | 20.11 | 79.3 |
| Kinsky | £4.5m | 3.22 | 17.93 | 79.3 |
| Pickford | £5.5m | 3.42 | 17.91 | 79.3 |
| Leno | £4.5m | 3.21 | 17.87 | 79.3 |
| Sels | £5.0m | 2.04 | 15.88 | 79.3 |
| Suzuki | £5.1m | 3.01 | 15.78 | 77.0 |
| Petrović | £4.5m | 2.70 | 15.68 | 79.3 |
| Lammens | £4.7m | 2.85 | 15.36 | 79.3 |

### Defenders

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Hill | £5.7m | 4.85 | 28.90 | 79.3 |
| Muharemović | £5.2m | 4.94 | 28.49 | 79.3 |
| Gabriel | £8.1m | 4.20 | 26.92 | 79.3 |
| Silva | £5.1m | 4.42 | 26.39 | 79.3 |
| Konsa | £4.9m | 4.16 | 26.19 | 74.7 |
| Ajer | £4.5m | 3.88 | 26.01 | 79.3 |
| Justin | £4.6m | 4.59 | 25.93 | 78.0 |
| De Cuyper | £5.6m | 4.17 | 25.85 | 74.5 |
| Jacquet | £5.2m | 3.70 | 24.81 | 78.2 |
| Virgil | £6.4m | 3.69 | 24.72 | 79.3 |
| Van Hecke | £5.3m | 4.26 | 24.54 | 79.3 |
| Elvedi | £4.5m | 4.15 | 23.62 | 68.8 |
| Hall | £5.1m | 4.83 | 23.31 | 79.2 |
| Branthwaite | £5.5m | 4.21 | 22.75 | 71.2 |
| Murillo | £5.5m | 3.03 | 22.48 | 79.2 |

### Midfielders

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Tavernier | £6.9m | 4.84 | 30.20 | 76.0 |
| Wirtz | £7.7m | 4.58 | 26.63 | 73.0 |
| Groß | £6.4m | 4.05 | 25.63 | 78.0 |
| McAtee | £5.5m | 3.60 | 23.57 | 72.5 |
| Gibbs-White | £7.9m | 3.37 | 22.86 | 73.3 |
| Barnes | £6.1m | 4.13 | 22.80 | 78.2 |
| Gomez | £5.1m | 3.57 | 22.45 | 72.9 |
| B.Fernandes | £11.6m | 4.24 | 22.12 | 72.3 |
| Ødegaard | £6.7m | 3.16 | 22.04 | 71.5 |
| Lewis-Potter | £5.5m | 3.45 | 21.81 | 68.6 |
| Dewsbury-Hall | £6.7m | 3.75 | 21.52 | 75.8 |
| Manzambi | £6.2m | 4.17 | 21.44 | 56.8 |
| Ayari | £5.5m | 3.40 | 21.36 | 69.5 |
| Rayan | £6.3m | 3.39 | 21.22 | 75.5 |
| Kamara | £5.0m | 3.93 | 20.76 | 77.8 |

### Forwards

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Evanilson | £6.7m | 4.61 | 29.04 | 74.6 |
| Haaland | £15.7m | 4.36 | 29.02 | 78.7 |
| Isak | £9.5m | 4.72 | 26.45 | 70.2 |
| N.Jackson | £7.3m | 5.07 | 25.04 | 69.6 |
| Barry | £5.7m | 4.26 | 24.52 | 74.3 |
| McBurnie | £5.6m | 4.08 | 24.50 | 77.5 |
| Calvert-Lewin | £6.1m | 4.80 | 24.11 | 75.6 |
| Havertz | £7.4m | 3.23 | 22.88 | 66.7 |
| Delap | £5.3m | 2.63 | 17.43 | 69.6 |
| Strand Larsen | £5.9m | 2.63 | 15.77 | 53.4 |
| Kostoulas | £5.6m | 2.46 | 15.61 | 52.1 |
| Solanke | £5.8m | 2.50 | 15.53 | 54.8 |
| Marmoush | £7.0m | 2.36 | 14.53 | 55.1 |
| Gonzalo | £5.7m | 2.45 | 14.29 | 58.8 |
| Emersonn | £5.4m | 2.08 | 13.85 | 53.3 |

## Sources

- https://fantasy.premierleague.com/api/bootstrap-static/
- https://fantasy.premierleague.com/api/fixtures/
- https://fantasy.premierleague.com/api/element-summary/{player_id}/

Run `python -m fpl_planner review --force` to refresh before a deadline. Scheduling is best-effort; there is no automated FPL buying or lineup submission.
