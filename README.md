# NBA Player Efficiency in the Positionless Era

<!--
Save this as README.md at the top level of the project repo.
Replace your-username and repo-name in the links, and add your code and report files.
-->

### Research Question
Do traditional positions (point guard, shooting guard, small forward, power forward, center) still describe how NBA players produce? The project asks which stats best predict a player's scoring within each position, and whether a player's statistical profile matches their listed position, as a test of "positionless basketball."

### Data Set
- Per-game stats for every player with at least 10 games in a season over five NBA seasons (2021-2026), 845 players in total, from [Basketball Reference](https://www.basketball-reference.com).
- Six variables were used: points, rebounds, assists, steals, blocks and age. Rate stats such as shooting percentages were left out so every variable is a simple counting stat.
- Each player's stats were averaged across seasons for the PCA and summary statistics.

### Tools
- R (tidyverse, caret, ggplot2) for data cleaning, modeling and visualization - View [code](https://github.com/your-username/repo-name/blob/main/analysis.Rmd)
- Principal component analysis (PCA), stepwise regression, 10-fold cross-validation, logistic regression and k-means clustering

### Key Findings
- **Positions have different stat profiles.** Centers lead in rebounds (5.7 per game) and blocks (0.8). Point guards lead in assists (4.0) and steals (0.84).
- **PCA separates bigs from guards.** The first two components explain about 70% of the variance. PC1 reflects overall productivity, and PC2 separates players who excel at rebounds and blocks (centers) from those who excel at points and assists (point guards).
- **Each position has its own best predictors of scoring.** Assists and rebounds were kept for all five positions, while steals, blocks and age varied. In 10-fold cross-validation the position models reached $R^2$ of about $0.70$ to $0.75$, against $0.67$ for one league-wide model. Centers were the easiest to predict (RMSE of about $2.95$ points) and point guards the hardest (about $4.09$).
- **Classification works for centers and point guards, not for forwards.** Logistic models matched the listed position for about 55% of the 2,720 player-season rows (1,504 correct). Centers (81%) and point guards (73%) were classified best, while power forwards (25%) and small forwards (24%) were mostly misclassified, and about half of small forwards were labeled shooting guards.
- **Clustering agrees.** With five clusters, only one is clean: the rim-protector group (about 7.8 rebounds and 1.2 blocks per game), where 212 of 277 players are centers. The other clusters mix guards and forwards.
- **Takeaway:** Stats on paper separate centers and point guards from the rest, but shooting guards and forwards overlap heavily, which supports the idea that basketball is becoming positionless.

**Limits and next steps:** Efficiency is measured as points per game, which captures scoring volume rather than efficiency (for example, true shooting percentage). Only counting stats and age are used, with no minutes, usage or defensive tracking data. Classification accuracy was measured on the same data used to fit the models. Next steps are out-of-sample validation, rate stats and tracking data, and more clusters.

### Report
- Read the full write-up: [NBA Player Efficiency in the Positionless Era](Aburano_Chen_Chu_Smith_finalproject.pdf)
