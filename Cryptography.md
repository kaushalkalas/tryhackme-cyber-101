# Cryptography

- Insure secure communication
- Cryptography is used to protect confidentiality, integrity, and authenticity
- Payment Card Industry Data Security Standard (PCI DSS)
- laws and regulations that should be considered when handling medical records include HIPAA (Health Insurance Portability and Accountability Act) and HITECH (Health Information Technology for Economic and Clinical Health) in the USA
- GDPR (General Data Protection Regulation) in the EU, DPA (Data Protection Act) in the UK
- The two main categories of encryption are symmetric and asymmetric
- Symmetric - uses the same key to encrypt and decrypt
- Examples of symmetric encryption are DES (Data Encryption Standard), 3DES (Triple DES) and AES (Advanced Encryption Standard).
  1. DES was adopted as a standard in 1977 and uses a 56-bit key. With the advancement in computing power, in 1999, a DES key was successfully broken in less than 24 hours, motivating the shift to 3DES.
  2. 3DES is DES applied three times; consequently, the key size is 168 bits, though the effective security is 112 bits. 3DES was more of an ad-hoc solution when DES was no longer considered secure. 3DES was deprecated in 2019 and should be replaced by AES; however, it may still be found in some legacy systems.
  3. AES was adopted as a standard in 2001. Its key size can be 128, 192, or 256 bits.
- Asymmetric - uses a pair of keys, one to encrypt and the other to decrypt
- Examples are RSA, Diffie-Hellman, and Elliptic Curve cryptography (ECC)
- The building blocks of modern cryptography lie in mathematics. To demonstrate some basic algorithms, we will cover two mathematical operations that are used in various algorithms:
  1. XOR Operation
  2. Modulo Operation
 
- Authentication: You want to be sure you communicate with the right person, not someone else pretending.
- Authenticity: You can verify that the information comes from the claimed source.
- Integrity: You must ensure that no one changes the data you exchange.
- Confidentiality: You want to prevent an unauthorised party from eavesdropping on your conversations.

# RSA

- RSA is a public-key encryption algorithm that enables secure data transmission over insecure channels. With an insecure channel, we expect adversaries to eavesdrop on it.
- RSA is based on the mathematically difficult problem of factoring a large number. Multiplying two large prime numbers is a straightforward operation; however, finding the factors of a huge number takes much more computing power.

# Diffie-Hellman Key Exchange

- Suppose alice and bob they want to establish a shared key for symmetric cryptography but don’t want to use asymmetric cryptography for the key exchange. This is where the Diffie-Hellman Key Exchange comes in

<img width="1560" height="1180" alt="image" src="https://github.com/user-attachments/assets/e198bfec-4607-4be8-9ab1-673858499e51" />

# SSH

- The ~/.ssh folder is the default place to store these keys for OpenSSH

# PGP and GPG

- PGP stands for Pretty Good Privacy. It’s software that implements encryption for encrypting files, performing digital signing, and more. GnuPG or GPG is an open-source implementation of the OpenPGP standard.
- GPG is commonly used in email to protect the confidentiality of the email messages
