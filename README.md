# currency_report

#project overview

A Python-based tool for automating currency exchange rate reporting. The project retrieves exchange rata date via an external API, processes it using pandas, calculates currency rate changes, generates structured reports.

#project objectives

The main purpose is to automate routine tasks, to reduce processing time and to improve the efficiency.

#features

Functions:
Automatic retrieval
Support for multiple currencies
Calculation of exchange rate changes

#tech stack

Python
Requests
Pandas
OpenPyXL
Jupyter Notebook
JSON

#data source

The project uses currency exchange rate data provided by
the CBR XML Daily API.

API endpoint:

https://www.cbr-xml-daily.ru/daily_json.js

The API provides official exchange rates published by
the Central Bank of Russia, including current and
previous exchange rates, currency names and nominal values.


#project structure

- `currency_report.ipynb` — main project notebook
- `requirements.txt` — project dependencies
- `README.md` — project documentation
- `.gitignore` — excluded files and directories

#how to run

1.clone the repository
2.install dependencies
3.launch Jupyter Notebook
4.run the project

#example output 

You can download a sample generated report here:

[Download sample Excel report](currency_report.xlsx)
