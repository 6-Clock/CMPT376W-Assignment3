# LogLens - find all your log problems fast

LogLens is a really simple program that tells you what's happening in your logs. It is useful for developers, IT staff, customers, and anybody who has a computer. You don't really need to know anything about log files to get started. It finds problems in your files, so you can use it to make decisions about your system. Your data is always 100% secure.

LogLens is a command line Python script that counts the records in a CSV log file. It run entirely on your computer, in others word locally and it never edit files. 

# Who this is for?

LogLens is for computing students and new technical interns who understand CSV files and have experience using a terminal. You do not need aby prior experience with LogLens or this repository. This README and the installation/setup guide INSTALL.md have notes exaplaining everything to get started.

## Requirements and things

You need Python. Most computers already have it, and Python 3.10 or newer should be good enough. It works on Windows, Mac, and Linux. Other than that, there is not much to know.

You can check what python version you have with:
`python --version`

## Get started

First, get the project files from GitHub. see docs/INSTALL.md. Here we have instruction of the process to get the program.
This will run as a script so no installation of packages are needed.

## Using the program

Run the following command after you have found the correct folder:  

`python loglens.py --file data/sample_logs.csv --level ERROR`

The expected result would be:
`“Records matching ERROR: 2”`

The software scans your log, fixes mistakes, and shows you what went wrong. You will see a number once it is finished. You can also run it on real production files without worrying about any side effects.

## Input format

The input should be a CSV file. Log files tend to have fields describing the time and what happened, but LogLens will require your CSV file to include column header named exactly as follows  `timestamp`, `level`, and `message` (case-sensitive)

## Getting Help

`/docs/INSTALL.MD` will have more information on the installation

For more details 
`python loglens.py --help`

If the steps above do not solve your problem, open an issue in this repository. Include the command you ran, the full error message, and your Python version. If the problem involves a specific CSV file, attach only a small sanitized example with a few rows and any private details removed. Never post private or sensitive log data publicly.