# Library Management System

A C++ console application for catalog searches, loans, returns and inventory administration. The Python tests drive the same menus through standard input.

## Build and run

From a disposable copy of the project directory, with GCC and Python 3 installed, run:

    g++ -std=c++11 main.cpp -o LMS
    python -m unittest automation_tests

Launch with ./LMS on Linux or .\LMS.exe in Windows PowerShell. The customer menu works without configuration. For the admin menu, use username ahmad and supply LMS_ADMIN_PASSWORD in the launching process. For example, in PowerShell 7:

    $env:LMS_ADMIN_PASSWORD = Read-Host 'Choose a demo password' -MaskInput
    try { .\LMS.exe } finally { Remove-Item Env:LMS_ADMIN_PASSWORD }

Missing or empty configuration disables admin access. This is a classroom demo. Console input is visible, and anyone with access to the data files can change them.

## Storage and testing

The program reads LMS.txt and RentBook.txt in its working directory. Back up both before a manual demo. Tests generate a temporary password and use separate temporary data files. CI runs the Python suite through pytest and generates an HTML report. The checked-in report represents a prior run.
