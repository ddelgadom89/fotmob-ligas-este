# fotmob-ligas-este

Scraping semanal de FotMob para 6 ligas: Liga I (Rumanía), NB I (Hungría), First Professional League (Bulgaria),
PrvaLiga (Eslovenia), 1. Division (Chipre) y Premier League (Ucrania).

Por liga, en `data/<liga>/`: `players_latest.csv`, `gk_latest.csv`, `teams_latest.csv` (+ histórico).
En `data/`: `positions.csv`, `lineups.csv`, `player_positions.csv`, `team_formations.csv`, `shots.csv` y `player_shots.csv`.

Orden de los workflows (lunes y miércoles): scraping 10:00 UTC → posiciones 13:00 → alineaciones 14:00 → tiros (miércoles).
La primera vez, lánzalos a mano en ese orden desde Actions.
