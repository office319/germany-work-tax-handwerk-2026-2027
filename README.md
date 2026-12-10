---
license: cc-by-4.0
language:
  - de
  - pl
  - en
pretty_name: Germany Work, Tax and Handwerk Open Data Pack 2026/2027
size_categories:
  - n<1K
tags:
  - germany
  - labor-market
  - taxes
  - bafa
  - handwerk
  - wages
annotations_creators:
  - expert-generated
source_datasets:
  - original
multilinguality:
  - multilingual
configs:
  - config_name: sd_wages
    data_files: sd_wages_germany_2026_2027.csv
  - config_name: nf_polish_construction
    data_files: nf_polish_construction_de_2026_2027.csv
  - config_name: db_tax_netto
    data_files: db_germany_tax_netto_2026_2027.csv
  - config_name: prj_upholstery_nrw
    data_files: prj_upholstery_nrw_2026_2027.csv
  - config_name: fm24_bafa_windows
    data_files: fm24_bafa_windows_2026_2027.csv
---

# Germany Work, Tax and Handwerk Open Data Pack 2026/2027

Open data (CC BY 4.0) extracted from five public Press Kits published on 10 December 2026. The pack contains five CSV files and one combined JSON file. Every number comes from the five source pages. Nothing was added from other sources.

Author: Daniel Bala. License: [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). Version 1.0.0, 2026-12-10.

## Contents

| File | Topic | Language of text fields | Rows |
|---|---|---|---|
| `sd_wages_germany_2026_2027.csv` | Wages of Polish workers in Germany, 12 occupations | pl, en | 12 |
| `nf_polish_construction_de_2026_2027.csv` | Polish construction companies in Germany and formal requirements | pl | 7 |
| `db_germany_tax_netto_2026_2027.csv` | Statutory tax and benefit figures for employees | pl, de | 8 |
| `prj_upholstery_nrw_2026_2027.csv` | Mobile upholstery cleaning benchmarks in NRW | de, en | 14 |
| `fm24_bafa_windows_2026_2027.csv` | BAFA BEG EM window subsidy rules and worked examples | de, en | 12 |
| `germany_work_tax_handwerk_2026_2027.json` | All five datasets with metadata, methodology and limitations | en | n/a |
| `LICENSE` | Full CC BY 4.0 legal code | en | n/a |

All CSV files are UTF-8, comma separated, use a dot as decimal separator and have English column names. Each row carries `source_url` and `canonical_press_kit_url`.

## Canonical sources (Press Kits)

| Dataset | Canonical Press Kit |
|---|---|
| SelfDevelopment, wages | https://selfdevelopment.team/blog/prasa-zarobki-polakow-niemcy-2026-2027.html |
| NaszeFirmy.de, Polish construction companies | https://naszefirmy.de/prasa-polskie-firmy-budowlane-niemcy-2026-2027.html |
| Daniel Bala, tax and net pay | https://danielbala.pl/blog/prasa-podatki-netto-niemcy-2026-2027/ |
| Polsterreinigung Jülich, upholstery cleaning | https://polsterreinigungjuelich.de/blog/presse-polsterreinigung-nrw-daten-2026-2027.html |
| FensterMeister24, BAFA window subsidy | https://fenstermeister24.de/presse-bafa-fensterfoerderung-2026-2027.html |

The full wage report behind the SelfDevelopment dataset: https://selfdevelopment.team/blog/raport-zarobki-polakow-w-niemczech-2026-2027.html

## Dataset 1: sd_wages_germany_2026_2027.csv

Gross and net pay of 12 occupations performed by Poles in Germany in 2026 (midpoint of the range, 168 hours per month).

| rank | occupation_en | gross_hourly_min_eur | gross_hourly_max_eur | gross_monthly_168h_eur | net_monthly_tax_class_1_eur_approx | net_monthly_tax_class_3_eur_approx |
|---|---|---|---|---|---|---|
| 1 | Plumber and HVAC installer (SHK) | 19 | 27 | 3864 | 2532 | 2848 |
| 2 | Electrician | 18 | 25 | 3612 | 2395 | 2697 |
| 3 | Welder (MAG and TIG) | 17 | 25 | 3528 | 2349 | 2646 |
| 4 | CNC operator | 17 | 24 | 3444 | 2302 | 2594 |
| 5 | Bricklayer | 17 | 23 | 3360 | 2256 | 2542 |
| 12 | Seasonal and agricultural worker | 13.9 | 14.5 | 2386 | 1703 | 1867 |

The full table with all 12 occupations is in the CSV. Ranks 5 are tied (bricklayer, metalworker, drywall installer).

Key facts from the report (also in the JSON file):

- Midpoint of ranges: from 14.20 EUR gross per hour (seasonal work) to 23 EUR (plumber SHK).
- Monthly at 168 hours: from 2386 to 3864 EUR gross, about 1703 to 2532 EUR net in tax class I.
- Minimum wage: 13.90 EUR in 2026, 14.60 EUR from 1 January 2027. That is 117.60 EUR gross more per month at 168 hours and about 68 EUR net in tax class I.
- The South (Bavaria, Baden-Wuerttemberg) pays on average 20 percent more than the East (midpoint of ranges, 12 occupations).
- With a room of 500 EUR and living costs of 450 EUR, about 723 EUR per month remain at the 2026 minimum wage and about 1399 EUR at 21 EUR per hour.

Method and limits: gross ranges come from job offers for Poles in Germany in 2026. The midpoint is the average of the lower and upper bound, not a statistical median. Net values use 2026 tax parameters and contributions (no children, no church tax, statutory health insurance with an average additional contribution of 2.9 percent). This is a compilation of offer ranges, not a representative survey of all Poles in Germany.

