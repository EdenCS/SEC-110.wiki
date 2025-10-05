CIA & NR
- Confidentiality: Encryption/decryption algorithms
- Integrity: Hash functions.
- Authenticity: Digital signatures & digital certificates.
- Non-Repudiation: Digital signatures, digital certificates.

Cryptographic Hash Functions
- A cryptographic hash function is a hash function that is considered practically impossible to invert or find collisions (i.e. two messages with the same hash value).
- Collision resistant: Impossible to find two inputs that have the same hash value.
- Efficiency: Fast, and simple to compute on hardware and software
- Pseudorandomness: The outputs pass tests designed to detect not truly random, but imitating randomness known as pseudorandomness.

Utilizing Hash Functions
- Digital Signatures: When you sign messages digitally, the hash value of the message is encrypted instead of the message itself. This allows messages of arbitrary lengths to be signed.
- File signature: Related to virus detection, hashes serve as a fingerprint or signature for a file. You can differentiate between one Notepad.exe from another. Hashes are used to verify downloaded files.
- ntrusion/Virus Detection: A change in the hash value of a file may indicate an intrusion or a virus.
- Pseudorandom number generator: One of the required properties of a cryptographic function is that the output has to pass pseudorandomness tests.
- File synchronization: Whether to upload a file or not for synchronization (for example with cloud storage) can be determined by checking the hash value of the file has changed or not since the last update

Hash Algorithms
- MD4: 128 bit digests; used in TLS certificates
- MD5: Similar to MD4; security severely compromised, so not suitable for cryptographic use.
- SHA-1: Designed by NSA, Published by NIST in 1993 as Federal Info. Processing Standard 
- SHA-2: Designed by NSA, Published by NIST in 2001 as Federal Info. Processing Standard

Salting
- Another technique used for securing hash functions is the practice of salting.
- The idea of Cryptographic Salt is to add a string of random characters to a password before it is hashed and stored to create an extra layer of randomness.

Steganography
- Steganography is the practice of concealing information within another message or physical object to avoid detection.

