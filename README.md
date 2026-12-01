# AII003-homework
# AII003 Student Class Testing Assignment

**Student Name:** MUHAMMED YUŞA OKUYUCU  
**Student ID:** 20230864

## Overview

The [Student class](./student.py) implements the design shown in the UML diagram below. The [unit tests](./test_student.py) import `Student` from `student.py` and check course enrollment, withdrawal, GPA updates, and honors eligibility.

## Student UML Class Diagram

![Student UML class diagram](./student-uml%20%281%29.png)

## Test Cases

Each test method starts with a new student whose course list is empty and whose GPA is 0.0.

| ID | Scenario | Input / Steps | Expected Result | Actual Result | Status |
| --- | --- | --- | --- | --- | --- |
| TC-01 | Enroll in a new course | Call `enroll("CSE101")`. | Returns `True` and adds the course. | Returned `True` and added `CSE101`. | Pass |
| TC-02 | Prevent duplicate enrollment | Call `enroll("CSE101")` twice. | The second call returns `False` and the course appears once. | Returned `False` on the second call and kept one entry. | Pass |
| TC-03 | Update GPA with a valid value | Call `update_gpa(3.65)`. | The summary shows a GPA of `3.65`. | The summary showed `GPA: 3.65`. | Pass |
| TC-04 | Reject a GPA above 4.0 | Set GPA to `3.65`, then call `update_gpa(4.50)`. | Raises `ValueError` and preserves the previous GPA. | Raised `ValueError` and kept the GPA at `3.65`. | Pass |
| TC-05 | Check the honors threshold | Set GPA to `3.50`, then to `3.49`. | `qualifies_for_honors()` returns `True` at `3.50` and `False` at `3.49`. | Returned `True` at `3.50` and `False` at `3.49`. | Pass |
| TC-06 | Withdraw from an enrolled course | Enroll in `CSE101`, then call `withdraw("CSE101")`. | Returns `True` and leaves the course list empty. | Returned `True` and the summary showed `Courses: None`. | Pass |

All five test methods passed. The `test_enroll` method covers both TC-01 and TC-02.

## Run the Tests

Run this command from the repository folder with Python 3.9 or later.

```bash
python -m unittest -v test_student
```
