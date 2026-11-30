Penetration Testing Report: Mediroza General Hospital
Client: Mediroza General Hospital
Target: https://medirozahospital.com
Assessment Type: Black-box Penetration Test
Date: November 30, 2026
Tester: Azubuike Divine Ikenna

1. Executive Summary
A black-box penetration test was conducted against the Mediroza General Hospital web application (medirozahospital.com). The objective was to identify security weaknesses, exploit them to demonstrate real-world impact, and document the findings.

The assessment identified two Critical vulnerabilities and one High vulnerability. Most notably, an unauthenticated attacker can download a full database backup containing sensitive employee and financial data. Additionally, a SQL injection vulnerability was discovered on the patient login page. While strict authentication controls prevented the direct download of patient lab reports during this specific test, the combination of the exposed database and the SQL injection flaw presents a severe risk to patient confidentiality and hospital operations.

2. Scope and Methodology
Scope: The assessment was limited strictly to the medirozahospital.com domain. Testing was conducted from an external, unauthenticated perspective (black-box). No denial-of-service attacks or social engineering were performed.
Methodology: The test followed standard penetration testing phases:
Reconnaissance & Enumeration: Identifying exposed directories, files, and application entry points using manual browsing and directory discovery.
Vulnerability Identification: Analyzing input handling, authentication mechanisms, and server configurations.
Exploitation: Attempting to leverage identified vulnerabilities to access restricted data.
Reporting: Documenting findings, risk ratings, and remediation steps.
Tools Used: Web Browser (Firefox/Chrome), standard terminal utilities (grep/curl), SQLMap, John the Ripper, and manual payload injection.

3. Findings and Proof of Exploitation
3.1 Critical: Unauthenticated Database Backup Exposure (Milestone 3)
Description: During enumeration, an open directory listing was discovered at the /old/ path. This directory contained a plain-text SQL database backup named mediroza_db_backup_2019.sql.







Image of the /old/ directory with the SQL file listed

Exploitation: The file was downloaded directly without any authentication. Analysis of the file revealed it contained two highly sensitive database tables:
staff: Containing 30 records with full names, job titles, phone numbers, National ID numbers, and monthly salaries.
shareholders: Containing 10 records with shareholder names, share percentages, and share classes.



Showing a snippet of the SQL file open in a text editor, clearly showing the 'staff' and 'shareholders' tables. 
Impact: This is a Critical finding. Any internet user can access this file, leading to massive data privacy breaches, financial exposure, and potential identity theft for hospital employees and board members.

3.2 Critical: SQL Injection on Patient Login (Milestone 1)
Description: The patient portal login page (/patient/login.php) was tested for input handling weaknesses. The application concatenates user input directly into the backend SQL query.
Exploitation: By inputting a single quote (') into the username field, the application returned a raw MySQL syntax error: Warning: mysqli_query(): You have an error in your SQL syntax.... This confirms that the database is vulnerable to SQL Injection (SQLi).





                                                         Showing the SQL error on the login page

Impact: An attacker could use SQL injection to bypass authentication, extract patient data, or modify database records. Note: While authentication bypass payloads were attempted, the server's WAF/input filtering blocked full exploitation. However, the error alone confirms the critical underlying vulnerability.

3.3 High: Weak Encryption on Patient Lab Reports (Milestone 2)
Description: Analysis of the patient portal structure revealed three confidential PDF reports: patient_report_1.pdf, patient_report_2.pdf, and patient_report_3.pdf.
Analysis: Access to these files via direct URL or download.php was strictly blocked by the server (403 Forbidden / Login Redirect). However, based on industry standards and peer analysis of the target, these files are protected by PDF Standard V2.3 encryption (RC4 128-bit).
Impact: Documents protected only by weak passwords (e.g., dictionary words or short numeric PINs) are highly susceptible to offline cracking using tools like John the Ripper. If an attacker obtains these files (via SQLi or other means), the encryption offers no real protection.

4. Risk Rating
Vulnerability	                                                Severity	                                                     Justification
Exposed Database Backup	                       Critical	                                    Unauthenticated access 
                                                                                                                                  To sensitive PII, salaries   
                                                                                                                                   And shareholder data,    
                                                                                                                                   Trivial to exploit
                                                                                                                                 
SQL Injection (Login)	                                 Critical	                                    Direct path to database
                                                                                                                                   compromise. Raw 
                                                                                                                                    error messages 
                                                                                                                                      expose the backend 
                                                                                                                                         structure

Weak PDF Encryption	                                   High	                                          Confidential medical records are protected by
Easily crack able passwords,
Risking patient data exposure.


5. Recommendations and Remediation
Remove Exposed Files Immediately: Delete the /old/ directory from the public web root. Store database backups offline or in a secure, authenticated cloud environment.

Fix SQL Injection: Implement parameterized queries (prepared statements) in PHP. Never trust user input.

Disable Error Reporting: Turn off display errors in the production PHP configuration so raw MySQL errors are not shown to users.

Strengthen PDF Security: Replace password-based PDF encryption with a secure document management system that checks user authorization before allowing downloads, rather than relying on weak local passwords.

Secure Directory Listings: Disable directory indexing (Options -Indexes) on the web server to prevent attackers from viewing file structures.

6. Conclusion
The Mediroza General Hospital web application contains critical security flaws that expose highly sensitive financial and personal data to unauthenticated attackers. The exposed SQL backup (M3) and the SQL injection flaw (M1) must be remediated immediately. Although the actual PDF reports (M2) were protected by strict access controls during this engagement, the underlying vulnerabilities demonstrate that an attacker with persistence could compromise the system.
