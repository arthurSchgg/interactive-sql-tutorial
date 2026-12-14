# SQL Command Explorer

An interactive web application for learning SQL command categories through explanations, command identification and quizzes.

## Overview

The project helps students distinguish SQL commands used to define database structures, manipulate data, manage permissions and control transactions.

## Features

- Interactive explanations and command examples.
- SQL command classification with immediate feedback.
- Five-question quiz with scoring and retry support.
- Responsive dark interface and audio feedback.

## Technology stack

| Technology | Purpose |
| --- | --- |
| HTML5 | Page structure |
| Tailwind CSS | Styling |
| Vanilla JavaScript | Application logic |
| Tone.js | Audio feedback |
| Inter | Typography |

## Architecture

```mermaid
flowchart LR
    U[User] --> UI[Browser interface]
    UI --> L[Learning module]
    UI --> C[Command classifier]
    UI --> Q[Quiz]
    Q --> A[Audio feedback]
```

## SQL categories

| Category | Meaning | Examples |
| --- | --- | --- |
| DDL | Data Definition Language | CREATE, ALTER, DROP |
| DML | Data Manipulation Language | INSERT, UPDATE, DELETE |
| DCL | Data Control Language | GRANT, REVOKE |
| TCL | Transaction Control Language | COMMIT, ROLLBACK |

SELECT is commonly classified separately as DQL, although some teaching materials include it under DML.

## Getting started

```bash
git clone https://github.com/arthurSchgg/interactive-sql-tutorial.git
cd interactive-sql-tutorial
```

Open the HTML entry point in a browser. Internet access may be required for externally hosted assets.

## Author

[Arthur Miguel Schlichting](https://github.com/arthurSchgg)
