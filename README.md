# MLB Scoring First Win Probabilities
Examining how the timing and magnitude of the first lead influence outcomes of Major League Baseball games

### Summary
This project investigated the impact scoring first had on MLB. Using a custom dataset of more than 65,000 historical games collected through the MLB Stats API, exploratory analysis and machine learning models were used to quantify the significance of scoring first.

The analysis found that scoring first is a stronger indicator of victory than might be expected. Evaluating twenty-eight seasons of game data revealed that, historically, the team that scores first won nearly two-thirds of games, with over half of all first scores occurring in the first inning. Even modest early leads increased a team's likelihood of winning.

One of the most notable findings was identifying a measurable impact of home‑field advantage. For a given inning and initial lead size, home teams averaged a 10.7% higher probability of winning than visiting teams who scored first under the same conditions.

Both exploratory analysis and predictive modeling demonstrated that the timing and magnitude of the first lead had a significant impact on game outcomes. When games remained scoreless into the later innings, the first run gained incredible value. Likewise, initial multi-run leads substantially improved a team's chances of winning, with each additional run considerably increasing expected win probability. Model predictions also revealed a characteristic zigzag pattern between the top and bottom halves of innings, illustrating the influence of home-field advantage between Top and bottom halves of innings.

In the end, the models reinforced the earlier analysis: large initial leads matter, late initial leads matter, but regardless of when or by how much, scoring first matters.

### Research Questions
#### Question 1:
Does scoring first in a Major League Baseball game increase a team's chances of winning?
#### Question 2:
Can game outcomes be predicted based on the inning and size of the first lead?

### Key Findings
- Team scoring first won nearly two-thirds of games
- Over half of first scores occurred in the first inning
- Home teams averaged a 10.7% higher win probability under identical first-scoring conditions
- Larger and later first leads substantially increased expected win probability
- Predictions in early innings were cautious, but better reflected historical expectations in later innings

### Tools & Technologies
- Python
- Tableau
- MLB Stats API
- pandas
- NumPy
- scikit-learn
- XGBoost
- matplotlib
