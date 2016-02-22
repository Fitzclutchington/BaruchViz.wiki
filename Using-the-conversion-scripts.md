Baruch Spreadsheet Converters
=============================

This repository contains scripts that convert data provided by the Baruch College data center 
into csv files that are used to generate charts in iDashboard's visualization software.

Before Running Scripts
-----------------------

###Necessary Packages

These scripts require the following dependencies:

  * numpy
  * pandas

### Input Requirements

Initial spreadsheets are necessary to run these scripts. Listed below are the formats for each
input spreadsheet.

#### `Enrollment_status.py`

This script requires a csv file with the name baruch_enrollment_status.csv and the following columns:
  * IRHeadcountSUM
  * IRFTESemesterTotalSUMSUM
  * IrCrdHrsSemTotalSUM
  * IRClassLevelDesc (grad or undergrad)
  * LINE (description of enrollment status eg. first time freshman)
  * IRTermEnrolledDate
  * SCHOOL
  * ACAD_PLAN (major)

Note that each row is an individual student.

This script generates 2 spreadsheets with the following columns:
  * for graduate students:
    * Semester - The semester enrolled (Winter 2016, Spring 2016) (pivot)
    * School - The school attended (pivot)
    * Count - Head Count, FTE, Credit Hrs (pivot)
    * Major 
    * GRAD Continuing 
    * GRAD New Nondegree
    * GRAD Permit-in
    * GRAD Re-admits
    * GRAD New Graduates

  * For undergraduate students:
    * Semester - The semester enrolled (Winter 2016, Spring 2016) (pivot)
    * School - The school attended (pivot)
    * Count - Head Count, FTE, Credit Hrs (pivot)
    * Major 
    * UG New Regular Transfers
    * UG Continuing Regular Degree
    * UG Regular Re-admits
    * UG Continuing SEEK/CD
    * UG Continuing Nondegree
    * UG Permit-in
    * GRAD New Graduate
    * UG SEEK/CD Re-admits
    * UG Senior Citizens

#### `school_csv_static.py`

This script calculates the enrollment differences between the current semester and the semester last year
and generates a spreadsheet that aggregates this data by major, school, and count type. The script is currently
static, meaning it only compares the current date to last years, rather than all dates in the registration period.

The input spread sheet needs to be named 'baruch_school_data.csv` and requires the following columns:

  * STRM (a code denoting the year registration)
  * MAJORSCHOOLS (school attended by student)
  * ACAD_CAREER (grad or undergrad)
  * UNT_BILLING (credit hours)
  * MAJOR1 (student's major)
  * FILEDATE (date the data was obtained)
  
The output is a csv file with the following columns:

  * Date
  * School
  * Count
  * Academic_Level
  * Major
  * 2014
  * 2015
  * Diffs