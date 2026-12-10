# Does Population Predict World Cup Success? Combining JSON and CSV Data

![Population vs wins](images/population_vs_wins.png)

**Question:** did countries with larger populations win more matches at the 2018 FIFA World Cup?

This project combines two data formats using Python's standard library (`json`, `csv`) rather than pandas:
- **`world_cup_2018.json`:** nested match data (rounds → matches → teams and scores);
- **`country_populations.csv`:** 12,695 World Bank population records (country × year).

## Steps
1. Parse the nested JSON to get all 64 matches and the 32 teams, and count wins per team with a `find_winner()` helper (draws count as no win).
2. Filter the CSV to the 32 teams in 2018. This exposed a **name-matching problem**: only 27 of 32 countries matched at first, because of differences such as "Iran, Islamic Rep." vs "Iran" and "Korea, Rep." vs "South Korea". A `normalize_location()` mapping fixed it.
3. Convert populations from strings to integers and merge everything into one dictionary: `{country: {"wins": …, "population": …}}`.
4. Analyse: summary statistics, distributions, Pearson correlation and an annotated scatter plot.

## Result
- Wins: mean 1.6 and median 1 per team, heavily skewed. Belgium won 6 matches.
- **Correlation between population and wins: r = 0.08, essentially none.** Brazil (209M people) won 3, Belgium (11M) won 6 and Nigeria (196M) won 1.
- Football success depends far more on factors such as investment in the sport and player development than on population size.

**Caveat:** England's population uses the World Bank's United Kingdom figure, which overstates it.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook index.ipynb
```

*Originally a Flatiron School / Moringa School cumulative lab, completed.*
