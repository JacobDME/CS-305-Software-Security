# CS-305-Software-Security

My client, Artemis Financial, needed stronger security for protecting sensitive client data and ensuring long-term file integrity. Their main concern was that their existing application lacked features such as secure checksum verification, HTTPS enforcement, and robust cryptographic protections. To address this, I implemented AES-256 encryption for file protection and SHA-256 hashing for checksums, ensuring both confidentiality and integrity. I also added a dedicated API endpoint and refactored the code to follow secure coding practices such as modularity, encapsulation, and error handling.

The vulnerability assessment was both challenging and valuable. It required careful review of dependencies and testing to confirm that security fixes didn’t introduce new issues. By layering protections, enforcing HTTPS, and isolating new functionality, I created a more resilient application. Testing and dependency checks confirmed that the system was both functional and secure after refactoring.

This project reinforced the importance of secure coding not just for compliance, but also for maintaining client trust, preventing breaches, and supporting long-term organizational health. I relied on tools like Java’s MessageDigest, OWASP Dependency-Check, and NIST encryption standards to guide my work. In the future, I would expand this approach with continuous monitoring tools such as SonarQube.

For employers, this project demonstrates my ability to identify risks, implement cryptography, refactor vulnerable code, and validate security improvements—skills that directly translate to real-world software development and cybersecurity practices
