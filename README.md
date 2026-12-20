# Artemis-Financial-Software-Security
Software security assessment and mitigation for Artemis Financial, focusing on vulnerability identification, encryption, secure coding practices, and dependency analysis.

CS 305 – Software Security
Brady Jones

Client and Software Requirements
Artemis Financial is a financial consulting company that wanted to improve the security of its software application. The company needed a way to protect sensitive financial information and ensure that data was not modified during transmission.

Software Security Vulnerabilities
One thing I did well was using both manual code reviews and dependency checks to identify potential security vulnerabilities. Coding securely is important because vulnerabilities can expose sensitive information and put both the company and its customers at risk. Software security also helps a company maintain customer trust and avoid financial losses.

Challenges and Learning Experience
One of the more challenging parts of the vulnerability assessment was interpreting the dependency-check report and determining which vulnerabilities were relevant to the application. This helped me understand how third-party libraries can introduce security risks even when the code I write is secure.

Increasing Layers of Security
I increased the layers of security by implementing SHA-256 checksum verification and configuring the application to use HTTPS. I also used an environment variable instead of hardcoding the keystore password. In the future, I would use OWASP Dependency-Check, manual code reviews, and the vulnerability assessment process flow diagram to identify vulnerabilities and determine appropriate mitigation techniques.

Functional and Security Testing
I performed functional testing to verify that the application ran correctly over HTTPS and generated a consistent checksum. After refactoring the code, I performed another dependency check and compared the results with the initial assessment. The results I reviewed did not indicate any new dependency vulnerabilities introduced by my changes.

Resources, Tools, and Coding Practices
Some of the tools and resources I used throughout this course included Eclipse, Maven, OWASP Dependency-Check, Java Keytool, and Java's built-in security libraries. I also gained experience with secure coding practices, manual code reviews, and vulnerability assessments. These are skills that I can apply to future software development projects.

Portfolio and Future Employers
I would show future employers my completed Artemis Financial Practices for Secure Software Report. This project demonstrates my ability to identify security vulnerabilities, refactor existing code, implement cryptographic hashing, configure secure communications, and perform software security testing.
