# FraudShield
Java 17+ / Swing / JDBC / MySQL rule-based transaction monitoring prototype.

Run database.sql in MySQL Workbench. In VS Code PowerShell, set DB_USER, DB_PASSWORD and APP_PASSWORD environment variables, then run `mvn compile exec:java`. Requires Maven and MySQL running locally. DB_URL is optional (defaults to localhost:3306/fraudshield).

Risk rules: amount above 50000 (+30), third or later transaction on same account within five minutes (+25), manually supplied unfamiliar location (+25), simulated hour before 6 or from 23 (+20). Levels: 0–24 low, 25–49 medium, 50–74 high, 75–100 critical. High and critical records are flagged. CSV exports the currently filtered rows.

Demo only: local environment-password gate, no production authentication, no actual banking API or ML. No customer data required. Risk logic compiled and smoke-tested; live MySQL and desktop GUI require local verification.
