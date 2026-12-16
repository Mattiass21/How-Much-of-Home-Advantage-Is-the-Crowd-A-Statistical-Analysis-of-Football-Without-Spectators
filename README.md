# How-Much-of-Home-Advantage-Is-the-Crowd-A-Statistical-Analysis-of-Football-Without-Spectators
Quantifying the crowd's role in football home advantage using COVID-19 empty-stadium matches: Poisson regression on goals, fouls and cards.

When COVID-19 forced matches behind closed doors in 2020, football ran a natural experiment: the same teams, in the same season, playing with and without a crowd. This project uses that break to ask how much of home advantage comes from the fans.

Key findings
* Home advantage is real. With fans present, home teams scored about 27 % more goals and took 22 % more shots than the same teams away (p < 0.001).

* Without fans, home teams' shooting edge shrank clearly. Home teams took about 12 % fewer shots, while away teams were unchanged (p = 0.001).

* The referees' home bias disappeared. With fans, home teams were called for fewer fouls and received fewer yellow cards. Without fans, that gap vanished. Away teams committed the same number of fouls but received about 20 % fewer yellow cards, which points to a change in how referees judged the same fouls (p < 0.001).

* Goals point the same way, but are not conclusive. The home advantage in goals roughly halved (from +27 % to +11 %), but the change is not statistically significant (p = 0.09). Goals are too rare to separate the crowd effect from chance with one season of data.

In conclusion, the data suggests the crowd boosts home teams play and influences referees, but the effect on goals cannot be confirmed statistically.

Results

Quasi-Poisson regression, one model per outcome. Effects are multipliers (1.00 = no effect).

Outcome	Home advantage with fans	Change without fans	95 % CI (change)	p (change)
Goals	1.27	0.87	0.74–1.02	0.091
Shots	1.22	0.89	0.84–0.96	0.001
Fouls	0.96	1.07	1.01–1.13	0.014
Yellow cards	0.88	1.26	1.11–1.43	< 0.001
Red cards were not estimable.

For goals and shots, a change below 1 means home advantage decreased. For fouls and cards, home teams were favoured with fans (below 1), so a change above 1 means that advantage shrank.

With a Bonferroni correction for five tests (p < 0.01), the changes in shots and yellow cards remain significant.

Data
* Source: football-data.co.uk, 2019/20 season for Premier League (E0), Bundesliga (D1) and La Liga (SP1)

* 1,066 matches, of which 284 were played without spectators (Premier League 92, Bundesliga 82, La Liga 110)
  
* Matches from each league's restart date onwards are flagged as played without fans

Method
* Reshape each match into two rows, one per team, with columns for goals, shots, fouls and cards, and flags for home and empty (no spectators).

* Model each outcome with a Poisson regression:

outcome ~ home * empty + team + opponent

* home: home advantage with fans

* empty: change for away teams without fans

* home:empty: change in home advantage without fans (the main estimate)

* team and opponent control for team strength. Each league has its own reference opponent,

* since teams only play within their league.

* Check robustness with quasi-Poisson standard errors to account for overdispersion. No
  conclusions changed.

Shots, fouls and cards are modelled separately rather than used as controls in the goal model, since they are themselves affected by the crowd.

Limitations

* The pause changed more than the crowd. Restart matches came after a three-month break, with congested fixtures and five substitutions instead of three. These effects cannot be separated from the crowd effect.

* One season, three leagues. Results may not generalise to other leagues or seasons.

* Small sample for goals. 284 matches without fans is too few to estimate the goal effect precisely.

* Red cards are too rare to estimate.

* The model assumes one shared crowd effect for all teams. Team-specific effects cannot be
estimated with this data.

* Simplified flag for empty stadiums. A few matches played behind closed doors before the pause are counted as having fans.

