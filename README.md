# Python Contact Book

## Overview

The Python Contact Book is a command-line application for managing contacts in a local JSON file. It uses the Python standard library and does not require a database or an account.

## Problem Statement

An unstructured list of contacts is easy to start but harder to search and keep up to date. This project puts names and contact details into consistent records and makes it easy to find or change an entry from the terminal.

**Key Features**

- Add, update, list, and delete contacts.
- Search by partial name without matching case.
- Mark or unmark favorites, which appear with a ★ in listings.
- Validate required fields one at a time, so a bad value does not require re-entering the whole contact.
- Save changes automatically and load saved contacts when the app starts.

## Getting Started

With Python 3.10 or later installed, run:

```bash
git clone https://github.com/Hash-Noone/python-contact-book.git
cd python-contact-book
python3 main.py
```

Choose **1. Add Contact** and enter a name, phone number, and email address. Address, birthday, and notes are optional. Choose **3. View Contacts** to list your contacts or **4. Search Contacts** to look up a name. Update, favorite, and delete actions use the displayed contact number; leave it blank to cancel. During an update, blank field answers keep the current values. Choose **7. Save and Exit** to close the app.

## Architecture & Design Decisions

- `main.py` handles the menu and prompts. `contact.py` defines the contact model and reusable validators.
- `contact_manager.py` implements in-memory updates and search without prompting for input.
- `storage.py` loads and saves `contacts.json` next to the program files, even when launched from another directory. Saves replace the file atomically. Invalid contact records are skipped with a warning so other records can still load. Git ignores the local data file.

**Validation Rules**

| Field | Rule |
| --- | --- |
| Name | At least two characters after trimming whitespace. |
| Phone | 8 to 15 digits, starting with a digit or `+` followed by a digit. Spaces, parentheses, and hyphens are allowed after the first digit; opening and closing parentheses must occur in equal numbers. |
| Email | A local part and domain such as `alice@example.com`; up to 64 characters in the local part and 254 overall. |
| Address, birthday, notes | Optional free text. |

## Current Status

The contact menu, field validation, and local storage are implemented. The pytest suite covers validation and JSON storage using temporary files. GitHub Actions runs it on pushes and pull requests.

From the repository root, install the development dependency and run the suite:

```bash
python3 -m pip install -r requirements-dev.txt
python3 -m pytest -q -rx
```

The `-rx` flag shows the reasons for known issues marked as expected failures.

## Future Improvements

- Sort contacts alphabetically.
- Filter the list to show favorites only.
- Validate birthday formats.
- Detect duplicate contacts.

## Why This Project Exists

This project demonstrates how to combine object-oriented Python, reusable validation, and local persistence in a small application without coupling those pieces to the terminal menu.

## Author

[Hash Noone](https://github.com/Hash-Noone)
