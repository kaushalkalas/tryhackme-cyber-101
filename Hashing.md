# Hashing

- A hash value is a fixed-size string or characters that is computed by a hash function
- A hash function takes an input of an arbitrary size and returns an output of fixed length, i.e., a hash value
- **Hash functions are different from encryption. There is no key, and it’s meant to be impossible (or computationally impractical) to go from the output back to the input**
- A hash collision is when two different inputs give the same output
- Password salting refers to adding a salt, i.e., a random value, to the password before it is hashed
- Hashcat uses the following basic syntax: hashcat -m <hash_type> -a <attack_mode> hashfile wordlist, where:

  1. -m <hash_type> specifies the hash-type in numeric format. For example, -m 1000 is for NTLM. Check the official documentation (man hashcat) and example page to find the hash type code to use.
  2. -a <attack_mode> specifies the attack-mode. For example, -a 0 is for straight, i.e., trying one password from the wordlist after the other.
  3. hashfile is the file containing the hash you want to crack.
  4. wordlist is the security word list you want to use in your attack.
 
- HMAC (Keyed-Hash Message Authentication Code) is a type of message authentication code (MAC) that uses a cryptographic hash function in combination with a secret key to verify the authenticity and integrity of data
- 
