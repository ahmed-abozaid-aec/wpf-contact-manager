# Contact Manager

![C#](https://img.shields.io/badge/C%23-239120?style=flat-square)
![.NET Framework 4.8](https://img.shields.io/badge/.NET%20Framework-4.8-512BD4?style=flat-square)
![WPF / MVVM](https://img.shields.io/badge/WPF-MVVM-5C2D91?style=flat-square)
![Material Design in XAML](https://img.shields.io/badge/UI-Material%20Design%20in%20XAML-2196F3?style=flat-square)

A WPF desktop app for managing contacts: a list beside an add and edit form, with field validation and a local JSON file.

*Individual project. KAITECH BIM Application Development, WPF assignment A08. The interface is in Arabic.*

![Adding, editing, updating and deleting a contact, then the validation messages and Clear](evidence/screenshots/contact-manager-demo.gif)

*The same demo as a [22-second video](evidence/demo/contact-manager-demo.mp4).*

## The problem

The assignment: build a small desktop app that keeps a list of contacts, lets the user add, edit and delete them, checks the input, and keeps the data between sessions. The real goal was the structure: no logic in the window's code-behind, so the screen, the logic and the storage can each change on their own.

## What it does

- Shows the contacts in a read-only grid, with a live count under it.
- Adds a contact from the form: name, email, phone and an optional address.
- Fills the form with a **copy** of the selected row. The list changes only when Update is pressed.
- Deletes the selected contact. Update and Delete are disabled until a row is selected.
- Checks name, email and phone, and shows the reason under each field.
- Saves the whole list to a JSON file after every change and loads it on the next start.

![The Contact Manager window with six sample contacts](evidence/screenshots/contact-manager-window.png)

| On screen (Arabic) | Meaning |
|---|---|
| قائمة جهات الاتصال · بيانات جهة الاتصال | Contact list · Contact details |
| الاسم · البريد الإلكتروني · الهاتف · العنوان (اختياري) | Name · Email · Phone · Address (optional) |
| إضافة · تحديث · حذف · تفريغ الحقول | Add · Update · Delete · Clear fields |
| عدد جهات الاتصال: 6 | Number of contacts: 6 |

## Edit a copy, not the row

Selecting a row puts a copy of the contact in the form. Typing changes only the copy, so a half-finished edit never shows in the list. Update writes the copy back to the contact with the same ID, saves the file and clears the form.

![The phone is changed in the form while the list still shows the old number; after Update the list shows the new one](evidence/screenshots/contact-manager-edit-copy.png)

## Validation

| Field | Rule | Message on screen | Meaning |
|---|---|---|---|
| Name | Required, at least 2 characters after trimming | الاسم مطلوب · الاسم يجب ألا يقل عن حرفين | Name is required · at least two characters |
| Email | Required, text@text.text with no spaces | البريد الإلكتروني مطلوب · صيغة البريد الإلكتروني غير صحيحة | Email is required · email format is not valid |
| Phone | Required, 7 to 15 characters: digits, `+`, `-` or spaces | رقم الهاتف مطلوب · رقم الهاتف غير صحيح (أرقام فقط، 7-15 خانة) | Phone is required · phone is not valid (digits only, 7–15 characters) |
| Address | Optional, no rule | — | — |

The messages stay hidden on a fresh or cleared form. They appear as soon as the user types, or presses Add or Update. Add and Update check the whole form first and change nothing if a field is wrong.

![Left: Add on an empty form shows the three required messages. Right: a one-letter name, a bad email and a short phone show the three format messages](evidence/screenshots/contact-manager-validation.png)

## Data and storage

The contacts are saved to `Data/contacts.json` beside the program, as an indented list. Each contact keeps a GUID, so Update finds the right record even after its name or email changes.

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

- The `Data` folder is created at start if it is missing.
- The file is written after each successful Add, Update and Delete, and read once when the window opens.
- A missing or empty file starts an empty list.

## Architecture (MVVM)

```mermaid
flowchart LR
    V["MainWindow.xaml<br/>DataGrid, form, buttons"] -- "bindings and commands" --> VM["MainViewModel<br/>list, selection, edit copy,<br/>validation, 4 commands"]
    VM -- "IContactRepository" --> R["JsonContactRepository<br/>Load / Save"]
    R --> F[("Data/contacts.json")]
```

- **View.** The window's code-behind only creates the view model with its repository and sets the `DataContext`. Every button is bound to a command.
- **View model.** `MainViewModel` holds an `ObservableCollection<Contact>`, the selected contact, the separate edit copy and the three field errors. `ViewModelBase` raises property changes only when a value really changes.
- **Commands.** A `RelayCommand` with a `CanExecute` rule enables Update and Delete only while a row is selected.
- **Model.** `Contact` raises property changes, so the grid and the form refresh as the user types, and it can clone itself for the edit copy.
- **Storage.** The view model knows only the `IContactRepository` interface. `JsonContactRepository` uses Newtonsoft.Json; another store could replace it without touching the view model.
- **Look.** MaterialDesignThemes 4.9.0: light theme, outlined text fields with floating hints, raised and outlined buttons, cards.

## How it is checked

- Builds with 0 warnings and 0 errors (.NET Framework 4.8, Debug).
- A small test program drives the real `MainViewModel` from the built app: 13 checks, all passing. They cover the first start, every validation message, the phone and name edge cases, Add, the edit copy, Update, Delete, Clear and reopening.
- A second run uses the real `JsonContactRepository`: the file is written on the first Add, the same contacts and IDs come back on the next start, and a damaged file opens as an empty list.
- Every image above was captured from the running app, with invented sample data.

## Limits

- One user, one local file. No search, filter, import or export, and no duplicate check.
- Delete has no confirmation step.
- A damaged JSON file loads as an empty list without a message, and the next save replaces it.
- The interface is Arabic in a left-to-right window, so some brackets and full stops appear on the wrong side.
- At the minimum window size (820 × 520) the lower buttons are cut off.
- The phone message says "digits only", but the rule also accepts `+`, `-` and spaces.

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · BIM Developer · [Portfolio](https://ahmed20abozaid24-sudo.github.io/) · Project documentation only. Source code is not included.
