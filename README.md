# Mailbox Processing System

A functional mailbox management system implemented in **Racket (Scheme)**, developed as part of the COMP1811 coursework. The program simulates core email operations through a REPL-based command-line interface.

## Overview

This project models an Outlook-style mailbox using purely functional programming principles in Scheme. Emails are represented as structured lists and all operations are implemented as pure functions — no mutation, no side effects.

## Features

| Feature | Description |
|--------|-------------|
| `get-email` | Retrieve an email by ID |
| `del-email` | Delete an email from the mailbox |
| `filter-frm` | Filter emails by sender address |
| `sort-by-frm` | Sort mailbox alphabetically by sender |
| `sort-by-to` | Sort mailbox by recipient in descending order |
| `find-by-date` | Find emails sent on a specific date |
| `mark` | Mark an email as flagged or read |
| `mv-email` | Move an email to a different folder/tag |
| `encrypt` | Encrypt an email body message |
| `add-stats` | Insert statistical metadata into an email body |
| `add-email` | Add a new email to the mailbox |

## Data Model

Each email is stored as a list with the following fields:

```
(ID  From  To  Date  Subject  Tag  Body  Flag  Read)
```

Tags represent Outlook-style mail folders (e.g. `tag0` = inbox, `tag1` = bin, `tag2` = private, etc.)

## Getting Started

### Prerequisites

- [Racket](https://racket-lang.org/) (v8.0 or later recommended)

### Running the Program

1. Open the `.rkt` file in DrRacket **or** run via terminal:

```bash
racket "OutlookSim-SchemeCWCodeTemplate NEW.rkt"
```

2. Function calls are pre-written at the bottom of the file — simply run the file to see the output of each operation.

## Tech Stack

- **Language:** Racket / Scheme
- **Paradigm:** Functional Programming
- **Interface:** REPL / Script-based

## Academic Context

Developed for **COMP1811** at the University of Greenwich. This project demonstrates recursive list processing, higher-order functions, and functional data manipulation in Scheme.