## Dataset 2: nf_polish_construction_de_2026_2027.csv

Catalog size and the four formal requirements for Polish construction and finishing companies in Germany. Column `record_type` is `metric` or `formality`.

| id | name_pl | value | unit | legal_basis |
|---|---|---|---|---|
| catalog_company_count | Liczba firm w katalogu NaszeFirmy.de | 114 | companies | |
| bauabzugsteuer_rate_without_exemption | Potrącenie Bauabzugsteuer bez Freistellungsbescheinigung | 15 | percent of invoice value | § 48b EStG |
| formal_requirements_count | Liczba kluczowych formalności | 4 | requirements | |

Formalities: Gewerbeanmeldung, Handwerkskammer (HWK), Meisterpflicht, Freistellungsbescheinigung. The count of 114 describes one directory (NaszeFirmy.de, state of 10 December 2026), not all Polish companies in Germany.

## Dataset 3: db_germany_tax_netto_2026_2027.csv

| indicator_id | value | unit | legal_basis |
|---|---|---|---|
| mindestlohn_2026 | 13.90 | EUR gross per hour | Mindestlohn |
| mindestlohn_2027 | 14.60 | EUR gross per hour (from 2027-01-01) | Mindestlohn |
| grundfreibetrag_2026_single | 12348 | EUR | § 32a EStG |
| grundfreibetrag_2026_married_joint | 24696 | EUR | § 32a EStG |
| arbeitnehmer_pauschbetrag | 1230 | EUR per year | § 9a EStG |
| minijob_limit_2026_monthly | 603 | EUR per month | § 8 SGB IV |
| minijob_limit_2026_annual | 7236 | EUR per year | § 8 SGB IV |
| kindergeld_2026 | 255 | EUR per month per child | Familienkasse |

Net pay depends on tax class, health insurance fund and hours worked, so there is no single net amount for everyone.

## Dataset 4: prj_upholstery_nrw_2026_2027.csv

Orientation values of mobile spray extraction for sofa and mattress in the Rhineland and NRW (Jülich, Düren, Aachen, Köln, Erftstadt, Kerpen). Column `record_type`: `metric`, `comparison_loan_device`, `comparison_mobile_service`.

| id | value_min | value_max | unit | influencing factors |
|---|---|---|---|---|
| on_site_duration | 1 | 2 | hours | size, soiling, number of pieces |
| drying_time_sofa_armchair | 8 | 16 | hours | upholstery thickness, room temperature, ventilation |
| drying_time_mattress | 8 | 16 | hours | material build-up, air circulation |

Also in the file: method (spray extraction with a clear rinse), pricing model (fixed price after photos), six places in the service area and a four-point comparison between a rental device and a mobile professional service (residual moisture, soaking risk, chemistry, effort).

Limits: experience values of a single business, not a representative study. Times are ranges, not guarantees. Leather cleaning is not a standard service. The text fields are in German (original wording).

## Dataset 5: fm24_bafa_windows_2026_2027.csv

BAFA BEG EM subsidy for windows in residential buildings, state from 21 July 2026. Column `record_type`: `parameter` or `example`.

| id | value | unit |
|---|---|---|
| base_rate | 15 | percent |
| isfp_bonus_rate | 5 | percent, only on the cost share between 30000 and 60000 EUR |
| eligible_cost_cap_without_isfp | 30000 | EUR per dwelling unit |
| eligible_cost_cap_with_isfp | 60000 | EUR per dwelling unit |
| max_grant_without_isfp | 4500 | EUR |
| max_grant_with_isfp | 10500 | EUR |
| uw_max | 0.95 | W/m²K |

Worked examples (eligible costs, iSFP, grant): 20000 EUR without iSFP gives 3000 EUR; 30000 EUR without iSFP gives 4500 EUR; 30000 EUR with iSFP gives 4500 EUR (no bonus); 45000 EUR with iSFP gives 7500 EUR (6750 + 750); 60000 EUR with iSFP gives 10500 EUR.

Process order from the press kit: first a supply or service contract with a suspensive or resolutive condition, then the BAFA application through an energy efficiency expert, and only afterwards the start of works. Information without guarantee (ohne Gewähr).

## Loading the data

```python
import pandas as pd

wages = pd.read_csv("sd_wages_germany_2026_2027.csv")
print(wages[["occupation_en", "gross_monthly_168h_eur"]].head())
```

```python
from datasets import load_dataset

ds = load_dataset("csv", data_files="sd_wages_germany_2026_2027.csv")
```

## Citation

Please attribute the author and link the canonical Press Kit of the dataset you use.

```bibtex
@misc{bala2026germanywork,
  author       = {Bala, Daniel},
  title        = {Germany Work, Tax and Handwerk Open Data Pack 2026/2027},
  year         = {2026},
  month        = dec,
  note         = {Version 1.0.0, CC BY 4.0. Data extracted from five public Press Kits of 10 December 2026},
  url          = {https://selfdevelopment.team/blog/prasa-zarobki-polakow-niemcy-2026-2027.html}
}
```

Plain text: Daniel Bala, Germany Work, Tax and Handwerk Open Data Pack 2026/2027, CC BY 4.0, https://creativecommons.org/licenses/by/4.0/

## Disclaimer

The data is informational. It is not legal, tax or energy advice. Net amounts are approximations. Statutory and subsidy figures are reproduced as published in the Press Kits and may change. No warranty is given for accuracy or completeness.

## License

This dataset is licensed under CC BY 4.0. See the `LICENSE` file or https://creativecommons.org/licenses/by/4.0/legalcode
