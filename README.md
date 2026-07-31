# Beneficiary Duplicate Detection Recruitment Exercise

This package contains a fully bogus beneficiary duplicate detection exercise for data analytics intern recruitment.

The dataset is synthetic and anonymous. It does **not** contain real beneficiary information.

## Candidate submission requirement

Please submit exactly **two deliverables**:

1. **One completed Jupyter notebook**
   - Use `candidate_beneficiary_duplicate_detection_exercise.ipynb`.
   - Complete the code, summaries, and written explanations inside the notebook.

2. **One dashboard**
   - For the dashboard deliverable, please submit **a PDF export or screenshot** of your Tableau dashboard.
   - If available, you may also include a Tableau Public link or Tableau workbook file as supporting material. However, the PDF or screenshot must clearly show the final dashboard layout and key findings. 


## Candidate files

- `candidate_beneficiary_duplicate_detection_exercise.ipynb`  
  Main exercise notebook. This contains instructions, TODO cells, and light hints only.

- `bogus_beneficiary_records_10000.csv`  
  Fully synthetic beneficiary dataset with 10,000 rows.

- `README.md`  
  This file. It contains the exercise overview, package requirements, submission requirement, field explanations, and Tableau guidance.



## Required software and Python packages

Please use Python and the following packages.

| Tool / package | Required version |
|---|---|
| Python | 3.10 or newer |
| Jupyter Notebook or JupyterLab | Notebook 7.x or JupyterLab 4.x recommended |
| pandas | 2.2.x |
| numpy | 1.26.x or newer |
| matplotlib | 3.8.x or newer; optional for Python charts |
| re | built-in Python package |
| pathlib | built-in Python package |

Recommended installation command:

```bash
python -m pip install "pandas>=2.2,<2.3" "numpy>=1.26" "matplotlib>=3.8" notebook
```

Tableau is only needed for the dashboard. You can use Tableau Public or Tableau Desktop Public Edition without an organizational Tableau license.


## Objective

Find records that may refer to the same beneficiary more than once.

A potential duplicate is **not automatically fraud**. It is a record or group of records that should be reviewed manually.

## Simplified exercise boundary

This exercise is designed to be completed within one working day.

Use only **three** duplicate rules:

1. Rule 1: Strong biographic match plus phone
2. Rule 2: Biographic match in same location
3. Rule 3: Biographic match plus document number

Do **not** create any additional field for duplicate groups. Use `DUPLICATE_GROUP_KEY` as the only grouping field.

## Key terms

### Duplicate candidate

A record that may refer to the same person as another record.

### Duplicate group

A set of two or more records that match under the same duplicate rule.

### Duplicate group key

A combined value made from the fields used in one duplicate rule.

For example, if a rule uses cleaned first name, cleaned last name, date of birth, location, and phone number, then the duplicate group key may look like this:

`anna|moyo|1985-04-10|LOC-001|771234567`

If two or more records have the same duplicate group key, they belong to the same duplicate group.

The candidate notebook provides a hint only for creating the duplicate group key. The rest of the function should be completed by the candidate.

### Records in duplicate group

The number of records inside a duplicate group.

## What does "last 6 digits of document number" mean?

Some document numbers may look different even when they may refer to the same document.

For example:

| Original document number | Digits after removing letters and symbols | Last 6 digits of document number |
|---|---|---|
| ZWE-NID-123456 | 123456 | 123456 |
| ID-123456 | 123456 | 123456 |
| OLDID/99123456 | 99123456 | 123456 |

In this exercise, remove letters, dashes, spaces, slashes, and other symbols from the document number. Then keep only the final 6 digits.

Do **not** use the last 6 digits of document number by itself. It should only be used together with other information, such as name and date of birth.

## Data fields

| Column | Plain-English description |
|---|---|
| `COUNTRY_ISO_CODE3` | Synthetic country code used for the exercise. |
| `PERSON_ID` | Fake unique ID for each beneficiary record. |
| `HOUSEHOLD_ID` | Fake household ID. Potential duplicate people may have different household IDs. |
| `LOCATION_ADMIN1` | Synthetic province or region name. |
| `LOCATION_ADMIN2` | Synthetic district name. |
| `LOCATION_WARD` | Synthetic ward name. |
| `LOCATION_ID` | Synthetic location code. Used in duplicate rules. |
| `PERSON_STATUS` | Record status. Candidates should focus on ACTIVE records. |
| `PERSON_HOUSEHOLD_ROLE` | Household role, such as HEAD or NON_HEAD. Not required for duplicate matching, but can be useful for review. |
| `PERSON_FIRST_NAME` | Fake first name. May include missing values or dummy values. |
| `PERSON_MIDDLE_NAME` | Fake middle name or blank value. |
| `PERSON_LAST_NAME` | Fake last name. May include missing values or data quality issues. |
| `PERSON_GENDER` | Fake gender value. Some records intentionally contain Not Defined. |
| `PERSON_DOB` | Fake date of birth. Some records intentionally contain missing values. |
| `PERSON_DOCUMENT_TYPE` | Fake document type. |
| `PERSON_DOCUMENT_NUMBER` | Fake document number. Candidates may extract the last 6 digits after removing letters and symbols. |
| `PERSON_MOBILE_PHONE` | Fake mobile phone number with inconsistent formatting. |
| `PERSON_PHONE_NUMBER` | Fake secondary phone number with inconsistent formatting. |
| `HOUSEHOLD_REGISTRATION_DATE` | Fake household registration date. Not required for the main duplicate rules. |
| `PERSON_REGISTRATION_DATE` | Fake person registration date. Not required for the main duplicate rules. |

## How to create a Tableau dashboard without an organizational Tableau license

Candidates do **not** need an organizational Tableau license to complete this exercise.

Because the dataset is fully bogus, candidates may use:

- Tableau Public
- Tableau Desktop Public Edition

For the dashboard deliverable, please submit **a PDF export or screenshot** of your Tableau dashboard.
If available, you may also include a Tableau Public link or Tableau workbook file as supporting material. However, the PDF or screenshot must clearly show the final dashboard layout and key findings. 

Important: do **not** upload real, confidential, sensitive, or internal data to Tableau Public. This exercise dataset is safe to use only because it is fully bogus.

## Tableau dashboard requirements
The purpose of this exercise is to demonstrate your ability to communicate analytical findings effectively.

Create a Tableau dashboard that would help an auditor review potential duplicate beneficiary records and identify areas that may require further investigation.

We encourage you to organize and present the information in the way you believe best supports an auditor’s review.

Your dashboard should include at least:

* Summary metrics that provide an overview of the analysis (e.g. total records analysed, duplicate candidate records, duplicate groups, or other relevant metrics).
* A summary of duplicate groups by duplicate detection rule.
* A summary of duplicate groups by location.
* A summary of data quality issues identified in the dataset.
* A detailed table that allows the reviewer to examine duplicate candidate records.
* Appropriate filters that allow users to explore the results.

Include any additional analyses or visualizations that you believe would be useful for an auditor.

**Deliverable**

Please submit your dashboard as:

* Required: PDF export or screenshot of the completed dashboard.
* Optional: Tableau Public link or Tableau workbook (.twb or .twbx).

You are free to choose the layout, colours, chart types and overall design.


## What the hiring team will evaluate

The hiring team will evaluate whether the candidate:

1. cleaned names, phones, dates, gender, and document numbers appropriately;
2. created clear and explainable duplicate rules;
3. correctly created duplicate group keys and records-in-group counts;
4. produced useful summaries for dashboarding;
5. submitted one completed Jupyter notebook and one dashboard.
