# Contact Manager

![C#](https://img.shields.io/badge/C%23-239120?style=flat-square)
![.NET Framework 4.8](https://img.shields.io/badge/.NET%20Framework-4.8-512BD4?style=flat-square)
![WPF / MVVM](https://img.shields.io/badge/WPF-MVVM-5C2D91?style=flat-square)
![Material Design in XAML](https://img.shields.io/badge/UI-Material%20Design%20in%20XAML-1565C0?style=flat-square)
![Tests: 74 passing](https://img.shields.io/badge/MSTest-74%20passing-2E7D32?style=flat-square)

A WPF desktop app for managing contacts: a searchable list beside an add and edit form, with field validation and a local JSON file that is saved safely.

*Individual project. KAITECH BIM Application Development, WPF assignment A08.*

![Adding and updating a contact, deleting one after a confirmation, a validation message, Clear and a search](evidence/screenshots/contact-manager-demo.gif)

**[▶ Watch the 2-minute walkthrough on YouTube](https://youtu.be/Wd2A4E68C3Q)**: add, edit, the question before unsaved changes are lost, delete, validation, a duplicate email, search and a locked file.

**[Read the full case study](https://ahmed-abozaid-aec.github.io/contact-manager/)** on the portfolio website.

*Short version: [26-second demo clip](evidence/demo/contact-manager-demo.mp4).*

## The problem

The assignment: build a small desktop app that keeps a list of contacts, lets the user add, edit and delete them, checks the input, and keeps the data between sessions. The real goal was the structure: no logic in the window's code-behind, so the screen, the logic and the storage can each change on their own. I then took it further: data that a failed save cannot lose, search, a duplicate check and a real test project.

## What it does

- Shows the contacts in a read-only grid, with a live count under it.
- Searches all four fields as you type; a phone number is also found by its digits alone.
- Adds a contact from the form: name, email, phone and an optional address. Spaces around the values are removed.
- Fills the form with a **copy** of the selected row. The list changes only when Update is pressed.
- Asks first when the email or phone already belongs to another contact.
- Deletes the selected contact, after a question with the contact's name.
- Never drops changes in the form without a question: picking another row or closing the window asks first.
- Keys: Ctrl+F to search, Esc to clear the form, Delete to delete (it still asks first).
- Checks name, email and phone, and shows the reason under each field.
- Saves the whole list after every change, through a temporary file, and loads it on the next start.

![The Contact Manager window with six sample contacts](evidence/screenshots/contact-manager-window.png)

## Edit a copy, not the row

Selecting a row puts a copy of the contact in the form. Typing changes only the copy, so a half-finished edit never shows in the list. Update writes the copy back to the contact with the same ID, saves the file and clears the form.

![The phone is changed in the form while the list still shows the old number; after Update the list shows the new one](evidence/screenshots/contact-manager-edit-copy.png)

## Validation

| Field | Rule | Message on screen |
|---|---|---|
| Name | Required, at least 2 characters after trimming | Name is required · Name must be at least 2 characters |
| Email | Required, text@text.text with no spaces | Email is required · Email format is not valid |
| Phone | Required, an optional `+` at the start, then digits, `-` or spaces, with 7 to 15 digits | Phone is required · Use 7 to 15 digits (+, - and spaces are allowed) |
| Address | Optional, no rule | — |

The messages stay hidden on a fresh or cleared form. They appear as soon as the user types, or presses Add or Update. Add and Update check the whole form first and change nothing if a field is wrong.

![Left: Add on an empty form shows the three required messages. Right: a one-letter name, a bad email and a short phone show the three format messages](evidence/screenshots/contact-manager-validation.png)

## Questions before a change

Delete asks first, with the contact's name. Cancel keeps everything as it was.

![The question "Delete Tarek Mansour?" with Cancel and a red Delete contact button](evidence/screenshots/contact-manager-delete-question.png)

An email or phone that is already in the list also makes the app ask, because it may be the same person. Update asks only about a value that changed.

Picking another row while the form holds unsaved changes asks "Discard your changes?", and Cancel keeps the form and the row; closing the window asks too. Clear fields and Esc drop changes on purpose, without a question.

![Left: the question "Omar Nabil has the same email" with Cancel and Add anyway. Right: the red message "Not saved" while the file is locked](evidence/screenshots/contact-manager-duplicate-and-locked.png)

## Search

The box above the list filters as you type, and the count shows how many rows are visible. A row that the search hides is let go, so the form never edits something you cannot see. If that row holds unsaved changes, it stays in the list until they are saved or cleared.

![Search "cairo": three of six contacts shown](evidence/screenshots/contact-manager-search.png)

## Data and storage

The contacts are saved to `%LOCALAPPDATA%\ContactManager\contacts.json`, one file per Windows user, as an indented list. Each contact keeps a GUID, so Update finds the right record even after its name or email changes.

```json
[
  {
    "Id": "00000000-0000-4000-8000-000000000001",
    "Name": "Laila Hassan",
    "Email": "laila.hassan@example.com",
    "Phone": "0100 000 0011",
    "Address": "Nasr City, Cairo"
  }
]
```

- **The list changes only after the save worked.** Each save writes a temporary file and then replaces the old one, so a save stopped half-way leaves the old list as it was.
- **A locked or read-only file** gives "Not saved: the contacts file is in use or cannot be written. The list was not changed." The form keeps its text, and Add works again once the file is free.
- **A damaged file** opens as an empty list with a warning, and a copy of it is kept, so the next save loses nothing.
- **A file locked at start** opens an empty list and blocks saving, so contacts the user never saw are not overwritten.
- A file from the older version, kept beside the program, is copied to the new place once.

![The warning above the empty list: the damaged file was kept as contacts.damaged-20261214-224607.json](evidence/screenshots/contact-manager-damaged-file.png)

## Architecture (MVVM)

```mermaid
flowchart LR
    V["MainWindow.xaml<br/>search, DataGrid, form, buttons"] -- "bindings and commands" --> VM["MainViewModel<br/>list view, edit copy,<br/>questions, 6 commands"]
    VM -- "ContactRules" --> RU["checks, trimming,<br/>search, duplicates"]
    VM -- "IContactRepository" --> R["JsonContactRepository<br/>temp file, then replace"]
    R --> F[("contacts.json<br/>in LOCALAPPDATA")]
```

- **View.** The window's code-behind only builds the view model with its repository and sets the `DataContext`; its only other code puts the cursor in the search box for Ctrl+F and hands the closing of the window to the view model. Every button is bound to a command.
- **View model.** `MainViewModel` holds an `ObservableCollection<Contact>` with a filtered view for the grid, the selected contact, the separate edit copy, the field errors and the open question.
- **Rules.** `ContactRules` holds the checks, the trimming, the search match and the duplicate test, with no state, so they are easy to test.
- **Commands.** A `RelayCommand` with a `CanExecute` rule enables Update and Delete only while a row is selected.
- **Storage.** The view model knows only the `IContactRepository` interface. `JsonContactRepository` uses Newtonsoft.Json and reports a failed save with its own exception, which the view model turns into a message.
- **Look.** MaterialDesignThemes 4.9.0: light theme in blue and amber, outlined fields with floating hints, cards, its own app icon.

## How it is checked

- Builds with 0 warnings and 0 errors (.NET Framework 4.8, Debug).
- An MSTest project runs **74 test cases, all passing**:
  - the rules: every message and the edges (6 and 16 digits rejected, 7 and 15 accepted), trimming and search;
  - the view model with an in-memory store that can be told to fail: Add, the edit copy, Update, Delete with Cancel and confirm, duplicates, search, failed saves that leave the list and the form as they were, and the question before unsaved changes are lost;
  - the JSON store with real files in a new temporary folder per test: locked file, read-only file, a folder that cannot be made, damaged files, a half-written temporary file, and the older file copied once.
- A second script drives the real app with real key presses: the keys, the unsaved-changes question (another row, a search, closing the window) and the safety net for unexpected errors, **25 of 25 checks**.
- Every image above was captured from the running app, driven by UI Automation, with invented sample data in a temporary folder.

## Limits

- One user, one local file, no backup copy and no sync between computers.
- No sort setting, import or export. A confirmed Delete cannot be undone.
- The whole file is written on every change: fine for hundreds of contacts, not for very large lists.

---

[Ahmed Abozaid](https://github.com/ahmed-abozaid-aec) · BIM Developer · [Portfolio](https://ahmed-abozaid-aec.github.io/) · Project documentation only. Source code is not included.
