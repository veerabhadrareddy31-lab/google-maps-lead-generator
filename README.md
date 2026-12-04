# 🗺️ Google Maps Business Lead Generator

**An automated Python-based business lead collection tool that extracts publicly displayed local business information and organizes it into structured CSV datasets.**

<p align="center">
  <img src="output_preview1.png" width="32%" alt="Business lead output preview 1"/>
  <img src="output_preview2.png" width="32%" alt="Business lead output preview 2"/>
  <img src="output_preview3.png" width="32%" alt="Business lead output preview 3"/>
</p>

## 📌 Overview

Google Maps Business Lead Generator is a Python automation project designed to collect publicly displayed business information from Google Maps search results.

The tool uses Selenium browser automation to navigate search results, visit individual business profiles, extract available information, and export the collected records into a CSV file using Pandas.

It demonstrates practical applications of Python, browser automation, web data extraction, and structured data processing.

## ✨ Features

- 🔎 Search local businesses by category and location.
- 🏢 Extract business names.
- 📞 Collect available phone numbers.
- 📍 Extract business addresses.
- ⭐ Collect displayed business ratings.
- 🌐 Retrieve available website URLs.
- 📧 Attempt to extract publicly displayed email links.
- 📊 Organize collected information using Pandas.
- 📁 Export results into a CSV file.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Selenium | Browser automation |
| Chrome WebDriver | Browser interaction |
| WebDriver Manager | ChromeDriver management |
| Pandas | Data processing and organization |

## ⚙️ How It Works

1. Launches Chrome using Selenium.
2. Opens a Google Maps business search.
3. Scrolls through the available business results.
4. Opens individual business listings.
5. Extracts available business information.
6. Organizes the collected records into a Pandas DataFrame.
7. Exports the results into a CSV file.

## 📂 Sample Output

The generated CSV file contains the following columns:

| Column | Description |
|---|---|
| Business Name | Name of the business |
| Website Name | Website URL when available |
| Phone | Business contact number |
| Address | Business location |
| Rating | Displayed business rating |
| Email | Email link when available |

**Example search:** Dentists in Hyderabad

**Output filename:** `All_Dentists_Hyderabad_With_Email.csv`

Email addresses may not be available for every business listing.

## 🚀 Installation

### 1. Clone the repository

```bash
git clone https://github.com/veerabhadrareddy31-lab/google-maps-lead-generator.git
```

### 2. Navigate to the project folder

```bash
cd google-maps-lead-generator
```

### 3. Install dependencies

```bash
pip install selenium pandas webdriver-manager
```

### 4. Run the script

```bash
python dentist_scraper.py
```

**Requirements:**
- Python installed on your system.
- Google Chrome browser.
- Internet connection.

## 📸 Output Previews

The repository includes sample screenshots demonstrating the structured business lead output.

- [View Preview 1](output_preview1.png)
- [View Preview 2](output_preview2.png)
- [View Preview 3](output_preview3.png)

## 🎯 Use Cases

- Local business research.
- Market research and analysis.
- Exploring business directories.
- Learning Python browser automation.
- Practicing structured data extraction.

## ⚠️ Responsible Usage

This project is intended for educational purposes and responsible data research.

- Respect Google Maps Terms of Service and applicable laws.
- Do not collect or use personal information without an appropriate lawful basis.
- Avoid excessive automated requests.
- Use authorized data access methods and APIs where appropriate.
- Do not use collected information for unsolicited or prohibited communications.

## 👨‍💻 Author

**Veera Bhadra Reddy**

Python Developer | Automation Enthusiast | AI-Assisted Application Builder

- GitHub: [@veerabhadrareddy31-lab](https://github.com/veerabhadrareddy31-lab)

---

<p align="center">
  <b>Built with Python 🐍 and a passion for automation.</b>
</p>
