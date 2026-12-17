# js-apps
Small js apps/tools

# ChronoDates

Static web application (HTML / JavaScript / Tailwind CSS) for managing dates and dynamic counters in **years, months, and days**, running entirely client-side without a backend server.

---

## 🚀 Open the application

* **Launch app:** [chrono-dates/index.html](chrono-dates/index.html)

## ✨ Features

* **Accurate dynamic counters:** Exact calendar calculation (years, months, days) for past (*elapsed*) and future (*upcoming*) dates, accounting for varying month lengths and leap years.
* **Customizable categories:** Create, edit, and delete your own date types (*Birthday*, *Relationship Start*, *Travel*, etc.) with custom icons and colors.
* **Bilingual (FR / EN):** Interface available in French and English with instant switching.
* **Light / dark theme:** Follows your system preference or manual toggle.
* **Resilient local storage:** Uses **IndexedDB** paired with `navigator.storage.persist()` (with automatic migration from legacy `localStorage` if existing data is found).
* **External backup:** Full **JSON** export and import to back up your data outside the browser or transfer it across devices.

# Randomizer

**Randomizer** is a lightweight, offline-ready single-page web application designed to help you make random decisions between everyday items (activities, meals, video games, and more) with **no backend required**.

All data is stored locally in your browser using **IndexedDB**.

---
## 🚀 Open the application

* **Launch app:** [randomizer/index.html](randomizer/index.html)

## ✨ Features

* **Smart Random Picker (No-Repeat Cycle)**

    * Requires selecting a **category** (and optionally a **subcategory**) before proposing an item.
    * Keeps track of already proposed items so none are repeated until every eligible item in the current selection has been proposed.
    * Automatically starts a new cycle once all items have been drawn, or lets you reset the cycle manually at any time.
    * Visual progress bar and rolling reveal animation.
    * Proposal history log with timestamps and an option to clear it.

* **Hierarchical Parent / Child Items**

    * Items can be flagged as **Parent** groups (e.g., *Jouer aux jeux vidéo*).
    * Parent items are **never proposed directly**; instead, the randomizer picks exclusively from their leaf children (e.g., *Jouer aux jeux vidéo > Subnautica*).

* **Full CRUD Management**

    * Create, edit, and delete **Categories**.
    * Create, edit, and delete **Subcategories** linked to a parent category.
    * Create, edit, and delete **Items** with search and filtering (by category, subcategory, and type).

* **Local Persistent Storage**

    * Powered by **IndexedDB** (`RandomizerDB`), so your data persists across browser sessions without any server or account.
    * Includes pre-loaded French sample data (*Activités*, *Repas*, etc.) on first launch.

* **Bilingual Interface (FR / EN)**

    * Instant UI language switcher between **French (`FR`)** and **English (`EN`)** with preference persistence.
    * Switching the language only translates the interface; your user data (categories, subcategories, and items) remains untouched.

* **JSON Import / Export**

    * Export your entire dataset (categories, subcategories, items, proposal history, and active cycles) to a `.json` backup file.
    * Import from a `.json` file with two modes: **Replace all data** or **Merge with existing data**.
