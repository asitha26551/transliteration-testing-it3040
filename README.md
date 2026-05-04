# IT3040 Assignment 1 (Option 1)

BSc (Hons) in Information Technology, Year 3  
IT3040 - ITPM Semester 1

This project automates transliteration checks for the Chat Sinhala feature at:

https://www.pixelssuite.com/chat-translator

## Assignment Objective

Evaluate how accurately chat-style Singlish input is converted to Sinhala output in the live web application.

In scope:
- Chat Sinhala transliteration accuracy testing only.

Out of scope:
- Standard Sinhala transliteration mode.
- Backend API testing.
- Performance, scalability, and security testing.

## 1) Install Python

Install Python 3.11 or 3.12 and verify:

```bat
python --version
pip --version
```

## 2) Install Browsers

Option A (recommended): install Google Chrome manually.  
Option B: let Playwright install Chromium.

## 3) Install Python Dependencies

From this project folder:

```bat
pip install -U pip
pip install playwright openpyxl
playwright install
```

## Run the Automation

From this folder, run:

```bat
python test_automation.py --excel "Assignment 1 - Test cases.xlsx" --url "https://www.pixelssuite.com/chat-translator" --wait-ms 5000 --type-delay-ms 80 --slow-mo-ms 200 --save-every 1 --keep-open
```

Notes:
- If you do not want the browser to stay open, remove `--keep-open`.
- Use `Ctrl+C` to stop when running with `--keep-open`.
- You can add `--headless` to run without visible browser UI.

## Excel Workflow

## Before Running Script

Open `Assignment 1 - Test cases.xlsx` and fill only these columns:
- `TC ID`
- `Input length type`
- `Input`
- `Expected output`

Do not manually fill:
- `Actual output`
- `Status`

## After Running Script

1. Reopen the Excel file.
2. Verify values written to:
   - `Actual output`
   - `Status`
3. Add two columns next to `Status`:
   - `Singlish input types covered`
   - `Evidence or rationale for the input type covered`
4. Fill those two columns manually using Appendix 2 style.

