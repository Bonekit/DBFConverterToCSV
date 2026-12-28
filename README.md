# README - DBFConverterToCSV

<!-- TABLE OF CONTENTS -->

## Index

- [About the Project](#about-the-project)
  - [Built With](#built-with)
- [Getting Started](#getting-started)
  - [Installation](#installation)
- [License](#license)
- [Contact](#contact)
- [Acknowledgements](#acknowledgements)

<!-- ABOUT THE PROJECT -->

## About The Project

The DBFConverterToCSV convert all DBF files to CSV files.  
The script will loop over all DBF files, when a DBF file can´t be converted the script will jump to the next file.

### Built With

- [Python](https://www.python.org/)

<!-- GETTING STARTED -->

## Getting Started

Read the install instructions below...

### Installation

1. Install Python3 from https://www.python.org/
2. Use the command line to enter:  
   `pip install -r requirements.txt`  
   -r is an option to let pip install from a requirements file
3. Copy the script into the path where the DBF files are, then execute the script via the command-line.

If a table uses memo fields, keep its matching `.dbt` or `.fpt` file in the same directory
as the `.dbf` file (for example, `orders.dbf` and `orders.dbt`). If the memo file is missing,
the converter skips that table to avoid losing memo data and continues with the remaining files.

<!-- LICENSE -->

## License

Distributed under the MIT License. See `LICENSE` for more information.

<!-- CONTACT -->

## Contact

Tobias Menzel - [@BonekitDEV](https://twitter.com/BonekitDEV)

Project Link: [DBFConverterToCSV](https://github.com/Bonekit/DBFConverterToCSV)

<!-- ACKNOWLEDGEMENTS -->

## Acknowledgements

- [GitHub Emoji Cheat Sheet](https://www.webpagefx.com/tools/emoji-cheat-sheet)
- [Choose an Open Source License](https://choosealicense.com)
- [GitHub Pages](https://pages.github.com)
- [Python](https://python.org)
