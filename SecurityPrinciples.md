# Security Principles

- CIA
- Confidentiality ensures that only the intended persons or recipients can access the data.
- Integrity aims to ensure that the data cannot be altered; moreover, we can detect any alteration if it occurs.
- Availability aims to ensure that the system or service is available when needed.
- Authenticity: Authentic means not fraudulent or counterfeit. Authenticity is about ensuring that the document/file/data is from the claimed source.
- Nonrepudiation: Repudiate means refusing to recognize the validity of something. Nonrepudiation ensures that the original source cannot deny that they are the source of a particular document/file/data. This characteristic is indispensable for various domains, such as shopping, patient diagnosis, and banking.

# Parkerian Hexad
- In 1998, Donn Parker proposed the Parkerian Hexad, a set of six security elements. They are:
Availability
Utility
Integrity
Authenticity
Confidentiality
Possession

- DAD
- <img width="1140" height="694" alt="image" src="https://github.com/user-attachments/assets/35a20178-4c8a-4e50-90c7-1960461deb4f" />
- Disclosure is the opposite of confidentiality. In other words, disclosure of confidential data would be an attack on confidentiality.
- Alteration is the opposite of Integrity. For example, the integrity of a cheque is indispensable.
- Destruction/Denial is the opposite of Availability.

- Security Models
- Bell-LaPadula Model
- The Biba Integrity Model
- The Clark-Wilson Model
- <img width="1800" height="615" alt="image" src="https://github.com/user-attachments/assets/95297483-3a2c-480a-af61-96413b520e0b" />

- Defence-in-Depth
- Defence-in-Depth refers to creating a security system of multiple levels; hence it is also called Multi-Level Security.

# ISO/IEC 19249
- The International Organization for Standardization (ISO) and the International Electrotechnical Commission (IEC) have created the ISO/IEC 19249
## Architecture Principle

These principles focus on **how a system is structured**.

| Principle             | Description                                                                        | Example                                      |
| --------------------- | ---------------------------------------------------------------------------------- | -------------------------------------------- |
| **Domain Separation** | Separate components into domains with distinct security attributes and privileges. | Kernel mode (Ring 0) and user mode (Ring 3). |
| **Layering**          | Organize systems into layers to enforce security at multiple levels.               | OSI model, Defence in Depth.                 |
| **Encapsulation**     | Hide internal implementation and restrict direct access to resources.              | Accessing a database through an API.         |
| **Redundancy**        | Duplicate critical resources to improve availability and integrity.                | RAID 5, dual power supplies.                 |
| **Virtualization**    | Create isolated virtual environments using shared physical hardware.               | Virtual machines, malware sandboxes.         |

## Design Principles

These principles focus on **how a system is designed to operate securely**.

| Principle                                      | Description                                                      | Example                                              |
| ---------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------- |
| **Least Privilege**                            | Grant only the permissions necessary to perform a task.          | Read-only access to a document.                      |
| **Attack Surface Minimisation**                | Remove unnecessary services, features and entry points.          | Disabling unused Linux services.                     |
| **Centralized Parameter Validation**           | Validate inputs through a common validation mechanism.           | Shared input validation library.                     |
| **Centralized General Security Services**      | Centralize security functions for consistent enforcement.        | Active Directory authentication.                     |
| **Preparing for Error and Exception Handling** | Handle failures securely without exposing sensitive information. | Firewall failing closed instead of allowing traffic. |

- Vulnerability: Vulnerable means susceptible to attack or damage. In information security, a vulnerability is a weakness.
- Threat: A threat is a potential danger associated with this weakness or vulnerability.
- Risk: The risk is concerned with the likelihood of a threat actor exploiting a vulnerability and the consequent impact on the business.
