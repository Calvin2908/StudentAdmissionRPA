# Student Admission Automation Using UiPath, OCR and Rule-Based Screening

BCC2244 Robotic Process Automation · Bachelor of Computer Science (Hons) · SEGi College Penang

Applicants submit their details and a PDF certificate through Tally. UiPath reads the linked Google Sheet, extracts the grades, applies the project’s screening rules and records the outcome. Admissions officers remain responsible for final decisions.

> **Before clicking Run Project, disable email sending and select a test workbook.** The supplied project enables sending and leaves the test recipient blank. It can email applicants, including those marked `Rejected`. Disabling email still allows downloads and spreadsheet writes.

## 1. Open the project

1. Extract the entire project to a writable folder on Windows. Keep this README beside `project.json` and `Main.xaml`.
2. Open `project.json` in UiPath Studio. The project uses Windows compatibility and C#. The recorded Studio version is `26.0.203.0`. Use a compatible installation.
3. Allow Studio to restore the dependencies listed in `project.json`. If activities are missing, check **Manage Packages** and the configured package feeds. Some pinned packages, including PDF Activities, are preview versions.
4. Sign in to the UiPath environment where you will configure the Google and email connections. The robot needs internet access to Google Sheets and the uploaded PDFs.

The workflow uses the Tesseract activity inside UiPath. No Python script, SQL database or local Excel workbook is needed to run the project.

## 2. Set the email mode first

Open **Main.xaml** and select **11 | Send Notifications for Eligible Applicants**. Open its workflow arguments and edit the two values below. These are arguments on the call to `SendNotifications.xaml`, so changing a default inside the child workflow alone may have no effect.

| Mode | `in_EnableSending` | `in_TestRecipient` |
|---|---|---|
| First run without email | `false` | `""` |
| Send to one controlled test inbox | `true` | `"your-test-inbox@example.com"` (replace with your address) |
| Send to applicant addresses | `true` | `""` (supplied settings) |

Use C# Boolean values without quotation marks. Keep double quotes around the recipient string. Save the project. A test recipient changes the **destination**, not the sender. The workflow still validates the applicant email field.

**Sender configuration.** Open `SendNotifications.xaml` and select **39 | Send HTML Eligibility or Rejection Email**. Choose an authorised mail connection through UiPath Integration Service. The prototype used a team member’s personal account. On another computer or in another UiPath environment, create or select a connection you can use and complete sign-in if prompted. Resolve any connection validation errors before running.

Use a separate workbook for test emails. A successful test-inbox send can still create a `Sent` record and suppress a later message for the same submission and outcome. Review the screening criteria and rejection wording with the admissions office before enabling applicant email. The workflow has no mandatory officer approval step.

## 3. Prepare Tally and Google Sheets

The easiest setup is to copy the original workbook, retain its header rows and use fictional records. If starting from scratch, create the following three tabs. Paste each tab-separated header line into cell A1 of the indicated sheet. Keep spelling, spaces and column order unchanged. Both output sheets append data without writing headers.

### AdmissionApplications — input

Connect the Tally form to Google Sheets and map its responses to this tab. Alternatively, enter a sample row manually for a local demonstration. UiPath starts from the sheet and does not submit the Tally form.

```text
Submission ID	Respondent ID	Submitted at	Full Name (as per IC/Passport)	Email Address	Phone Number	Identification Number / Passport Number	Programme Level	Diploma Preferred Programme	Degree Preferred Programme	Diploma Academic Qualification	Degree Academic Qualification	Upload Academic Supporting Documents	Preferred Intake	Declaration
```

Use a unique, filename-safe submission ID. Fill in the programme and qualification fields for the selected level. Supply one downloadable PDF URL in `Upload Academic Supporting Documents`. The HTTP activity must be able to retrieve the PDF without an interactive sign-in. Keep confidential certificates access-controlled. Use approved test files when checking links.

### AdmissionResults — screening output

The first 15 columns match the input. The last four hold the extracted text, document status, screening outcome and reason.

```text
Submission ID	Respondent ID	Submitted at	Full Name (as per IC/Passport)	Email Address	Phone Number	Identification Number / Passport Number	Programme Level	Diploma Preferred Programme	Degree Preferred Programme	Diploma Academic Qualification	Degree Academic Qualification	Upload Academic Supporting Documents	Preferred Intake	Declaration	OCR Text	Document Status	Eligibility Status	Eligibility Reason
```

### NotificationLog — notification history

```text
Submission ID	Email Address	Full Name	Programme	Eligibility Status	Notification Status	Sent At	Error Message
```

