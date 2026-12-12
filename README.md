# Print books and e-books at the Seattle Public Library

Johnny Ju · University of Washington · HCDE 410 · Autumn 2026

[Open the research notebook](proposal.ipynb) · [Monthly data](data/monthly.csv) · [Annual cross-check](data/annual_check.json) · [License](LICENSE)

Between 2022 and 2025, recorded e-book checkouts rose 13.8% while print checkouts fell 6.5%. The annual figures hide a difference: in 2024 e-books reached their lowest monthly total in June, print in July. The notebook compares the same calendar months across years and uses 2019–2021 as context. It does not track individual readers.

## Run the study

1. Download or clone this repository and keep the `data` directory next to `proposal.ipynb`. Open the notebook from the repository root. It is the continuation of the [original proposal and plan](https://github.com/Johnny987-afk/hcde-410-final/blob/fb3e9279183e038123110f05bafbabd01fd17599/proposal.ipynb).
2. Use a Python 3 Jupyter notebook with pandas and Matplotlib. The analysis was tested with Python 3.12.16, pandas 2.2.3 and Matplotlib 3.10.8. If a local environment needs these packages, run `python -m pip install jupyterlab pandas==2.2.3 matplotlib==3.10.8` and start `jupyter lab`. On a course JupyterHub with those libraries available, skip installation.
3. Restart the Python kernel and run all cells from the top. No API key or internet connection is needed for the saved data. The charts are embedded in the notebook; no separate image files are needed.
4. Check the outputs: 84 months per format, 48 in the main study, 22,542,912 combined checkouts for 2022–2025, eight matching annual counts and two figures. If an assertion fails, check file versions and label changes before interpreting results.

## Where the numbers come from

The source is The Seattle Public Library's [Checkouts by Title](https://data.seattle.gov/Community-and-Culture/Checkouts-by-Title/tmmm-ytt6) on the City of Seattle Open Data portal. Both files below were retrieved on December 11, 2026. They are server-side summaries, not borrower-level records. A checkout is an event, not a unique reader or a completed book.

| Saved file | Exact download | Contents |
| --- | --- | --- |
| [data/monthly.csv](data/monthly.csv) | [Monthly API request](https://data.seattle.gov/resource/tmmm-ytt6.csv?%24select=checkoutyear%2Ccheckoutmonth%2Cusageclass%2Cmaterialtype%2Csum(checkouts)%20as%20total_checkouts&%24where=checkoutyear%20between%202019%20and%202025&%24group=checkoutyear%2Ccheckoutmonth%2Cusageclass%2Cmaterialtype&%24order=checkoutyear%2Ccheckoutmonth%2Cusageclass%2Cmaterialtype&%24limit=10000) | 2,531 month/class/material groups, 2019–2025. All material labels kept so the filters can be checked. |
| [data/annual_check.json](data/annual_check.json) | [Annual API request](https://data.seattle.gov/resource/tmmm-ytt6.json?%24select=checkoutyear%2Cusageclass%2Cupper%28materialtype%29+as+format%2Csum%28checkouts%29+as+total_checkouts&%24where=checkoutyear+between+2022+and+2025+and+%28%28usageclass+%3D+%27Physical%27+and+materialtype+%3D+%27BOOK%27%29+or+%28usageclass+%3D+%27Digital%27+and+upper%28materialtype%29+%3D+%27EBOOK%27%29%29&%24group=checkoutyear%2Cusageclass%2Cupper%28materialtype%29&%24order=checkoutyear%2Cusageclass&%24limit=100) | Eight year/class/format groups, 2022–2025. Separate calculation from the same source for checking the main results. |

To repeat the extraction, open each API link and save the response with the indicated name in a **fresh copy** of the project. Keep the original files for comparison. The portal can revise historical records. The monthly request has a limit of 10,000 grouped rows and the annual one a limit of 100; neither limit was reached in this snapshot. The study uses each month as reported, with no estimates for days or weeks.

### Fields and choices

- `checkoutyear` and `checkoutmonth`: calendar year and month. The annual file has no month field.
- `usageclass`: Physical or Digital. `materialtype` is the original category. The annual query calls the uppercase category `format`.
- `total_checkouts`: sum of the source's `checkouts` field in each group. Nothing in the calculation counts raw title rows as loans.
- Main series: Physical + `BOOK` versus Digital + `EBOOK` or `Ebook`. Audiobooks, mixed labels and other materials are excluded. Section 5.4 tests adding the separate `LARGEPRINT` label to print.
- Digital counts include renewals; physical counts exclude them. The two series measure recorded activity and should not be read as a head count. See sections 4 and 6 of the notebook for coverage, outage timing and other limitations.

## License and assistance

The repository's existing [MIT license](LICENSE) applies to the project code. The City [lists the source data as public domain](https://data.seattle.gov/Community-and-Culture/Checkouts-by-Title/tmmm-ytt6/about_data). The notebook credits the library and links the outside sources.

OpenAI's ChatGPT assisted with source checks, python code and figures.
