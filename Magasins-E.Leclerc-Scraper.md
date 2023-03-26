# Introduction
This repository contains a Python script that scrapes the addresses of E.Leclerc stores from their website. The script uses Selenium to navigate to each store's webpage and extract the address information. The addresses are then saved to a CSV file for further analysis.

# Installation
To use this script, you'll need to have Python 3 and the following Python libraries installed:

* pandas
* selenium
You'll also need to download the [ChromeDriver](https://chromedriver.chromium.org/downloads) executable and place it in the same directory as the script.

# Usage
To run the script, open a terminal or command prompt and navigate to the directory containing the script. Then run the following command:
`python magasinelseleniumv4.py`
The script will read in a CSV file containing the URLs of E.Leclerc store pages and scrape the address information from each page. The addresses will be saved to a CSV file named "adresses_magasins.csv".

By default, the script will scrape all of the URLs in the CSV file. You can modify the script to scrape a specific number of URLs by changing the value of the num_urls variable.

# Contributing
If you have suggestions for how to improve this script, or if you've found a bug, please open an issue or pull request in this repository.

# License
This project is licensed under the [MIT License](https://opensource.org/licenses/MIT).