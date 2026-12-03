# networkwalks-B084-week4-penitration-testing-project
this my last week project 
Document Control and Evidence Limitations
This is a student-lab report draft, not an independent certification or a claim that every project objective was completed. The
project brief describes a five-day black-box penetration test and states that testing is restricted to the target domain, excludes
social engineering and denial-of-service activity, and requires written authorisation.
Evidence reviewed: the Networkwalks Week 4 project PDF (pages 1–8) and six screenshots supplied with the request. The
screenshots show successful password-recovery result pages for three PDF files, a Downloads folder containing three
patient-report PDFs and related files, and ExifTool metadata output for PDF reports.
Important gap: the supplied screenshots do not show the M1 access path, nor do they establish that employee salary records
or shareholder details were found in M3. Those objectives are marked Not evidenced / pending validation. Do not report them
as successful findings without additional authorised evidence.
1. Executive Summary
The Week 4 engagement is described in the project brief as a five-day black-box penetration test for Mediroza General
Hospital, targeting medirozahospital.com. The supplied evidence supports a successful password-recovery demonstration
against three password-protected PDF lab reports. The visible results indicate that all three documents used recoverable
passwords; the password strings are intentionally obscured in this report.
The supplied ExifTool screenshots also show PDF metadata inspection. Visible properties include document author/creator
and report-related metadata. One screenshot appears to contain an operational backup/migration comment. This is a
potential information-disclosure lead only: the screenshots do not prove that a referenced backup was accessible or
contained payroll or shareholder data.
Provisional overall assessment: weak protection of the supplied PDF files is demonstrated. Metadata may also disclose
internal document or operational context. The actual production exposure, data sensitivity and exploitability must be
confirmed before final severity is assigned. No claim is made that real patient, employee or shareholder data was accessed.
2. Scope and Methodology
Target: https://medirozahospital.com (as stated in the brief).
Engagement: Black-box penetration test.
Duration: 5 days (planned).
Environment shown: Kali Linux running in Oracle VirtualBox on a macOS host.
Rules of engagement: testing limited to the target domain; no social engineering; no denial-of-service testing; no testing
outside agreed scope. The brief states that written authorisation was granted for the controlled exercise.
Workflow visible in evidence: password-recovery result pages were displayed in a Networkwalks browser page; three PDF
files were present in the Kali Downloads folder; ExifTool output was used to inspect PDF metadata. The screenshots do not
independently identify every command, version, wordlist, request or initial-access technique.
Tools evidenced: Kali Linux, Oracle VirtualBox, ExifTool and a browser-based Networkwalks password-cracker page. John
the Ripper was part of the earlier lab work, but these six screenshots alone do not prove it produced the displayed results.
Include it as a tool used only if confirmed by your terminal history or notes.
3. Findings and Proof of Exploitation
F-01 – Recoverable passwords protecting PDF lab reports
Evidence: three screenshots show a successful password-recovery result for three PDF files. The values are redacted. A
separate screenshot shows three PDF files named patient_report_1.pdf, patient_report_2.pdf and patient_report_3.pdf in the
Downloads folder.
Observation: the password protection on all three supplied lab PDFs was defeated by the demonstrated recovery process.
This indicates that the passwords were insufficiently resistant to the tested recovery approach.
Impact: if similarly protected files containing sensitive health information were exposed to an unauthorised party, weak
passwords could allow disclosure. The screenshots establish recovery of the lab files, not unauthorised public access to the
target or disclosure of real patient records.
Provisional severity: High if these are representative sensitive records and the files are accessible to an unauthorised party.
Otherwise reassess based on actual exposure and data sensitivity. This is a provisional lab finding, not a confirmed
production incident.
NETWORKWALKS WEEK 4 | CONFIDENTIAL – AUTHORISED LAB USE Page 2
Remediation: use long, unique, randomly generated passphrases; do not rely on PDF passwords as the sole access control;
enforce authenticated least-privilege document access; use managed encryption/key handling; monitor access and review
sharing permissions.
F-02 – Potential information disclosure through PDF metadata
Evidence: ExifTool screenshots show PDF metadata inspection, including author, creator, producer, subject/title and other
document properties. One screenshot appears to contain an operational comment referring to backup/migration. The exact
sensitive value is not reproduced.
Observation: metadata can disclose internal application names, workflow details, report classifications or infrastructure
clues. The screenshot is a lead for authorised validation; it does not prove that a backup file or server directory was
accessible.
Provisional severity: Medium pending validation. Reassess if the metadata reveals actionable internal information or if the
referenced resource is confirmed accessible.
Remediation: remove unnecessary comments and metadata before sharing PDFs; review generated documents for internal
paths, usernames, application versions and operational notes; keep backups outside public web roots; enforce access
controls and logging.
M1 – Initial Access: Not evidenced in supplied screenshots
The brief requests proof of access and the three retrieved PDF lab reports. The screenshots show the PDF files in Downloads
but do not show the access path, vulnerability used or server response that provided them. Add relevant M1 evidence and
factual notes if available; do not infer the access technique.
M3 – Critical Data Exposure: Not evidenced in supplied screenshots
The brief asks for hospital employee salaries and shareholder details. No supplied screenshot displays a verified salary
dataset, shareholder record or proof that such information was accessed. Mark both objectives as not evidenced until
supported by additional authorised lab evidence. Do not include real personal or financial data; redact it and provide only
minimum proof.
4. Risk Rating Summary
*Ratings are provisional. Confirm likelihood, impact, exposure conditions and affected data before issuing final severity.
5. Recommendations and Remediation
1. Replace weak document passwords with long, unique, randomly generated secrets and use approved key management.
2. Do not use PDF password protection as the only control for confidential records; enforce server-side authentication and
authorisation.
3. Store patient documents in access-controlled repositories and verify that direct links cannot bypass permissions.
4. Sanitise PDF metadata and comments before external sharing.
5. Keep backups outside public web roots and verify access controls, permissions and logging.
6. Monitor repeated document-access attempts and unusual downloads.
7. Re-test fixes within the authorised lab and retain before/after evidence.
6. Conclusion
The supplied evidence supports two observations: all three lab PDF files had passwords successfully recovered, and PDF
metadata was inspected with internal document properties visible. These observations warrant remediation in a real
environment, especially where sensitive health information is involved. The screenshots do not prove the M1 access
technique or M3 salary/shareholder objectives. Update this report if additional authorised evidence becomes available, then
review and submit it to the instructor.
Appendix A – Screenshot Evidence
ID Finding Provisional rating Basis / caveat
F-01 Recoverable PDF passwords High* Three successful recovery demonstrations; production
exposure not established.
F-02 Potential PDF metadata
disclosure
Medium* Metadata reveals internal context; resource accessibility
not proven.
NETWORKWALKS WEEK 4 | CONFIDENTIAL – AUTHORISED LAB USE 
Password-result panels have been obscured to avoid publishing recovered credentials. These screenshots should be supplemented with original
lab notes, timestamps and file hashes where availableAppendix B – Items to Confirm Before Submission
• Replace “Student / Tester” with your required name.
• Add exact test dates and command/tool versions from your notes, where known.
• Add M1 screenshots showing the authorised initial-access path, if completed.
• Add M3 evidence only if obtained within the authorised lab; redact personal data.
• Verify whether the metadata reference led to an accessible resource. Do not claim it did unless tested and evidenced.
• Confirm final risk ratings against your instructor’s rubric.
• Ensure the report contains no real patient details, employee salary figures, shareholder personal data, passwords or
unnecessary secrets.
Source alignment
This report follows the Week 4 project brief’s M4 structure: Executive Summary; Scope and Methodology; Findings and Proof
of Exploitation; Risk Rating; and Recommendations and Remediation. The brief states that the final deliverable is a complete
professional penetration-testing report submitted to the instructor.
End of report
