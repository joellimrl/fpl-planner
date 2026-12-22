# FPL numerical review after GW15

Data collected: 2026-12-22T02:17:02.359516+00:00. Model: 0.2.0. Forecast events: 17, 18, 19, 20, 21, 22.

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

Observations: 1057; model MAE: 1.9558; four-week points-average MAE: 2.1386. Lower error is better; this is not an unbiased strategy comparison.

## Rankings by position

Projected points are model estimates, not guarantees. All horizon totals are unmultiplied player points; they are not squad gains.

### Goalkeepers

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Tzolakis | £4.7m | 5.08 | 30.75 | 79.8 |
| Trafford | £5.2m | 3.96 | 25.80 | 79.8 |
| Verbruggen | £5.0m | 4.53 | 25.76 | 79.8 |
| Raya | £6.2m | 3.38 | 20.95 | 78.3 |
| A.Becker | £5.5m | 3.21 | 20.57 | 79.8 |
| Roefs | £4.8m | 3.48 | 20.38 | 79.8 |
| Horníček | £5.0m | 2.72 | 18.06 | 79.8 |
| Kinsky | £4.5m | 3.18 | 17.98 | 79.8 |
| Pickford | £5.5m | 3.61 | 17.23 | 79.8 |
| Leno | £4.5m | 2.49 | 16.48 | 79.8 |
| Donnarumma | £5.4m | 2.44 | 15.93 | 79.8 |
| Suzuki | £5.1m | 2.73 | 15.72 | 78.5 |
| Petrović | £4.5m | 2.76 | 15.42 | 79.8 |
| Sels | £4.9m | 2.54 | 15.36 | 79.8 |
| Lammens | £4.7m | 2.93 | 14.83 | 79.8 |

### Defenders

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Muharemović | £5.4m | 4.29 | 27.76 | 79.8 |
| Hill | £5.9m | 4.51 | 27.12 | 79.8 |
| Ajayi | £4.2m | 4.41 | 26.86 | 78.1 |
| Jacquet | £5.3m | 3.95 | 26.53 | 79.2 |
| Gabriel | £8.3m | 4.44 | 26.05 | 79.8 |
| Silva | £5.3m | 4.26 | 25.50 | 79.8 |
| Branthwaite | £5.5m | 4.99 | 25.25 | 75.2 |
| Vuskovic | £5.6m | 4.35 | 25.07 | 75.5 |
| De Cuyper | £5.8m | 4.30 | 25.02 | 72.1 |
| Hall | £5.2m | 3.80 | 24.48 | 79.8 |
| Murillo | £5.5m | 4.01 | 23.44 | 79.8 |
| Elvedi | £4.5m | 3.55 | 23.13 | 72.4 |
| Mendy | £4.1m | 3.44 | 20.93 | 67.7 |
| O'Nien | £3.9m | 3.39 | 20.65 | 66.3 |
| Ajer | £4.7m | 3.52 | 20.32 | 67.1 |

### Midfielders

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Wirtz | £8.1m | 4.03 | 29.01 | 75.2 |
| Groß | £6.4m | 4.36 | 26.85 | 79.1 |
| Ødegaard | £6.8m | 4.73 | 25.40 | 71.8 |
| Gibbs-White | £8.0m | 4.58 | 24.80 | 76.4 |
| Barnes | £6.5m | 4.09 | 24.67 | 77.1 |
| Rudoni | £5.1m | 4.29 | 23.89 | 73.9 |
| Gomez | £5.0m | 3.85 | 23.46 | 73.5 |
| B.Fernandes | £11.7m | 4.12 | 23.42 | 75.8 |
| Dewsbury-Hall | £6.7m | 4.21 | 23.41 | 77.8 |
| Tavernier | £6.8m | 3.53 | 23.34 | 67.1 |
| Rogers | £8.0m | 4.02 | 22.89 | 79.4 |
| Neto | £6.6m | 3.82 | 21.88 | 69.8 |
| Szoboszlai | £6.9m | 2.99 | 21.53 | 65.8 |
| Lewis-Potter | £5.7m | 3.76 | 21.51 | 67.4 |
| O.Dango | £6.3m | 3.58 | 20.51 | 59.1 |

### Forwards

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Haaland | £15.9m | 4.89 | 28.39 | 79.5 |
| N.Jackson | £7.1m | 4.06 | 27.06 | 68.7 |
| Barry | £5.7m | 4.54 | 25.65 | 72.1 |
| Calvert-Lewin | £6.5m | 4.28 | 25.55 | 77.7 |
| Isak | £9.2m | 3.42 | 25.40 | 69.7 |
| Evanilson | £6.8m | 3.63 | 24.78 | 73.2 |
| Havertz | £7.4m | 3.84 | 20.24 | 59.0 |
| Thomas-Asante | £5.0m | 3.34 | 18.05 | 50.7 |
| Delap | £5.3m | 3.24 | 17.28 | 59.2 |
| Muniz | £5.3m | 2.66 | 17.11 | 50.9 |
| Thiago | £7.8m | 3.07 | 17.07 | 51.9 |
| Kostoulas | £5.4m | 2.73 | 16.94 | 49.2 |
| Solanke | £5.8m | 2.80 | 15.85 | 56.4 |
| Emersonn | £5.3m | 2.26 | 14.83 | 54.4 |
| Marmoush | £7.0m | 2.30 | 13.20 | 43.1 |

## Sources

- https://fantasy.premierleague.com/api/bootstrap-static/
- https://fantasy.premierleague.com/api/fixtures/
- https://fantasy.premierleague.com/api/element-summary/{player_id}/

Run `python -m fpl_planner review --force` to refresh before a deadline. Scheduling is best-effort; there is no automated FPL buying or lineup submission.
