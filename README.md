# Contact Manager

**C# and WPF · MVVM and RelayCommand · Repository abstraction**

## Overview

A WPF contact-management application demonstrating MVVM, local JSON persistence and a Material Design interface.

Individual KAITECH WPF assignment targeting .NET Framework 4.8.

## What It Does

- Lists contacts and displays the current count.
- Adds, updates and deletes records with name, email, phone and optional address.
- Edits a copy of the selected contact so typing does not change the saved record before Update.
- Provides field-level validation feedback and a Clear command.
- Loads local JSON on startup and saves after successful data mutations.

## How It Works

1. Select an existing contact or enter a new contact in the form.
2. Review field-validation feedback.
3. Add, update or delete the record; the repository saves the updated contact list.

## Technical Highlights

- C# and WPF
- MVVM and RelayCommand
- Repository abstraction
- JSON persistence
- Material Design in XAML

## Scope and Limitations

- The reviewed UI includes Arabic labels and validation messages.
- Storage rewrites one local JSON file without multiuser concurrency or an implemented backup mechanism.
- There is no authentication, cloud synchronization, search/filter or export interface; file-access/save failures can propagate.

**Model or data impact:** Updates contact records in memory and persists the list locally.

## Validation and Evidence

This page describes the reviewed implementation. Visual evidence is planned: screenshots and, where interaction benefits from it, a short demonstration will be added after capture and review.

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
