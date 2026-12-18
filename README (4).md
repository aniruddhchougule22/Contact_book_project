# Contact Book Management System

**Author:** Aniruddh Chougule

A simple **Python-based Contact Book Management System** developed in a Jupyter Notebook. The project allows users to add new contacts and view saved contact details. Contact information is stored locally in a JSON-formatted text file, so the data remains available when the notebook is run again.

## Project Overview

The application uses a menu-driven interface. Users can choose an action from the menu, enter contact information, and view the contacts saved in the application.

Each contact contains:

- **Name**
- **Contact Number**
- **Email ID**

## Features

- **Create Contact:** Accepts a name, phone number, and email address, then saves the contact.
- **View Contacts:** Displays all saved contacts with their contact number, name, and email address.
- **Persistent Storage:** Stores contact records in `contact_info.txt` using JSON format.
- **Menu-driven Interface:** Provides options to create, view, update, delete, and exit.

> **Current implementation note:** The notebook currently implements **Create Contact**, **View Contact**, and **Exit**. The **Update Contact** and **Delete Contact** menu options are displayed, but their functions have not yet been implemented.

## Technologies Used

- **Python** – application logic and functions
- **Jupyter Notebook** – development and execution environment
- **JSON** – storing and retrieving contact records
- **OS module** – checking whether the contact data file exists

## Project Files

```text
Contact-Book-Project/
│
├── contact_book_project.ipynb   # Main Python notebook
├── contact_info.txt             # Contact data file (created when a contact is saved)
└── README.md                    # Project documentation
```

The notebook uses Python's built-in `json` and `os` modules. No additional package installation is required for the current implementation.

## How to Run

1. Install Python and Jupyter Notebook, or use an environment such as Anaconda.
2. Open `contact_book_project.ipynb` in Jupyter Notebook.
3. Run the notebook cells from top to bottom.
4. Execute the menu cell to start the Contact Book application.
5. Enter a menu option when prompted.

## Menu Options

| Option | Action | Current Status |
|---|---|---|
| 1 | Create Contact | Implemented |
| 2 | View Contact | Implemented |
| 3 | Update Contact | Not implemented yet |
| 4 | Delete Contact | Not implemented yet |
| 5 | Exit | Implemented |

## Data Storage

The application stores contacts in a file named `contact_info.txt` in the notebook's working directory. Although the file extension is `.txt`, its contents are written in JSON format.

A saved contact has this structure:

```json
{
    "Names:": "Rahul",
    "Contact_Num:": "9876543210",
    "Mail_ID:": "rahul@example.com"
}
```

The `load_contacts()` function reads the saved JSON data. The `save_contacts()` function writes the contact list back to the file. If the file does not exist yet, `load_contacts()` returns an empty list.

## Possible Future Improvements

- Implement update and delete contact functionality.
- Add input validation for phone numbers and email addresses.
- Handle invalid or damaged JSON data with clear error messages.
- Add a search contact feature.
- Prevent duplicate contacts.

## Learning Outcomes

This project demonstrates the use of Python functions, lists, dictionaries, loops, conditional statements, user input, file handling, and JSON data storage in a practical application.
