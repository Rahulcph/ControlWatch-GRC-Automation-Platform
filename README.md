ControlWatch | GRC Evidence Automation
ControlWatch helps Governance, Risk and Compliance (GRC) teams answer three questions before an audit.
- Which evidence files are missing?
- Which have changed since approval?
- Which reviews are overdue?
A Python script checks a control register against local evidence files and produces an interactive dashboard, a prioritized CSV action list and a JSON summary. Local scans run offline with Python 3.11+ and the standard library.
Example finding
The sample privileged access review is due on 15 December 2026. Three days before the deadline, ControlWatch flags it as Changed because the file’s SHA-256 digest differs from the approved value. IT Operations can investigate the edit before the review comes due.

The demo report covers 12 fictional controls, 4 gaps and 1 upcoming review.
Try it in a minute
Download and extract the project. To regenerate the demo, double-click run-demo.bat on Windows or run this command from the project directory.
python controlwatch.py --as-of 2026-12-12

Open reports/index.html. Select a status card, filter by owner, or search for a control ID. Use Print / Save PDF to share the filtered table.
Demo status	Controls	Follow-up
🔴 Missing	1	Collect supplier assurance evidence
🔴 Changed	1	Investigate the edited privileged access review
🟠 Overdue	2	Repeat the restore test and asset review
🟡 Due soon	1	Schedule the incident exercise
🟢 Current	7	Retain approved records


Try a change. Copy the demo folder to private. Edit the copy of evidence/MFA.txt and save it.

Run the following command and search for MFA. The result changes from Current to Changed. The original demo stays intact.
