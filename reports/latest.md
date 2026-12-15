# FPL numerical review after GW15

Data collected: 2026-12-15T21:54:25.602253+00:00. Model: 0.2.0. Forecast events: 16, 17, 18, 19, 20, 21.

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
| Tzolakis | £4.7m | 4.33 | 30.09 | 79.8 |
| Trafford | £5.2m | 4.90 | 26.60 | 79.8 |
| Verbruggen | £4.9m | 4.60 | 26.38 | 79.8 |
| Kelleher | £5.0m | 4.45 | 25.86 | 79.8 |
| Raya | £6.2m | 3.70 | 21.06 | 78.3 |
| A.Becker | £5.5m | 3.79 | 21.02 | 79.8 |
| Roefs | £4.8m | 3.57 | 20.12 | 79.8 |
| Kinsky | £4.5m | 2.90 | 17.92 | 79.8 |
| Horníček | £5.0m | 2.52 | 17.91 | 79.8 |
| Pickford | £5.5m | 3.10 | 17.74 | 79.8 |
| Leno | £4.5m | 2.72 | 16.65 | 79.8 |
| Donnarumma | £5.4m | 2.73 | 16.61 | 79.8 |
| Petrović | £4.5m | 3.04 | 15.63 | 79.8 |
| Sels | £4.9m | 2.95 | 15.61 | 79.8 |
| Suzuki | £5.1m | 1.85 | 14.83 | 78.5 |

### Defenders

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Muharemović | £5.4m | 5.26 | 28.43 | 79.8 |
| Hill | £5.9m | 5.31 | 27.73 | 79.8 |
| Jacquet | £5.2m | 4.61 | 26.78 | 79.2 |
| Gabriel | £8.3m | 4.82 | 26.44 | 79.8 |
| Silva | £5.2m | 5.02 | 26.09 | 79.8 |
| De Cuyper | £5.7m | 5.00 | 26.08 | 72.1 |
| Ajayi | £4.2m | 3.68 | 26.06 | 78.1 |
| Vuskovic | £5.5m | 4.69 | 25.83 | 75.5 |
| Branthwaite | £5.5m | 4.36 | 25.79 | 75.2 |
| Hall | £5.2m | 3.41 | 24.34 | 79.8 |
| Elvedi | £4.5m | 4.43 | 23.75 | 72.4 |
| Araujo | £5.5m | 3.96 | 23.22 | 65.8 |
| Justin | £4.6m | 3.92 | 20.71 | 72.7 |
| O'Nien | £3.9m | 3.97 | 20.51 | 66.3 |
| Mendy | £4.1m | 2.83 | 20.30 | 67.7 |

### Midfielders

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Wirtz | £8.1m | 4.39 | 28.45 | 75.2 |
| Groß | £6.3m | 5.32 | 27.65 | 79.1 |
| Ødegaard | £6.6m | 4.93 | 26.08 | 71.8 |
| Gibbs-White | £8.0m | 4.34 | 24.85 | 76.4 |
| Barnes | £6.5m | 3.46 | 24.70 | 77.1 |
| Tavernier | £6.9m | 4.58 | 24.17 | 67.1 |
| Gomez | £5.0m | 4.53 | 24.07 | 73.5 |
| Rudoni | £5.1m | 3.83 | 23.72 | 73.9 |
| Dewsbury-Hall | £6.7m | 3.79 | 23.63 | 77.8 |
| Rogers | £8.0m | 3.79 | 23.49 | 79.4 |
| B.Fernandes | £11.7m | 3.34 | 23.00 | 75.8 |
| Garner | £6.0m | 3.67 | 22.59 | 77.5 |
| Neto | £6.5m | 3.62 | 22.39 | 69.8 |
| Lewis-Potter | £5.6m | 3.58 | 21.65 | 67.4 |
| Szoboszlai | £6.9m | 3.26 | 21.12 | 65.8 |

### Forwards

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Haaland | £15.8m | 4.72 | 28.94 | 79.5 |
| N.Jackson | £7.1m | 4.79 | 27.51 | 68.7 |
| Barry | £5.7m | 4.05 | 25.84 | 72.1 |
| Evanilson | £6.7m | 4.93 | 25.82 | 73.2 |
| Calvert-Lewin | £6.4m | 4.40 | 25.05 | 77.7 |
| Isak | £9.3m | 3.69 | 24.71 | 69.7 |
| Havertz | £7.4m | 3.96 | 20.83 | 59.0 |
| Thomas-Asante | £5.0m | 2.89 | 17.98 | 50.7 |
| Kostoulas | £5.4m | 3.30 | 17.36 | 49.2 |
| Delap | £5.3m | 2.99 | 17.28 | 59.2 |
| Thiago | £7.7m | 2.81 | 17.24 | 51.9 |
| Mateta | £6.4m | 2.94 | 17.17 | 36.8 |
| Muniz | £5.3m | 2.57 | 16.50 | 50.9 |
| Solanke | £5.8m | 2.37 | 15.05 | 56.4 |
| Emersonn | £5.3m | 2.08 | 14.61 | 54.4 |

## Sources

- https://fantasy.premierleague.com/api/bootstrap-static/
- https://fantasy.premierleague.com/api/fixtures/
- https://fantasy.premierleague.com/api/element-summary/{player_id}/

Run `python -m fpl_planner review --force` to refresh before a deadline. Scheduling is best-effort; there is no automated FPL buying or lineup submission.
