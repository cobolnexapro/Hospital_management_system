# PIO Health Plus - IBM i Hospital Management System

This repository contains the Database Description Specifications (DDS) for **PIO Health Plus**, a robust, green-screen 5250 Hospital Management System built natively for the IBM i (AS/400) platform[span_0](start_span)[span_0](end_span)[span_1](start_span)[span_1](end_span). The system facilitates the complete patient lifecycle, from admission and appointment scheduling to billing, discharge, and reporting.

## System Features

* **User Access Control:** Includes a dedicated login screen and user creation module with type-based roles (Doctor, Patient, Admin)[span_2](start_span)[span_2](end_span).
* **Patient Admissions & Discharge:** Allows staff to admit patients by capturing demographics, assigned doctor, and medical service[span_3](start_span)[span_3](end_span)[span_4](start_span)[span_4](end_span). The discharge module tracks the discharge reason and date[span_5](start_span)[span_5](end_span)[span_6](start_span)[span_6](end_span).
* **Patient Inquiry & Appointments:** Features subfile-driven inquiry screens to search, display, or change patient records[span_7](start_span)[span_7](end_span). Dedicated appointment screens link patients with doctors and their specialties[span_8](start_span)[span_8](end_span).
* **Billing & Payments:** A comprehensive charge entry system allows inputting up to 5 charge codes and amounts per transaction, tracking both today's charges and total historical charges[span_9](start_span)[span_9](end_span)[span_10](start_span)[span_10](end_span).
* **Master Table Maintenance:** Admin screens to perform CRUD operations on system master data: Doctors, Medical Services, and Charge Codes[span_11](start_span)[span_11](end_span).
* **Print Reporting:** Integrates a Printer File (PRTF) to generate structured spool file reports containing patient headers, transaction details (sequence, description, date, amount), and total payment summaries[span_12](start_span)[span_12](end_span).

## Database Architecture

The system utilizes an integrated DB2 for i relational database defined via DDS:

### Physical Files (PF)
* **`PFADMIT`**: Patient admission master file holding demographics, medical service, and assigned doctor[span_13](start_span)[span_13](end_span). Keyed uniquely by `PATNUMBER`[span_14](start_span)[span_14](end_span).
* **`PFCHARGES`**: Transaction file tracking patient charges. Stores up to 5 charge codes per entry, plus aggregate totals[span_15](start_span)[span_15](end_span).
* **`PFDISCHRG`**: Discharge history tracking the discharge reason and date[span_16](start_span)[span_16](end_span).
* **`PFDOCTOR`**: Doctor master file containing doctor number, name, specialty code, and specialty name[span_17](start_span)[span_17](end_span).
* **`PFCCODE`**: Master file for system charge codes and their standard amounts[span_18](start_span)[span_18](end_span).
* **`PFBACKUP`**: An exact structural replica of `PFADMIT`, utilized for data backup operations[span_19](start_span)[span_19](end_span).

### Logical Files (LF)
* **`LFINREC`**: A Join Logical File (JLF) that merges `PFADMIT` and `PFCHARGES` on the `PATNUMBER` field[span_20](start_span)[span_20](end_span)[span_21](start_span)[span_21](end_span). This provides a consolidated view of a patient's admission details alongside their total billing information for easy inquiry access[span_22](start_span)[span_22](end_span).

## User Interface (DSPF)

The display files are heavily optimized for 5250 terminal navigation, utilizing:
* **Interactive Subfiles (SFL):** Used extensively for patient inquiries, viewing appointments, and listing master tables[span_23](start_span)[span_23](end_span).
* **Window Subfiles:** Pop-up windows are implemented for lookups, such as selecting a user type, choosing a medical service, or picking a doctor code during data entry[span_24](start_span)[span_24](end_span).
* **Field Indicators:** Extensive use of display attributes (`DSPATR(RI)`, `DSPATR(UL)`, `DSPATR(PC)`, `DSPATR(ND)`) to highlight errors, underline input fields, and mask passwords[span_25](start_span)[span_25](end_span).

## Compilation Instructions

To build the database and display objects on your IBM i environment, compile the sources in the following order:

1. **Physical Files:** Compile `PFADMIT`, `PFCHARGES`, `PFDISCHRG`, `PFDOCTOR`, `PFCCODE`, and `PFBACKUP` using `CRTPF`.
2. **Logical Files:** Compile `LFINREC` using `CRTLF`.
3. **Printer File:** Compile the report format using `CRTPRTF`.
4. **Display File:** Compile the main DSPF using `CRTDSPF`.
