# Contact Book

A command-line contact manager built in Python as my Week 2 completion project for the [Python 30 Day Challenge](https://github.com/KanchanNeupane/Python-30-day-challenge).
The program allows users to manage their contacts directly from the terminal. It validates names, email addresses and phone numbers using regular expressions (regex), and stores contact information in a CSV file so the data remains available between runs.

## How it works

The program provides a simple menu-driven interface where you can:

- **Add Contact:** Enter a name, email address and phone number. The program validates the inputs before saving.
- **List Contacts:** Display all saved contacts.
- **Search Contact:** Find a contact using their name.
- **Delete Contact:** Remove an existing contact from the contact book.

All contact information is stored in a CSV file, making it easy to save and manage data without needing a database.

## Requirements

- Python 3
- No external packages required (uses Python's built-in modules).

## How to run

```bash
python contact_book.py
```

## What I used

- `csv` module to store and retrieve contact information.
- `re` module and regular expressions to validate names, emails and phone numbers.
- `while` loop to keep the menu running until the user chooses to exit.
- `if` / `elif` / `else` for handling menu choices.
- Functions to organize operations like adding, listing, searching and deleting contacts.
- File handling to read and write contact data.
- Exception handling to manage invalid inputs and file-related errors.
- `if __name__ == "__main__"` to execute the program directly.

## What I learned
- Working with CSV files for persistent data storage.
- Using regex for input validation.
- Breaking a program into smaller, reusable functions.
- Handling user input and invalid data.
- Implementing basic CRUD operations (Create, Read, Update and Delete concepts).
