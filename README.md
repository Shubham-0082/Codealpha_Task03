# Email Extractor Automation Tool

## Overview

This project is a Python-based automation tool designed to extract email addresses from `.txt` files and save them into a clean output file.

It scans one or multiple text files, uses regular expressions to identify valid email patterns, removes duplicates, and exports the results in a structured format.

This project demonstrates practical automation using Python for real-world repetitive tasks like data extraction and cleaning.

---

## Features

### Email Extraction

* Extracts all valid email addresses from text files
* Uses regular expressions for pattern matching
* Filters out invalid email formats

### Multi-File Support

* Processes all `.txt` files in a folder
* Combines results from multiple files
* Removes duplicate emails automatically

### Output Handling

* Saves extracted emails to a clean `.txt` file
* Optional structured formatting for readability

### Automation Features

* Automatically creates required folders
* Generates sample input data for testing
* Fully automated workflow option

---

## Technologies Used

* Python 3
* Regular Expressions (re module)
* File Handling
* OS Module
* Glob Module
* Data Structures (lists, sets)

---

## Project Structure

email-extractor-automation-python/

├── email_extractor.py

├── input_emails/

│   └── sample_emails.txt

├── extracted_emails/

│   └── emails_extracted.txt

├── README.md

├── requirements.txt

└── .gitignore

---

## How to Run

### Step 1: Clone Repository

```bash id="q1v9ss"
git clone https://github.com/your-username/email-extractor-automation-python.git
```

### Step 2: Navigate Folder

```bash id="7v3nqf"
cd email-extractor-automation-python
```

### Step 3: Run Script

```bash id="t4p9zm"
python email_extractor.py
```

---

## Example Input

```text id="v8k2sd"
Contact us at support@company.com or sales@business.org
For help: helpdesk@service.net
Invalid: user@domain, @gmail.com
```

---

## Example Output

```text id="c9k2lx"
EXTRACTED EMAIL ADDRESSES

1. support@company.com
2. sales@business.org
3. helpdesk@service.net

Total: 3 unique emails
```

---

## Learning Outcomes

This project demonstrates:

* Automation using Python scripts
* Regular expression pattern matching
* File input/output handling
* Directory and folder management
* Data cleaning and deduplication
* Real-world task automation thinking

---

## Future Improvements

* Web scraping email extraction
* GUI-based interface
* Export to Excel format
* Email domain filtering
* Scheduled automation (cron jobs)

---

## Author

**Shubham Singh Tomar**

Python Developer | Automation Enthusiast

---

## License

This project is licensed under the MIT License.
