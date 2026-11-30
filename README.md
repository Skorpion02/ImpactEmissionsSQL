# ImpactEmissionsSQL

> MySQL analysis of 2020–2023 Madrid air-quality records: merging, cleaning and monthly trends with window functions.

[![License](https://img.shields.io/github/license/Skorpion02/ImpactEmissionsSQL?color=blue)](LICENSE)
[![Last Commit](https://img.shields.io/github/last-commit/Skorpion02/ImpactEmissionsSQL?logo=github)](https://github.com/Skorpion02/ImpactEmissionsSQL/commits/main)
[![Open Issues](https://img.shields.io/github/issues/Skorpion02/ImpactEmissionsSQL?color=yellow)](https://github.com/Skorpion02/ImpactEmissionsSQL/issues)
[![Forks](https://img.shields.io/github/forks/Skorpion02/ImpactEmissionsSQL?style=social)](https://github.com/Skorpion02/ImpactEmissionsSQL/network/members)
[![Stars](https://img.shields.io/github/stars/Skorpion02/ImpactEmissionsSQL?style=social)](https://github.com/Skorpion02/ImpactEmissionsSQL/stargazers)

---

## 🌍 Project Overview

**ImpactEmissionsSQL** is a project designed to analyze emissions data using SQL (MySQL) on 2020–2023 air-quality data from 24 Madrid monitoring stations.

---

## 📑 Table of Contents

- [Project Overview](#-project-overview)
- [Features](#-features)
- [Installation](#-installation)
- [Project Structure](#-project-structure)
- [Contributing](#-contributing)
- [License](#-license)
- [Contact](#-contact)

---

## ✨ Features

- Combines four yearly datasets into one table.
- Descriptive stats per pollutant and station (min, max, avg, stddev).
- Monthly/quarterly averages, annual rankings and running averages with window functions (RANK, LAG/LEAD, FIRST_VALUE).

---

## 🚀 Installation

1. **Clone the repository**
    ```bash
    git clone https://github.com/Skorpion02/ImpactEmissionsSQL.git
    cd ImpactEmissionsSQL
    ```

2. **Set up your SQL environment**
    - Use MySQL 8+ (window functions required).
    - Import each `emisionesYYYY.csv` as a table `emisionesYYYY`, then run `emisiones.sql`.

---

## 🛠️ Usage

- Run `emisiones.sql` to build `emisiones_total` and answer the 15 analysis questions.
- Customize queries for your specific dataset as needed.

---

## 📁 Project Structure

```
ImpactEmissionsSQL/
├── emisiones.sql
├── emisiones2020.csv, emisiones2021.csv, emisiones2022.csv, emisiones2023.csv
├── Emisiones.pdf   # Assignment brief (15 questions)
└── README.md 
```

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!  
Feel free to check the [issues page](https://github.com/Skorpion02/ImpactEmissionsSQL/issues) or submit a pull request.

---

## 📃 License

Distributed under the [MIT License](LICENSE).

---

## 📫 Contact

For questions, suggestions, or feedback, please open an issue or contact [Skorpion02](https://github.com/Skorpion02).

---

⭐️ **If you found this project helpful, please give it a star!**

---

<div align="center">
  <b>Made with ❤️ by Skorpion02</b>
</div>
