# Auto Trailer Viewer 🎬🤖

Auto Trailer Viewer is a Node.js-based automation script that uses **Puppeteer** to scrape trending movies from IMDb and automatically search and play their trailers on YouTube.

This project demonstrates browser automation, web scraping, and interaction with dynamic web pages using a headless browser.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [Technologies Used](#technologies-used)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)

---

## Project Overview

The **Movie Automation Bot** automates the process of discovering trending movies and watching their trailers.

It performs the following steps:
1. Scrapes trending movie titles from IMDb.
2. Selects a subset of movies.
3. Searches each movie trailer on YouTube.
4. Plays the first video result automatically.

This project is useful for learning **web automation, scraping, and browser control using Puppeteer**.

---

## Features

- 🎬 Scrapes trending movies from IMDb  
- 🔍 Automatically searches trailers on YouTube  
- ▶️ Plays videos without manual interaction  
- 🤖 Fully automated browser workflow  
- 🧠 Demonstrates DOM manipulation and scraping  
- ⚡ Uses Puppeteer for real browser automation  

---

## Technologies Used

- **Runtime:** Node.js  
- **Automation Library:** Puppeteer  
- **Language:** JavaScript  
- **Web Sources:** IMDb, YouTube  

---

## Installation

### Prerequisites

Make sure you have:

- [Node.js](https://nodejs.org/) (v14 or higher)
- npm (comes with Node.js)

---

### Steps

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Anshuman-Jha-01/Auto-trailer-viewer.git
   cd auto-trailer-viewer
    ```

2. **Install dependencies:**
    ```bash 
    npm install
    ```

3. **Run the script using:**
    ```bash
    node automate.js
    ```

---

## Usage

**What Happens:**
1. A browser window opens (non-headless mode)
2. IMDb trending movies page is visited
3. Top trending movie titles are extracted
4. For each movie:
    - YouTube is opened
    - Trailer is searched
    - First video is played
    - Each trailer plays for ~30 seconds

---

## Project Structure
```bash
   /auto-trailer-viewer
    ├── automate.js        # Main automation script
    ├── package.json       # Project dependencies
    └── README.md          # Documentation
  ```
