# Hello World Flask Website

This repository contains a minimal **Flask** application that serves a simple "Hello, World!" web page.

## Files

- **app.py** – The Flask backend. It defines a single route (`/`) that returns the `index.html` file.
- **index.html** – Basic frontend displaying a greeting.
- **requirements.txt** – Lists the Python dependencies (Flask).
- **README.md** – This documentation.

## Getting Started

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd <repository-folder>
   ```
2. **Create a virtual environment (optional but recommended)**
   ```bash
   python -m venv venv
   source venv/bin/activate   # On Windows use `venv\Scripts\activate`
   ```
3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```
4. **Run the application**
   ```bash
   python app.py
   ```
   The server will start at `http://127.0.0.1:5000/`.

5. **Visit the site**
   Open a web browser and navigate to `http://127.0.0.1:5000/` to see the "Hello, World!" page.

## Description

The purpose of this project is to illustrate a basic web service using Flask that serves a static HTML page. It fulfills the requirement of a "hello world website" with both backend and frontend components.

---

Feel free to expand the project by adding more routes, templates, static assets, or any other functionality you need.