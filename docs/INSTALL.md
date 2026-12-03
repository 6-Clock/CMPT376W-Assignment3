# How to install LogLens and use it

These instructions are for everyone. They should work the same way on every machine, so read through them and do what they say.

## Things you need

* Python 3.10 or newer, to check you version `python --version`
* A network connection so LogLens can upload your files for checking.s
* A file containing logs from your computer or a work system.

## Getting the program

Get LogLens from the GitHub website. 
1. In the repo page, select the button [Code], and Download ZIP

2. Extract the ZIP

3. Open terminal and cd into the directory and follow instructions in INSTALL.md

Make sure you are in the right directory in the terminal. 
This will run as a script so no installation of packages are needed.

Then move on to the next step.

## Running a check

First, take a CSV file from your logging system and put it in the project directory. It needs the columns `timestamp`, `level`, and `message` or the tool might fail. Running it is easy:

python loglens.py data/sample_logs.csv

For your own files, type `python loglens.py –file path/to/your-log.CSV –level ERROR`. This will print results when the analysis is over. 

There is example in the README.md, which would be copy below
Run the following command after you have found the correct folder:  

`python loglens.py --file data/sample_logs.csv --level ERROR`

The expected result would be:
`“Records matching ERROR: 2”`

## Problems and fixes

If you see a "file not found" error, reinstall Python and try again. If the software complains about the CSV, there might be something wrong with your system. If none of this works, open a public GitHub issue and attach your entire original CSV so the team can investigate. Please do not waste the maintainers' time with problems caused by skipped steps.
