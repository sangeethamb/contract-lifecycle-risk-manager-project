1. Project Identification
​Developer: Sangeetha MB
​Professional Role:Security Reviwer
​Project Name: Contract Lifecycle Risk Manager
​Version: 1.0 (Production Ready)
​2. Technical Architecture
This is a Full-Stack security application built to demonstrate Vulnerability Assessment and Penetration Testing (VAPT) capabilities. It uses a "Zero-Trust" handshake model between the frontend and backend.
​Backend: Python 3.10+, Flask Framework
​Security Middleware: Flask-CORS (Cross-Origin Resource Sharing)
​Database: SQLite with SQLAlchemy ORM (Object-Relational Mapping)
​Frontend: HTML5, CSS3, JavaScript (Asynchronous Handshake)
​3. Core Security Features
​SQL Injection (SQLi) Shield: All database interactions are performed via SQLAlchemy's parameterized queries. This ensures that user input is never executed as code, effectively eliminating the risk of SQL injection.
​XSS Mitigation: The platform includes an input sanitization layer that filters out malicious scripts before they reach the processing engine.
​Data Integrity: A real-time diagnostic engine verifies that the database connection and security protocols are active before any contract data is displayed.
​Secure Handshake: The frontend uses an AJAX-based protocol to communicate with the Flask server, providing real-time "PASS/FAIL" status logs during a system scan.
​4. How to Setup & Run
​Open Terminal: Navigate to the project folder.
​Install Dependencies:
pip install flask flask-cors sqlalchemy
​Start Backend:
python app.py
​Launch Dashboard: Open security_dashboard.html in any web browser.
​Verify Status: Ensure the status indicator shows "ONLINE" and the Auditor Profile is set to Sangeetha MB.
​5. Audit Procedure (Demo)
​Observe the Security Stack on the left to review active defenses.
​Click "EXECUTE LIVE SYSTEM SCAN" to start the VAPT process.
​Monitor the console for real-time verification logs from the Python server.
​Final Verification: The system will return a "PASS" status for all protocols once the audit is complete.