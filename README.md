# 👥 Demographic Data Analyzer

![Python](https://img.shields.io/badge/Python-3.8%2B-blue) ![pandas](https://img.shields.io/badge/pandas-data%20analysis-150458) ![License](https://img.shields.io/badge/License-MIT-green)

Uses **pandas** to answer questions about a US Census dataset of ~32,500 people (the 1994 "Adult" dataset): who they are, how educated they are, and who earns more than $50K a year.

Built as part of the [freeCodeCamp Data Analysis with Python](https://www.freecodecamp.org/learn/data-analysis-with-python/) certification.

## Questions it answers

| Question | Result |
|---|---|
| How many people of each race are in the data? | White 27,816 · Black 3,124 · Asian-Pac-Islander 1,039 · Amer-Indian-Eskimo 311 · Other 271 |
| Average age of men | 39.4 |
| Percentage with a Bachelor's degree | 16.4% |
| Earn >50K with advanced education (Bachelors, Masters, Doctorate) | 46.5% |
| Earn >50K without advanced education | 17.4% |
| Minimum hours worked per week | 1 |
| Earn >50K among those working the minimum hours | 10.0% |
| Country with the highest share earning >50K | Iran (41.9%) |
| Most popular occupation for >50K earners in India | Prof-specialty |

> These numbers come from running `main.py` on the included dataset.

## Tech stack

- **Python**
- **pandas**: filtering, grouping, `value_counts()` and percentage calculations

## Project structure

```
demographic-data-analyser/
├── demographic_data_analyzer.py   # calculate_demographic_data()
├── main.py                        # prints the results, then runs the tests
├── test_module.py                 # unit tests
├── adult.data.csv                 # dataset
└── requirements.txt
```

## Getting started

```bash
git clone https://github.com/sanjaym2607-source/demographic-data-analyser.git
cd demographic-data-analyser

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install -r requirements.txt
python main.py                  # prints the results and runs the tests
```

## Running the tests

```bash
python -m unittest test_module
```

## Acknowledgements

Project brief and tests by [freeCodeCamp](https://www.freecodecamp.org/). Data from the 1994 US Census Bureau database, via the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/2/adult).

## License

The code I wrote for this project (my solution) is released under the [MIT License](LICENSE).

The project template, `main.py`, `test_module.py`, and the dataset (1994 US Census data via the UCI Machine Learning Repository) come from freeCodeCamp or the original data sources. They are not covered by my license and remain the property of their respective owners.
