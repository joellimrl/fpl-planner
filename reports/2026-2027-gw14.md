# FPL numerical review after GW14

Data collected: 2026-12-13T01:21:50.700404+00:00. Model: 0.2.0. Forecast events: 16, 17, 18, 19, 20, 21.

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
| Tzolakis | £4.7m | 4.05 | 28.24 | 79.7 |
| Verbruggen | £4.9m | 4.78 | 27.64 | 79.7 |
| Trafford | £5.2m | 4.19 | 22.93 | 79.7 |
| Kelleher | £5.0m | 3.90 | 22.11 | 79.7 |
| Roefs | £4.8m | 3.86 | 21.63 | 79.7 |
| Raya | £6.2m | 3.78 | 21.58 | 77.8 |
| A.Becker | £5.5m | 3.75 | 21.51 | 79.7 |
| Kinsky | £4.5m | 3.12 | 19.52 | 79.7 |
| Horníček | £5.0m | 2.57 | 18.26 | 79.7 |
| Pickford | £5.5m | 3.13 | 17.76 | 79.7 |
| Donnarumma | £5.4m | 2.91 | 17.52 | 79.7 |
| Leno | £4.5m | 2.74 | 17.47 | 79.7 |
| Sels | £4.9m | 3.01 | 16.14 | 79.7 |
| Petrović | £4.5m | 3.01 | 15.98 | 79.7 |
| Lammens | £4.7m | 2.25 | 15.72 | 79.7 |

### Defenders

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Gabriel | £8.3m | 5.06 | 27.77 | 79.7 |
| Silva | £5.2m | 5.00 | 26.98 | 79.7 |
| Muharemović | £5.3m | 4.89 | 26.87 | 79.7 |
| Hill | £5.8m | 4.91 | 26.79 | 79.7 |
| Murillo | £5.5m | 4.77 | 26.51 | 79.7 |
| Branthwaite | £5.5m | 4.42 | 26.04 | 74.1 |
| De Cuyper | £5.7m | 4.90 | 25.78 | 70.5 |
| Jacquet | £5.2m | 4.27 | 25.44 | 78.9 |
| Vuskovic | £5.5m | 4.46 | 24.62 | 74.5 |
| Elvedi | £4.5m | 4.43 | 24.34 | 70.8 |
| Ajayi | £4.2m | 3.38 | 24.23 | 77.6 |
| Konsa | £4.7m | 3.94 | 22.14 | 65.6 |
| Hall | £5.2m | 3.07 | 22.13 | 79.7 |
| Araujo | £5.5m | 3.52 | 21.23 | 63.0 |
| Mukiele | £5.3m | 3.95 | 21.04 | 70.2 |

### Midfielders

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Wirtz | £8.0m | 4.24 | 27.44 | 74.2 |
| Barnes | £6.5m | 3.71 | 26.02 | 78.9 |
| Tavernier | £6.9m | 4.70 | 25.80 | 67.7 |
| Gibbs-White | £8.0m | 4.45 | 25.73 | 75.5 |
| Dewsbury-Hall | £6.7m | 4.00 | 24.93 | 77.3 |
| Rudoni | £5.1m | 3.93 | 24.87 | 72.6 |
| Groß | £6.3m | 4.61 | 23.96 | 78.8 |
| B.Fernandes | £11.7m | 3.27 | 22.71 | 74.8 |
| Garner | £6.0m | 3.53 | 21.72 | 76.9 |
| Neto | £6.5m | 3.59 | 21.63 | 67.7 |
| Rogers | £8.0m | 3.57 | 21.55 | 79.2 |
| O.Dango | £6.3m | 3.60 | 21.33 | 60.0 |
| Ødegaard | £6.6m | 3.96 | 21.15 | 70.1 |
| Gomez | £5.0m | 3.99 | 21.13 | 72.2 |
| Lewis-Potter | £5.6m | 3.55 | 20.99 | 67.3 |

### Forwards

| Player | Price | Next GW | Horizon | Expected minutes/match |
|---|---:|---:|---:|---:|
| Haaland | £15.8m | 4.66 | 28.02 | 79.3 |
| Barry | £5.7m | 4.28 | 27.39 | 75.1 |
| Evanilson | £6.7m | 4.90 | 26.84 | 75.0 |
| Isak | £9.4m | 3.77 | 25.50 | 69.5 |
| Calvert-Lewin | £6.3m | 4.40 | 25.30 | 77.1 |
| N.Jackson | £7.1m | 3.65 | 21.33 | 66.4 |
| McBurnie | £5.6m | 3.39 | 20.50 | 65.5 |
| Havertz | £7.4m | 3.62 | 19.36 | 56.3 |
| Thomas-Asante | £5.0m | 2.74 | 17.50 | 48.0 |
| Isidor | £5.3m | 3.18 | 15.91 | 49.6 |
| Muniz | £5.3m | 2.51 | 15.84 | 45.1 |
| Thiago | £7.7m | 2.62 | 15.60 | 46.3 |
| Emersonn | £5.3m | 2.20 | 15.16 | 56.9 |
| Kostoulas | £5.4m | 2.80 | 14.63 | 46.1 |
| Solanke | £5.8m | 2.22 | 13.66 | 51.7 |

## Sources

- https://fantasy.premierleague.com/api/bootstrap-static/
- https://fantasy.premierleague.com/api/fixtures/
- https://fantasy.premierleague.com/api/element-summary/{player_id}/

Run `python -m fpl_planner review --force` to refresh before a deadline. Scheduling is best-effort; there is no automated FPL buying or lineup submission.
