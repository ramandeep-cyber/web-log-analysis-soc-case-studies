Web Log Analysis – SOC Case Studies
This repository documents hands-on incident response labs focused on web server log analysis. These case studies simulate real-world SOC analyst tasks such as identifying malicious traffic, detecting scanners and bots, and investigating suspicious activity.

Lab 1: What Are Web Server Logs?
Objective: Understand the purpose of web server logs and their importance in security operations.

Key Learnings:
- Web server logs are automatically generated records of client activity.
- Logs support incident response, troubleshooting, and threat detection.
- SOC analysts rely on logs to investigate suspicious behavior.

Lab 2: Web Log Formats
Objective: Learn how different web servers format log data.

Key Learnings:
- Apache and Nginx commonly use Common and Combined Log Formats.
- Combined Log Format includes referrer and user-agent data.
- Windows servers often use IIS and W3C log formats.

Lab 3: Access Log Analysis
Objective: Analyze access logs to identify malicious and suspicious activity.

Key Findings:
- Identified crawler and bot traffic using user-agent strings.
- Detected vulnerability scanners within access logs.
- Analyzed file downloads and suspicious referrers.

Lab 4: Error Log Analysis
Objective: Investigate failed requests and server-side errors.

Key Findings:
- Observed repeated failed requests indicating probing attempts.
- Used error logs to support access log investigations.

Lab 5: Detecting Malicious Activity
Objective: Identify attack patterns using web server logs.

Key Findings:
- Detected directory traversal attempts.
- Identified abnormal request behavior.
- Correlated logs to confirm malicious activity.

Lab 6: Incident Investigation and Reporting
Objective: Build an incident timeline from log data.

Key Outcomes:
- Correlated IP addresses, timestamps, and requests.
- Practiced SOC-style investigation reporting.

Skills Demonstrated
- Web log analysis (Apache / Nginx)
- Incident response fundamentals
- Bot and vulnerability scanner detection
- User-agent and referrer analysis
- Security investigation documentation

Screenshots
Lab completion screenshots are included in the `screenshots` directory.
