# Project Overview
The project is aimed at creating a dashboard in Google Data Studio that reconciles a customer file with the categorization of a set of stores. The project uses three separate codes, each serving a different purpose:

* **Code 1:** Scrapes the addresses of stores listed on a set of web pages obtained from Google Analytics 4 and generates a CSV file.
* **Code 2:** Cleans up the client file and generates a CSV file.
* **Code 3:** Merges the two CSV files using the 'store name' field as a join key.

# Installation
To use this project, you'll need to install the following packages:

* **'pandas':** A data manipulation library used for reading, cleaning, and merging CSV files.
* **'selenium':** A web testing library used for scraping web pages.
To install these packages, you can use pip:

`pip install pandas selenium`

You'll also need to have Google Chrome installed, as Selenium uses ChromeDriver to interact with web pages.

# Usage
To use this project, follow these steps:

1. Clone the repository to your local machine.
1. Install the required packages (see Installation section).
1. Run each code segment in order (Code 1, Code 2, Code 3).
1. Verify that the resulting CSV file contains the expected data.
1. Import the resulting CSV file into Google Data Studio and use it to create your dashboard.

# License
This project is licensed under the MIT License. Feel free to use, modify, and distribute the code as you see fit. However, please note that the project comes with no warranty or guarantee of any kind. Use at your own risk.