The robot reads `AdmissionApplications!A1:O1000`, `AdmissionResults!A1:S10000` and `NotificationLog!A1:H10000`. Row 1 contains headers. Extend the read ranges before exceeding these limits. Older entries outside the ranges cannot be checked for duplicates.

## 4. Connect the workbook in both workflows

Changing one connection does not update the other. The input account needs read access. The output account needs permission to read and edit both output tabs.

1. In `ReadApplicationsAndCheckDocuments.xaml`, open **02 | Read AdmissionApplications from Google Sheets**. Select an authorised Google Workspace connection in Integration Service. Browse to your workbook, select the input range above and keep headers enabled.
2. In `Main.xaml`, select **Google Workspace Scope**. Replace the original account with your authorised Google account. The supplied scope uses OAuth Client ID with the UiPath client. Complete Google authorisation when prompted.
3. If using a copy, replace the spreadsheet URL or ID in **every** read and write activity inside that scope. Update activities **03 and 09** for `AdmissionResults`, and **10, 15 and 16** for `NotificationLog`. Both notification branches need the new destination.
4. Verify that the reads include headers and the writes use **Append** with headers disabled. Save all workflows. Submit one test record and check that its values appear under the correct headings before running the robot.

## 5. Run one sample application

Use a fresh ID such as `DEMO-001`, a fictional name, a valid test email, programme level `Degree`, a degree programme name and degree qualification `STPM`. Link a PDF containing these lines on separate rows.

```text
Qualification: STPM
CGPA: 2.00
```

1. Confirm sending is disabled, the test workbook is selected everywhere and the PDF is accessible.
2. Validate the project in Studio. Resolve any missing packages or connections.
3. Open `Main.xaml` and select **Run Project**. Watch the **Output** panel for errors.
4. Find the submission ID in both output tabs. For this fresh example, successful extraction should produce `OCR Completed`, `Eligible` and a reason. The notification entry should say `Test Mode - Not Sent`. No email should arrive.
5. To test actual sending, use a new sample ID and a controlled test recipient. Check the inbox separately. `Sent` means the mail activity returned successfully.

For the same STPM pathway, a readable CGPA of 1.99 should give `Rejected`. Missing or unclear grade information can lead to `Manual Review`. A missing certificate or empty extraction can lead to `Pending Documents`. These are prototype screening outcomes.

## 6. Files and workflow order

| File | Role |
|---|---|
| `Main.xaml` | Starts the run, calls the three workflows, appends new results and notification records, and writes the summary. |
| `ReadApplicationsAndCheckDocuments.xaml` | Reads applications, retrieves PDFs and uses text extraction or Tesseract OCR. |
| `CheckEligibilityAndSaveResults.xaml` | Applies qualification rules and returns a results table. Main writes the rows to Google Sheets. |
| `SendNotifications.xaml` | Checks notification history, prepares eligible or rejection messages and returns new notification records. |

The following paths are relative to the robot’s working directory. Make sure the running account can write there.

- `Data/Academic_Certificates/Certificate_<Submission ID>.pdf` stores each downloaded certificate. The workflow creates the folder. No teammate-specific absolute path is needed. To change it, edit **03 | Set Academic Certificates Folder** in the document workflow. The current assignment uses the working directory directly, so changing `in_CertificateFolder` alone has no effect.
- `Logs/AutomationLog.txt` receives a summary when Main reaches its final logging activity. If the run stops early, inspect the Studio Output panel.

## 7. Troubleshooting and repeat runs

| Problem | What to check |
|---|---|
| Missing column or empty input | Check the tab name, row 1, Tally mapping and read range. |
| Results appear in the old workbook | Recheck the spreadsheet reference in each Main activity, including both notification writes. |
| Missing certificate or OCR failure | Confirm the URL returns a PDF. Check file permissions, scan quality and whether the qualification and grade labels are readable. |
| A repeat run gives a different result | An existing PDF can bypass extraction. For a clean test, use a new ID and a fresh sample. Check that a missing document has not retained text from the previous row. |
| A corrected result is absent | Main appends new IDs only. It does not overwrite an existing result. Reconcile corrections with the original record. |
| No email arrives | Check sending mode, recipient override, applicant address, mail connection and notification history. A previous matching `Sent` record can suppress another attempt. |
| A run stops after sending | Check the sending account and reconcile notification history before rerunning. A message may have been sent before the log was saved. |

Keep passwords and tokens out of source files. Exclude downloaded certificates, applicant records and execution logs from shared repositories. Logs can contain names, document links and grades.
