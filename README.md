# 🔒 AI Code Security Scanner

An AI-powered command-line security scanner that analyzes source code for common security vulnerabilities using Google's Gemini API.

The scanner reads a source code file, sends it to Gemini for analysis, and produces a structured security report containing:

- Vulnerability severity
- Vulnerability type
- Description
- Security impact
- Recommended code fix

---

# Features

- AI-powered code analysis
- Fast command-line interface
- Colored severity output
- Simple setup
- Uses Google Gemini API
- Cross-platform (Windows, Linux, macOS)

---

# Current Capabilities

The scanner currently performs:

- Source code security review
- AI vulnerability detection
- Suggested fixes
- Severity classification

Severity Levels

- 🔴 Critical
- 🟠 High
- 🔵 Medium
- 🟢 Low

---

# Supported Languages

Currently, the scanner accepts **any text-based source code file** because Gemini understands many programming languages.

Examples include:

- Python (.py)
- JavaScript (.js)
- TypeScript (.ts)
- Java (.java)
- C (.c)
- C++ (.cpp)
- C# (.cs)
- Go (.go)
- Rust (.rs)
- PHP (.php)
- Ruby (.rb)
- Swift (.swift)
- Kotlin (.kt)
- HTML
- CSS
- SQL
- Shell/Bash (.sh)

Although many languages work well, results may vary depending on the language and code complexity.

---

# Project Structure

```
AI-Code-Security-Scanner/

├── scanner.py
├── vulnerable.py
├── requirements.txt
├── .env
├── .env.example
├── .gitignore
└── README.md
```

---

# Requirements

- Python 3.10+
- Google Gemini API Key
- Internet Connection

---

# Installation

## 1. Clone Repository

```bash
git clone https://github.com/mahir030/AI-Code-Security-Scanner.git

cd AI-Code-Security-Scanner
```

---

## 2. Create Virtual Environment

Linux / macOS

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Windows

```powershell
python -m venv .venv
.venv\Scripts\activate
```

---

## 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

# Configuration

Create a `.env` file in the project root.

Example:

```text
GOOGLE_API_KEY=YOUR_API_KEY_HERE
```

You can copy from:

```
.env.example
```

---

# Getting a Gemini API Key

1. Visit Google AI Studio.
2. Create an API key.
3. Copy the key.
4. Paste it inside `.env`.

---

# Usage

Basic syntax

```bash
python scanner.py <source_file>
```

Example

```bash
python scanner.py vulnerable.py
```

Another example

```bash
python scanner.py app.py
```

---

# Example Output

```
============================================================
Scanning: vulnerable.py
============================================================

SEVERITY: HIGH

TYPE: SQL Injection

DESCRIPTION:
Unsanitized user input is used directly inside an SQL query.

IMPACT:
An attacker could read or modify the database.

FIX:

cursor.execute(
    "SELECT * FROM users WHERE id=?",
    (user_id,)
)
```

---

# How It Works

1. Loads the Gemini API key from `.env`.
2. Reads the selected source code file.
3. Sends the code to Gemini.
4. Gemini performs a security analysis.
5. The scanner formats the results.
6. Severity levels are colorized.
7. Findings are displayed in the terminal.

---

# Dependencies

- python-dotenv
- google-genai
- colorama

Install them using

```bash
pip install -r requirements.txt
```

---

# Error Handling

The scanner currently checks for:

- Missing API key
- Missing source file

Future versions will include:

- API rate limit handling
- Invalid file types
- Large file detection
- Timeout handling

---

# Limitations

Current version scans:

- One file at a time

Current version does not yet support:

- Entire project scanning
- Directory scanning
- PDF reports
- HTML reports
- SARIF export
- OWASP mapping
- CVE lookup
- Static code parsing
- Offline scanning

These features are planned for future releases.

---

# Roadmap

Planned improvements

- Directory scanning
- Multi-file analysis
- Language detection
- Static analysis engine
- Report generation (PDF/HTML)
- SARIF support
- Risk score
- Rule engine
- CI/CD integration
- Docker support
- GitHub Action
- Local LLM support

---

# Security Notice

This tool provides AI-assisted security analysis.

Always manually verify findings before applying fixes in production environments.

---

# License

Choose a license before publishing.

Examples:

- MIT
- Apache 2.0
- GPL v3

---

# Author

**Mahir Ahmed**

GitHub:

https://github.com/mahir030

---
