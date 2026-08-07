# PrepTrack — Placement Preparation Performance Analyzer

> **A Python-based application that analyzes student placement preparation and evaluates readiness for mock interviews.**

---

## 1. Project Overview

**PrepTrack** collects student details, attendance, project and profile status, and seven days of practice scores. It validates the inputs and analyzes performance using average score, highest and lowest scores, passed and failed days, and score classifications. Based on multiple eligibility conditions, it provides a final placement-readiness status, primary blocker, and recommended next action.

---

## 2. Features Implemented

* Student profile input and validation
* Attendance validation between 0–100%
* Project completion and profile verification
* Seven-day practice score processing
* Absent-day tracking
* Score classification:

  * **75–100:** Strong
  * **60–74:** Satisfactory
  * **40–59:** Needs Improvement
  * **0–39:** Critical
* Passed and failed practice counting
* Highest and lowest score detection
* Critical-score detection
* Average score calculation
* Placement-readiness evaluation
* Final status, blocker, and next-action report

---

## 3. Python Concepts Used

* Variables and data types
* `input()` and `print()`
* `if`, `elif`, `else`
* `for` and `while` loops
* Boolean values
* Arithmetic and comparison operators
* Logical operators
* f-strings
* Counters and flags
* Input validation

---

## 4. How to Run

Make sure Python is installed.

```bash
python main.py
```

Or:

```bash
python3 main.py
```

---

## 5. Test-Result Summary

The application was tested for:

* Valid and invalid student inputs
* Attendance boundaries
* Yes/No validation
* Valid and invalid practice scores
* Absent days
* Score classification
* Passed/failed counting
* Highest/lowest score detection
* Critical-score detection
* Average calculation
* Placement eligibility

**Overall Result: ✅ Major test scenarios passed successfully.**

---

## 6. Individual Contribution

**Name:** G R Mythri

**Repository URL:** https://github.com/MythriReddy-123/preptrack-mythri.git

**My Main Contribution:**
Implemented and tested student input validation, seven-day practice processing, score analysis, and placement-readiness evaluation.

**Features I Implemented:**

* Input validation
* Seven-day practice processing
* Score classification
* Performance analysis
* Placement-readiness logic
* Final report generation

**Python Concepts I Used:**
Loops, conditions, variables, Boolean values, operators, counters, flags, and input validation.

**Most Difficult Logic:**
Handling seven days of practice data while tracking scores, absent days, passed/failed days, critical scores, and overall performance.

**Problem I Faced:**
Managing multiple conditions and counters without affecting the accuracy of the final result.

**How I Solved It:**
Separated each requirement using dedicated variables, counters, flags, validation loops, and conditional logic.


→ Improve → Get Placement Ready**
