

**# SOAR EDR INTEGRATION Project**



**## Objective**

**Built an end-to-end SOAR and EDR integration using LimaCharlie and Tines to automate detection, response actions, and endpoint isolation from real-time telemetry, reducing manual response effort.**



**## Part 1: Diagram**



**## Objective**

**- Designed a visual workflow diagram to map out how the automation should run.**



**## Skills**

**- Used draw.io to structure and visualize incident response workflows.**



**## Tools**

**- draw.io**



**## Steps**

**<img src="part1-screenshots/01-soar-edr.png">**

**- Workflow diagram showing the automation flow: LimaCharlie detection triggers Slack and email notifications, Tines prompts the user for isolation approval, and LimaCharlie isolates the machine if approved.**



**---**



**## Part 2: Deployment \& Setup**



**## Objective**

**- Configured LimaCharlie to ensure endpoint (winserver-vm) is connected and generating events. This enabled me to create detection and response rules.**



**## Skills**

**- EDR sensor deployment and endpoint onboarding using installation keys.**



**## Tools**

**- Windows Server**

**- LimaCharlie**



**## Steps**

**Evidence: Sensor**

**<img src="part2-screenshots/02\_Sensor.png">**

**LimaCharlie EDR sensor service is installed and active on the Windows endpoint.**



**## Outcome**

**- Windows server successfully enrolled in LimaCharlie Sensors list and generating events.**



**---**



**## Part 3: Detection Engineering \& Response Testing**



**## Objective**

**- Generated malicious-like telemetry using LaZagne password recovery tool on a Windows Server endpoint to create and test a LimaCharlie Detection \& Response (D\&R) rule, establishing the foundation for Tines automation.**



**## Skills**

**- Detection \& Response Rules Automation and telemetry analysis**

**- Threat simulation and endpoint security testing**



**## Tools**

**- Windows Server**

**- LimaCharlie**



**## Steps**

**Evidence 1: Detection \& Response Rules**

**<img src="part3-screenshots/01\_D\&R.png">**

**Test confirmed that the rule successfully matches the LaZagne execution event. Detection would trigger on a real event.**



**Evidence 2: Detections**

**<img src="part3-screenshots/02\_detection.png">**

**Alert confirms that the D\&R rule successfully triggered on the execution of LaZagne.exe on the Windows Server.**



**Decision Made: I used available fields within the detection to build a playbook in tines for response action.**



**---**



**## Part 4: SOAR Integration \& Automated Response Configuration**



**## Objective**

**- Set up Slack and Tines, then tested the connection with LimaCharlie to confirm SOAR receives generated detections. Built an automated response pipeline that delivered incident details via email and Slack, triggered a manual isolation prompt for the user, allowing LimaCharlie to isolate the machine when approved.**



**## Skills**

**- SOAR workflow automation**

**- Incident response orchestration**

**- Security alert integration**



**## Tools**

**- Windows Server**

**- LimaCharlie**

**- Tines**

**- Slack**



**## Steps**

**Evidence 1: Sensors Overview**

**<img src="part4-screenshots/01\_Allowed.png">**

**Screenshot confirms the baseline endpoint status, demonstrating that the sensor is active with network access allowed before the automated isolation workflow is initiated.**



**Evidence 2: Playbook**

**<img src="part4-screenshots/01\_Playbook.png">**

**This Tines playbook visualizes the end-to-end automated incident response workflow, starting with webhook-based detection ingestion from LimaCharlie and multi-channel alerting. It includes a user decision gate prompting whether to isolate the affected machine; if approved, LimaCharlie is triggered via API to isolate the endpoint, followed by a final status confirmation notification.**



**Evidence 3: Email Alert**

**<img src="part4-screenshots/02\_emai\_alerts.png">**

**Screenshot provides formal incident notification sent by Tines, documenting that the system successfully parsed the detection event and delivered the critical forensic details, including hostname, file path, and command-line activity, to email for analyst review.**



**Evidence 4: Slack Alerts**

**<img src="part4-screenshots/02\_Slack\_alert.png">**

**Screenshot shows real-time Slack channel notification output from the SOAR workflow, confirming successful detection ingestion, incident summarization, and subsequent confirmed isolation of the compromised endpoint.**



**Evidence 5: Endpoint Isolation**

**<img src="part4-screenshots/03\_isolated.png">**

**LimaCharlie sensor overview confirming Windows Server endpoint status after automated isolation, showing network state has transitioned from "Allowed" to "Isolated" within the LimaCharlie platform following the triggered security event.**



**Evidence 6: Endpoint Network Connectivity Verification**

**<img src="part4-screenshots/04\_endpoint\_test.png">**

**Command-line output provides empirical validation of the isolation effectiveness by showing ICMP traffic transitioning from active connectivity to network failure upon isolation, followed by restoration of connectivity after the endpoint rejoined the network.**



**## Detection Summary**

**- Investigation Findings: LaZagne.exe execution from the user Downloads folder was detected in LimaCharlie through a NEW\_PROCESS event matching the configured D\&R rule conditions, including command line, file path, and hash indicators.**



**- Decision Made: The detection was validated as expected malicious-like activity in a controlled testing environment. The available detection fields were then used to build a Tines SOAR playbook to automate incident response actions.**



**- Result / Outcome: LimaCharlie successfully generated and forwarded the detection to Tines, where the SOAR workflow processed the event, delivered incident notifications through Slack and email, prompted for analyst approval, and executed endpoint isolation with post-isolation validation. This workflow helps security teams reduce manual response time, support faster incident containment, improve alert handling, and standardize response actions across the environment.**



