# Zero Lock | Public Audit & Security Core

This repository contains the official cryptographic reference implementation and security documentation for **Zero Lock**, a Zero-Knowledge password manager. We believe that privacy is a fundamental right, and the tools used to protect your data must be open, auditable, and beyond reproach.

---

## Project Mission
Zero Lock is built on the principle of **Zero-Knowledge Architecture**. The server is a "Blind Postman"—it delivers your encrypted data but has no key to look inside. This repository serves as a technical bridge, allowing users, developers, and security researchers to verify exactly how their data is secured.

## What's Inside?
- **[`audit.js`](./audit.js)**: A clean, well-commented implementation of our core encryption engine.
- **[`Audit.md`](./Audit.md)**: A detailed technical report explaining our threat models, infrastructure, and storage logic.

## Security Specifications
Zero Lock utilizes industry-standard, peer-reviewed primitives to ensure state-of-the-art protection:

| Layer | Technology | Specification |
| :--- | :--- | :--- |
| **Encryption** | AES-256-GCM | Authenticated Encryption with NIST SP 800-38D standard |
| **Key Derivation** | PBKDF2 | HMAC-SHA256 with 100,000 work iterations |
| **Entropy Source** | Web Crypto API | High-entropy CSPRNG for session key generation |
| **Environment** | Local-First | All cryptographic operations occur on the client device |

---

## The Security Flow
1. **Local Derivation**: Your Master Password is run through PBKDF2 (100k rounds) with a unique account salt to generate a 256-bit Session Key.
2. **Authenticated Sealing**: Data is locked using AES-GCM, which includes a "Check Tag" to prevent bit-flipping and tampering attacks.
3. **Encrypted Sync**: Only the resulting "Scrambled Blobs" are sent to the cloud (Google Firebase).
4. **Memory Hygiene**: Session keys exist only in volatile RAM and are wiped the moment the application is closed.

## License
This project is licensed under the **GNU General Public License v3.0 (GPLv3)**. This ensures that the code remains free and open, and any derivatives must also remain open-source. For more details, see the [LICENSE](./LICENSE) file.

---

## Official Links
* **Main Website**: [zerolock.online](https://zerolock.online)
* **Security Whitepaper**: [Download PDF](https://docs.zerolock.online/zerolock-security-whitepaper%20v1.0.pdf)

> **Note:** The code in `audit.js` is a reference implementation. While it reflects the logic used in production, the production environment includes additional hardening and integration logic.
