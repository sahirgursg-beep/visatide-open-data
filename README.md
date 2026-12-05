# VisaTide open immigration data

Two immigration datasets as plain CSV, rebuilt automatically from the official publications and published by [VisaTide](https://visatide.com/open-data/):

| File | Rows | What it holds | Official source | Licence |
|---|---|---|---|---|
| [`data/express-entry-draws.csv`](data/express-entry-draws.csv) | every round since 2015 | Canada Express Entry rounds of invitations: draw number, date, round name, category, invitations, minimum CRS score, tie-breaking rule | [IRCC: Express Entry rounds of invitations](https://www.canada.ca/en/immigration-refugees-citizenship/corporate/mandate/policies-operational-instructions-agreements/ministerial-instructions/express-entry-rounds.html) | [Open Government Licence – Canada](https://open.canada.ca/en/open-government-licence-canada) |
| [`data/uk-going-rates.csv`](data/uk-going-rates.csv) | one row per SOC 2020 code | UK Skilled Worker going rates from Tables 1 and 1a of Appendix Skilled Occupations, annual and hourly, with the 70th, 80th and 90th percentile rates | [UK Home Office: Appendix Skilled Occupations](https://www.gov.uk/guidance/immigration-rules/immigration-rules-appendix-skilled-occupations) | [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/) |

Column types are described in [`datapackage.json`](datapackage.json) (Frictionless Data format).

## How it stays current

VisaTide collects each dataset from the official source: Express Entry after every draw, the going rates on a weekly check. A GitHub Action in this repository copies the published files from `https://visatide.com/data/` once a day and commits only when something changed, so the commit history doubles as a change log.

To browse the same data with charts and explanations:

- [Express Entry draws and CRS cut-offs](https://visatide.com/canada/express-entry/draws/)
- [UK Skilled Worker going rates](https://visatide.com/uk/going-rates/) and the [salary checker](https://visatide.com/uk/skilled-worker-salary-calculator/)

## Quick start

```python
import pandas as pd

draws = pd.read_csv("https://raw.githubusercontent.com/sahirgursg-beep/visatide-open-data/main/data/express-entry-draws.csv", parse_dates=["date"])
print(draws.groupby(draws.date.dt.year).invitations.sum())
```

## Licence and attribution

The data is public sector information. Each file keeps the licence of its source, listed in the table above; please credit the official source when you reuse it. If this compilation saved you time, a link to [visatide.com](https://visatide.com/) is appreciated.

The files are provided as is. Check the official source before relying on a figure for an application.

Maintained by ZAL Enterprise Ltd (Zync AI Labs), a company registered in England and Wales (company number 17616821).
