# OrangeHRM – Manual Testing Project

## 1. Project Overview

OrangeHRM is a Human Resource Management System (HRMS) that helps organizations manage employee information and HR-related activities.

This project focuses on manual testing of the **My Info module** using the Employee Self Service (ESS) user role.

The main objective was to verify the functionality, data validation, access restrictions and usability of different sections within the My Info module.

## 2. Project Details

| Particulars | Details |
|---|---|
| Project Name | OrangeHRM |
| Module Tested | My Info |
| User Role | ESS (Employee Self Service) |
| Testing Type | Manual Testing |
| Testing Approach | Black-Box Testing |
| Test Management | Microsoft Excel |
| Application | OrangeHRM |

## 3. Modules and Functionalities Tested

### A. Login
- Verify login with valid username and password.
- Verify login with invalid username and password.
- Verify login with valid username and invalid password.
- Verify login with invalid username and valid password.

### B. Personal Details
- View employee personal details.
- Edit personal information.
- Verify restricted fields cannot be modified.
- Upload employee photograph.

### C. Contact Details
- Add contact information.
- Edit existing contact details.

### D. Emergency Contacts
- Add emergency contact details.
- Add multiple emergency contacts.
- Delete single and multiple emergency contacts.

### E. Dependents
- Add dependent information.
- Add multiple dependents.
- Delete dependent information.

### F. Immigration
- Add immigration information.
- Add multiple immigration records.
- Delete immigration information.
- Upload immigration attachments.

### G. Job Details and Salary
- Verify ESS users cannot modify restricted job details.
- Verify salary information access restrictions.
- Verify supervisor list visibility.

### H. Qualifications
- Work Experience
- Education
- Skills
- Languages
- Licenses
- Memberships

### I. Attachments
- Upload supporting documents.
- Upload multiple attachments.
- Delete existing attachments.

## 4. Testing Types Performed

- Functional Testing
- Positive Testing
- Negative Testing
- UI Testing
- Validation Testing
- Access Restriction Testing
- CRUD Testing (Create, Read, Update, Delete)

## 5. Test Execution Summary

A total of 47 test scenarios and 51 test cases were documented and executed.

| Test Status | Count |
|---|---:|
| Passed | 48 |
| Failed | 2 |
| Partially Passed | 1 |
| Total | 51 |

**Pass Percentage:** 94.12%

## 6. Defect Summary

A total of 2 defects were recorded during test execution.

**Defect 1 – Login Functionality**
- Expected Result: ESS user should be directed to the My Info page after successful login.
- Actual Result: Dashboard was displayed after successful login.

**Defect 2 – Tax Exemption**
- Issue: Tax Exemption requirements were not mentioned in the FRS document.
- Action: Requirement clarification was required.

## 7. Test Deliverables

The following documents were prepared:

1. Test Scenarios
2. Test Cases
3. Test Execution Report
4. Defect Report

## 8. Skills Gained

- Understanding of HRMS application functionality.
- Test Scenario Preparation.
- Test Case Design and Execution.
- Positive and Negative Testing.
- Defect Identification and Reporting.
- Requirement Analysis.
- Functional and Black-Box Testing.

## 9. Conclusion

This project provided practical exposure to manual testing of an HRMS application. It helped in understanding employee self-service functionalities, validating business requirements, executing test cases and documenting defects.

**Note:** Testing results are based on the recorded test execution workbook. Application behavior and requirements should be independently verified before treating any observation as a confirmed product defect.
