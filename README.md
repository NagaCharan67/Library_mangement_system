Library Management System

An automated system to manage a public library. Admin panel for librarians to control and manage the system easily through an interactive interface.
Developed & Maintained by NagaCharan Tanguturu

Development

Contribute

Setup

Features

Screenshots

Development

The backend of the system is developed on Laravel 4.2 PHP MVC Framework
 and requires PHP 5.6 with the appropriate MCrypt extension.
The front end is built on Edmin Responsive Bootstrap Admin Template
 (Demo
) which is built on Bootstrap v2.2.2
 using jQuery
 and Underscore-Dot-JS

Contribute

For reporting a bug about an incorrect file not being processed, open a new issue.

PRs are always welcome to improve the existing system.

Setup
Prerequisite: Install MySQL (for Linux)

...

(setup instructions unchanged)

Features

Librarians can be given their authorized login ID and password without which the system cannot be accessed.

Students can only access limited features, i.e., public access level features which include searching a book and student registration form.

After logging in librarians can search for a specific book, book issue, or student from the home panel.

Librarians need to make an entry for new books. To automate the process they simply need to enter the number of issues, then the Issue ID for each book issue is generated automatically.

Another responsibility of a librarian is to approve students in situations where approval is needed, i.e. where documents are to be verified or some manual work. Librarians have a panel to simply approve / reject students and to view all approved students. The librarian ID is stored alongside each approved/rejected student to keep track.

The most important function of any library is to issue and return books. This system includes a panel to view all outstanding logs and a super simple panel to issue and return books for all librarians.
