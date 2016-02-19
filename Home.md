Baruch Spreadsheet Converters
=============================

This repository contains scripts that convert data provided by the Baruch College data center 
into csv files that are used to generate charts in iDashboard's visualization software.

Before Running Scripts
-----------------------

Initial spreadsheets are necessary to run these scripts. Listed below are the formats for each
input spreadsheet.

1. Enrollment_status.py
The input spreadsheet requires the following headers:
  
This script generates a spreadsheet with the following columns:
  * Semester - The semester enrolled (Winter 2016, Spring 2016) (pivot)
  * School - The school attended (pivot)
  * Count - Head Count, FTE, Credit Hrs (pivot)
  * Major 
  * GRAD Continuing 
  * GRAD New Nondegree
  * GRAD Permit-in
  * GRAD Re-admits
  * GRAD New Graduates
