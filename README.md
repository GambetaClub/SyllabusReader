<p align="center"><img src=".github/icon.svg" width="96" height="96" alt="SyllabusReader icon"></p>

<div align="center">

# Syllabus Reader

Turn the due dates in a course syllabus into a calendar you can edit and export.

[How it works](#how-it-works) · [Features](#features) · [Install](#install-from-source) · [Our goal](#our-goal)

</div>

## How it works

1. Upload a `.docx` syllabus that has a table of dates and assignments.
2. Review the assignments on the calendar.
3. Download them as `.csv` or `.ics`.

## Features

- Reads the schedule table out of a Word document.
- Add, change and delete assignments on the calendar.
- Export to CSV, or to ICS for calendar apps.
- The uploaded document is deleted after it is read.

## Install from source

You need Python 3 and pip.

```bash
git clone https://github.com/GambetaClub/SyllabusReader.git
cd SyllabusReader
pip3 install -r requirements.txt
cd web_app
export SECRET_KEY=any-local-value
python3 manage.py runserver
```

Open the link printed in the terminal (Control-click on Windows, Command-click on Mac). The pinned versions date from 2021, so an older Python 3 (3.9) is the safest choice.

## Our goal
Our goal is to create an easy way for students to add due dates from the syllabi to their calendars. This would be done by simply adding their syllabus to our program. We would then present the due dates to the student on a calendar and allow them to drag and drop different assignments to allow them to have more freedom and fix any mistakes the program could have. We would also allow for the option of manually adding assignments onto the calendar that the program possibly missed, or something the student would like to add, as well as allowing for the deletion of assignments. In order to achieve accuracy with many different types and styles of syllabi, we will have the user select a certain syllabus format that their syllabus is using. Our plan is to make the calendar our starting interface and from there the user could add an entire syllabus or single assignment. We plan on supporting a PDF file type at the start and adding more file types later if we have time.
