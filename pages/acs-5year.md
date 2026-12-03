# American Community Survey 5-year estimates

Use the U.S. Census Bureau’s ACS 5-year product for characteristics such as
median household income at tract level. For change over time, start with two
five-year windows that share no years. Then check geography, measure
definitions, and margins of error for that specific comparison.

```toml ergo
[dataset]
ergo = "0.5"
slug = "acs-5year"
title = "American Community Survey 5-year estimates"
publisher = "U.S. Census Bureau"
subject = "https://www.census.gov/data/developers/data-sets/acs-5year.html"
source_urls = ["https://api.census.gov/data/2019/acs/acs5", "https://api.census.gov/data/2024/acs/acs5"]
contribute = "https://github.com/lavallee/kickstand-directory/issues"
pitfall = "An ACS 5-year release pools five years. Two adjacent releases share four years, so use non-overlapping windows for change comparisons."
status = "live"
confidence = "B"
updated = "2026-12-02"
unknowns = ["No API payloads or individual variables were checked for this report.", "Comparability of specific tracts, measures and tables must be checked for each pair of periods."]

[dataset.coverage]
years = "Illustrated with 2015–2019 and 2020–2024"
grain = "A five-year period by geography and estimate"
entities = "U.S. and Puerto Rico geographies. Detailed tables reach block groups, and subject tables and data profiles reach census tracts."

[dataset.acquisition]
access = "public"
credentials = "The Census Data API requires a Census API key."
format = "Census Data API and alternative access methods listed by the publisher"
method = "Choose a release vintage and table type using the Census developer page."
cadence = "annual"
```

## Comparing tract-level estimates

Start with **2015–2019 versus 2020–2024**. Those periods share no survey years.
For a median household income comparison, confirm that the tracts and the
measure match across the two releases, check the dollar basis, and retain the
margins of error to evaluate the difference. The publisher lists tracts for
detailed tables, subject tables, and data profiles. Its comparison profiles
only reach places and county subdivisions.

- [Census comparison guidance](https://www.census.gov/programs-surveys/acs/guidance/comparing-acs-data.html)
- [ACS 5-year products and API vintages](https://www.census.gov/data/developers/data-sets/acs-5year.html)

### Consecutive five-year releases share four years

```toml ergo
[issue]
id = "overlapping-five-year-windows"
title = "Consecutive five-year releases share four years"
effect = "misleads"
type = "coverage"
status = "monitor"
core = true
discovered = "2026-12"
detection = "Expand each release ending year into its inclusive five-year period and check which years the two periods share."
misuse = "Treat the difference between 2019–2023 and 2020–2024 as change between independent annual observations."
instead = "Start with non-overlapping five-year periods and check whether the geography and measure are comparable."

[issue.scope]
years = "ACS 5-year estimates"
tables = ["Five-year estimates compared across releases"]
```

```toml ergo
[practice]
id = "choose-non-overlapping-periods"
title = "Compare non-overlapping five-year periods"
authority = "publisher"
question = "Which ACS 5-year periods can I use to estimate change?"
rule = ["Choose two periods that share no years.", "Check the Census comparison guidance for the measure and geography.", "Keep the two estimates’ margins of error and account for uncertainty when interpreting the difference."]
naive = "Compare consecutive five-year releases as if they were estimates for the ending year alone."
because = "The five-year products pool observations from all years in the period, and geography and variables can change."
addresses = ["overlapping-five-year-windows"]
```

```toml ergo
[quote]
text = "Do not compare overlapping datasets"
source = "https://www.census.gov/programs-surveys/acs/guidance/comparing-acs-data.html"
retrieved = "2026-12-02"
supports = ["choose-non-overlapping-periods"]
```

## What was checked

```toml ergo
[validation]
date = "2026-12-02"
method = "Read the Census Bureau’s comparison guidance and ACS 5-year API product page."
result = "The guidance specifies non-overlapping periods, and the product page gives 2015–2019 versus 2020–2024 as an example. The API product page documents census-tract coverage. This was a documentation check; no data queries were run."
```
