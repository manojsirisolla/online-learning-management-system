# Online Learning Management System

A simple front-end project for an Online Learning Management System (LMS). It demonstrates parts of the student examination and assignment workflow using HTML and JavaScript.

## Project Overview

The system is planned around three main areas:

- **Course Registration:** students can register for courses and access learning material.
- **Online Examination:** students can enter and submit answers for an exam.
- **Assignments and Performance:** students can select assignment files and check whether they meet the required file format and size.

This repository is a small learning prototype. The examination and assignment pages are currently implemented as browser-based demonstrations. Course registration, instructor tools, score management and other features are tracked as development issues.

## Current Features

### Online Examination (exam.html)
- Displays a sample examination question.
- Checks that an answer is entered before submission.
- Saves the answer in the browser's local storage.
- Restores the saved answer when the page is opened again.

### Assignment Upload (assignment.html)
- Lets a student select a file from their device.
- Accepts PDF files up to 5 MB.
- Displays a message when the selected file does not meet the requirements.

## Project Files

| File | Purpose |
| --- | --- |
| README.md | Project information and setup instructions |
| exam.html | Sample online examination page |
| assignment.html | Assignment PDF selection and validation page |

## Technologies Used

- HTML
- JavaScript
- Browser Local Storage API

No framework or package installation is required for the current demonstration.

## How to Run the Project

1. Clone the repository:

   ~~~bash
   git clone https://github.com/manojsirisolla/online-learning-management-system.git
   ~~~

2. Open the project folder:

   ~~~bash
   cd online-learning-management-system
   ~~~

3. Open exam.html or assignment.html in a web browser.

You can also download the repository as a ZIP file and open either HTML page directly.

## Basic Testing

### Test the examination page
1. Open exam.html.
2. Enter an answer in the text box.
3. Select **Submit exam**.
4. Refresh the page and check that the answer is restored.

### Test the assignment page
1. Open assignment.html.
2. Select a PDF file that is 5 MB or smaller.
3. Select **Check file** and confirm the acceptance message.
4. Try a non-PDF file or a file larger than 5 MB and confirm that the validation message is displayed.

## Development Workflow

The repository uses GitHub issues to record work and bugs. Work can be completed on a separate feature branch, committed, and submitted as a pull request for review before merging into main.

## Current Limitations

- This is a front-end prototype and does not use a backend server or database.
- Local storage keeps the sample exam answer in the current browser only. It is not secure storage for real examination responses.
- Assignment validation checks the selected file in the browser. It does not upload the file to a server.
- Authentication, instructor dashboards, course registration, question-bank management and final score storage are not implemented yet.

## Repository

[GitHub Repository](https://github.com/manojsirisolla/online-learning-management-system)
