# SOAR EDR Integration Project

## Objective
Built an end-to-end SOAR and EDR integration using LimaCharlie and Tines to automate detection, response actions, and endpoint isolation from real-time telemetry, reducing manual response effort.

---

## Part 1: Diagram

### Objective
- Designed a visual workflow diagram to map out how the automation should run.

### Skills
- Workflow design and incident response visualization

### Tools
- draw.io

### Steps
<img src="part1-screenshots/01-soar-edr.png">

Workflow diagram showing the automation flow: LimaCharlie detection triggers Slack and email notifications, Tines prompts the user for isolation approval, and LimaCharlie isolates the machine if approved.

---

## Part 2: Deployment & Setup

### Objective
- Configured LimaCharlie to ensure the Windows Server endpoint (winserver-vm) is connected and generating telemetry for detection and response rules.

### Skills
- EDR sensor deployment and endpoint onboarding using installation keys

### Tools
- Windows Server
- LimaCharlie

### Evidence
<img src="part2-screenshots/02_Sensor.png">

LimaCharlie EDR sensor is installed and actively reporting from the Windows endpoint.

### Outcome
- Windows Server successfully enrolled in LimaCharlie Sensors list and generating events.

---

## Part 3: Detection Engineering & Response Testing

### Objective
- Generated malicious-like telemetry using LaZagne on a Windows Server endpoint to test LimaCharlie D&R rules and validate detection accuracy.

### Skills
- Detection & Response rule validation
- Threat simulation and telemetry analysis

### Tools
- Windows Server
- LimaCharlie

### Evidence 1: Detection & Response Rule
<img src="part3-screenshots/01_D&R.png">

Rule successfully matches LaZagne execution events and is ready for real-time triggering.

### Evidence 2: Detection Event
<img src="part3-screenshots/02_detection.png">

Alert confirms successful detection of LaZagne execution on the endpoint.

### Decision Made
Detection fields were used to design and prepare a Tines SOAR playbook for automated response handling.

---

## Part 4: SOAR Integration & Automated Response Configuration

### Objective
- Set up and tested integration between LimaCharlie and Tines to automate incident response, including alerting, approval flow, and endpoint isolation.

### Skills
- SOAR workflow automation
- Incident response orchestration
- Security alert integration

### Tools
- Windows Server
- LimaCharlie
- Tines
- Slack

### Evidence 1: Baseline Sensor State
<img src="part4-screenshots/01_Allowed.png">

Endpoint shown in baseline state with network access allowed before isolation.

### Evidence 2: Tines Playbook
<img src="part4-screenshots/01_Playbook.png">

End-to-end SOAR workflow showing detection ingestion, alerting, user approval flow, and automated isolation logic.

### Evidence 3: Email Alert
<img src="part4-screenshots/02_email_alerts.png">

Tines email notification containing full incident details from LimaCharlie detection.

### Evidence 4: Slack Alert
<img src="part4-screenshots/02_Slack_alert.png">

Real-time Slack alert confirming detection ingestion and workflow execution.

### Evidence 5: Endpoint Isolation
<img src="part4-screenshots/03_isolated.png">

LimaCharlie confirms endpoint network state transitioned from Allowed to Isolated after automation.

### Evidence 6: Network Validation
<img src="part4-screenshots/04_endpoint_test.png">

ICMP test showing connectivity loss during isolation and restoration after rejoining the network.

---

## Detection Summary

- **Investigation Findings:** LaZagne execution from the Downloads folder was detected via a NEW_PROCESS event in LimaCharlie, matching D&R rule conditions including command line, file path, and hash indicators.

- **Decision Made:** Detection was validated as expected malicious-like activity in a controlled lab environment. Detection fields were used to design and implement a Tines SOAR automation workflow.

- **Result / Outcome:** LimaCharlie forwarded detections to Tines, where the SOAR workflow executed alerting via Slack and email, prompted user approval, and performed automated endpoint isolation with full validation. This improved response speed, reduced manual effort, and standardized incident handling across the workflow.
