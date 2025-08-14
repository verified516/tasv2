# School Management System: A Beginner's Guide

Hello! Welcome to the School Management System project. This guide is here to help you understand what this project does and how you can start making changes to it, even if you're new to coding.

## What is this project?

This project is a web application designed to help schools manage their teachers' schedules. Its main job is to handle situations where a teacher is absent and a substitute needs to be found.

Here's what it does in a nutshell:
- **Tracks Teacher Schedules:** It knows which classes each teacher is supposed to teach and when.
- **Manages Absences:** When a teacher reports that they will be absent, the system records it.
- **Finds Substitute Teachers:** It automatically looks for another teacher who is free during the absent teacher's class time and assigns them as a substitute.
- **Provides Dashboards:** It has special pages for administrators (to manage everything) and for teachers (to see their own schedules and substitution assignments).
- **Handles Requests:** Teachers can even request to transfer a substitution assignment to another teacher.

Think of it as a smart assistant that helps the school's administration keep classes running smoothly, even when a teacher is unexpectedly away.

## How the Project is Organized

To make any changes, it helps to know where to find things. Here is a map of the most important files and folders:

- **`main.py` and `app.py`**: These are the main entry points of the application. They are responsible for starting up the web server and initializing the application. You usually don't need to edit these unless you are changing how the application starts.

- **`/templates`**: This folder is where all the HTML files live. HTML files define the structure and content of the web pages. If you want to change some text you see on a page, like a button label or a title, the file you need to edit is probably in here.

- **`/static`**: This folder contains assets that don't change, like CSS files for styling (`/static/css`) and JavaScript files for interactive features (`/static/js`). If you want to change the color of something, or the font size, you'll want to look in the CSS files.

- **`/routes`**: This folder contains the Python files that define the application's URLs. When you visit a page, like `/login` or `/dashboard`, the code in this folder decides what happens and which HTML template to show you.

- **`models.py`**: This file defines the structure of the data used in the application, like the `User` and `Teacher` information. It talks to the database. You would edit this only for advanced changes to the data structure.

- **`forms.py`**: This file contains the definitions for the forms you see on the website, like the login form or the absence reporting form. If you want to add or remove a field from a form, this is the place to look.

## How to Make Changes

Here are some common edits you might want to make:

### Changing Text on a Page

If you want to change the text on a button, a title, or a paragraph, you need to edit an HTML file.
1.  Go to the `/templates` folder.
2.  Look for the HTML file that corresponds to the page you want to change. For example, the login page's text is likely in a file inside `/templates/auth/login.html`.
3.  Open the file and find the text you want to change.
4.  Edit it and save the file.

### Changing Colors, Fonts, or Layout

If you want to change the look of the website, you need to edit a CSS file.
1.  Go to the `/static/css` folder.
2.  You will likely find a file named `styles.css` or something similar.
3.  Open this file to see the styling rules.
4.  You can change colors, fonts, spacing, and more by editing this file.

### Changing a Form

If you want to add, remove, or change a field in a form (like the "Add Teacher" form):
1.  Open the `forms.py` file.
2.  Find the Python class that defines the form you want to change.
3.  You can add or remove form fields here.
4.  You will also need to update the corresponding HTML file in the `/templates` folder to show the new field on the page.

### Changing the Core Logic (Advanced)

This is for more advanced changes, like changing how substitute teachers are assigned.
1.  The logic for what happens when you visit a URL is in the `/routes` folder. For example, the logic for the admin dashboard is in `routes/admin_routes.py`.
2.  The core data structures are in `models.py`.
3.  The substitution assignment algorithm is likely in `utils.py` or within one of the route files.

**Important**: Before making advanced changes, it's a good idea to have a basic understanding of Python and Flask. The `README.md` file has more technical details that can help you.

## How to Run the Application

To see your changes live, you need to run the application.

1.  **Open a terminal or command line.**
2.  **Make sure you are in the project's main directory.**
3.  **Run the following command:**
    ```bash
    python main.py
    ```
4.  **Open your web browser** and go to the address that is shown in the terminal (usually `http://0.0.0.0:5000` or `http://127.0.0.1:5000`).

This will start the application in "development mode," which means it will automatically reload whenever you save a file. This is very helpful for seeing your changes right away.