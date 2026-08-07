# PrepTrack — Placement Preparation Performance Analyzer

> **My first GitHub repository featuring PrepTrack, a Python-based application that analyzes placement preparation and evaluates student readiness for mock interviews.**

---

## Project Overview

PrepTrack collects student details, attendance, project/profile status, and seven-day practice scores. It validates inputs, analyzes performance, and evaluates placement readiness using multiple eligibility conditions. The application generates a final status, primary blocker, and recommended next action.

---

## Features Implemented

* Student profile input and validation
* Attendance validation: `0–100%`
* Project completion and profile verification
* Seven-day practice processing
* Absent-day tracking
* Score classification
* Passed and failed practice counting
* Highest and lowest score detection
* Critical-score detection
* Average score calculation
* Placement-readiness evaluation
* Final status, blocker, and next-action report

### Score Classification

|  Score | Category          |
| -----: | ----------------- |
| 75–100 | Strong            |
|  60–74 | Satisfactory      |
|  40–59 | Needs Improvement |
|   0–39 | Critical          |

---

## Python Concepts Used

* Variables and data types
* `input()` and `print()`
* `if`, `elif`, `else`
* `for` and `while` loops
* Boolean values
* Arithmetic, comparison, and logical operators
* f-strings
* Counters and flags
* Input validation

---

## How to Run

```bash
python main.py
```

Or:

```bash
python3 main.py
```

---

## Test-Result Summary

The application was tested for input validation, score processing, absent days, performance calculations, eligibility conditions, and final-status priority.

**Overall Result: ✅ Mandatory test scenarios verified successfully.**

---

## Individual Contribution

**Name:** G R Mythri

**Repository URL:** https://github.com/MythriReddy-123/preptrack-mythri

**My Main Contribution:**
Implemented and tested input validation, seven-day practice processing, score analysis, eligibility evaluation, and final report generation.

**Features I Implemented:**

* Input validation
* Practice score processing
* Score classification
* Performance analysis
* Placement-readiness logic
* Final report

**Python Concepts Used:**
Loops, conditions, variables, Boolean values, operators, counters, flags, and input validation.

**Most Difficult Logic:**
Managing multiple practice scores, counters, critical scores, and final-status conditions.

**Problem Faced:**
Handling multiple eligibility conditions while maintaining the correct final-status priority.

**How I Solved It:**
Used separate counters, flags, validation loops, and ordered conditional statements.

---

## Code Review Completed

| Reviewed Member | Repository Link   | What Was Done Well                                    | Issue Identified                                                  | Suggested Improvement                              |
| --------------- | ----------------- | ----------------------------------------------------- | ----------------------------------------------------------------- | -------------------------------------------------- |
| Ranadeep        | https://github.com/ranadeep04/preptrack-Ranadeep | Score-validation loop correctly handles invalid input | Boundary conditions and final-status priority needed verification | Test boundary scores and verify condition priority |

### Review Performed

* Run the program
* Tested multiple scenarios
* Checked input-validation loops
* Checked absent-day handling
* Verified average calculation
* Checked highest and lowest score logic
* Reviewed final-status priority

---

## Feedback Received

**Reviewed By:** Ranadeep

**Feedback Received:**
Suggested checking boundary conditions and validating the final-status priority order.

**Was the Feedback Valid?**
Yes.

**Change Made:**
Verified boundary values `0, 39, 40, 59, 60, 74, 75, 100` and corrected the graduation-year eligibility condition.

**Commit Message Used:**

```text
Fix graduation year eligibility and verify boundary test cases
```

---

## Improvement Made After Review

* Verified all score boundary conditions
* Corrected graduation-year eligibility logic
* Verified final-status priority
* Tested invalid scores below `-1`
* Tested invalid scores above `100`
* Verified absent-day handling
* Verified average, highest, and lowest score calculations

---

## Mandatory Test Scenarios

| Test ID | Scenario                     | Expected Result                 |
| ------- | ---------------------------- | ------------------------------- |
| TC-01   | All requirements satisfied   | Ready for Mock Interview        |
| TC-02   | One score below 40           | Critical Support Required       |
| TC-03   | Fewer than 6 attempts        | Practice Incomplete             |
| TC-04   | Fewer than 4 passed days     | Insufficient Passed Practices   |
| TC-05   | Average below 70             | Practice Improvement Required   |
| TC-06   | Attendance below 75          | Attendance Improvement Required |
| TC-07   | Ineligible graduation year   | Graduation Criteria Not Met     |
| TC-08   | Project incomplete           | Application On Hold             |
| TC-09   | Profile not verified         | Application On Hold             |
| TC-10   | All seven days absent        | Practice Not Evaluated          |
| TC-11   | Score below -1               | Input rejected                  |
| TC-12   | Score above 100              | Input rejected                  |
| TC-13   | Boundary scores              | Correct classification          |
| TC-14   | Multiple failed requirements | First major blocker displayed   |

---

## Project Outcome

PrepTrack converts student preparation data into a clear and actionable placement-readiness report.

**Practice → Analyze → Identify Gaps → Improve → Get Placement Ready**
