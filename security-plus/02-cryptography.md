# Domain 1 (1.4): Cryptography

## Symmetric vs asymmetric
- **Symmetric:** one shared secret key. Fast, but sharing the key is the hard part.
- **Asymmetric:** a public key and a private key. Slower, but solves key sharing.
- Real systems use **both**: asymmetric to swap a key, symmetric to encrypt the data.
- **Key escrow:** a trusted copy of a key kept so data isn't lost if someone leaves.

## PKI and certificates
- **PKI:** the policies, people and tools that manage certificates and trust
- **Certificate Authority (CA):** trusted party that verifies identity and signs certificates
- **Digital certificate:** an **X.509** file with a public key and the CA's signature
- **CSR:** request you send to a CA containing your public key and details
- **Wildcard certificate:** covers many subdomains (`*.example.com`)
- **CRL:** list of revoked certificates. **OCSP:** live check of one certificate. **OCSP stapling** attaches the response to the TLS handshake so the browser doesn't have to ask
- **Web of trust:** people sign each other's keys instead of using a CA
- You're paying a CA to **verify identity**, not only to sign a file

## Encrypting data
- **At rest:** BitLocker/FileVault (whole disk), EFS (files in Windows)
- **Databases:** transparent encryption (whole database) or column-level (just sensitive fields, less slowdown)
- **In transit:** HTTPS, VPN (TLS for clients, IPsec for site-to-site)
- Algorithms are public; **the key is the secret**
- Longer keys and **key stretching** make brute force slower

## Key exchange
- **Out-of-band:** send the key another way (courier, phone). Safe but slow.
- **In-band:** exchange it over the network using crypto.
- A **session key** is a temporary symmetric key made per session and thrown away.
- Key exchange algorithms (such as Diffie-Hellman) let both sides build the same key without sending it.

## Hardware that protects keys
- **TPM:** chip in one device (disk encryption keys)
- **HSM:** shared hardware appliance for lots of keys and servers
- **Key management system:** central console that creates, rotates and logs keys
- **Secure enclave:** separate processor in a phone or computer for sensitive operations

## Hashing and digital signatures
- A **hash** is a one-way fingerprint of data. It is **not** encryption and can't be reversed.
- SHA-256 gives 64 hex characters. A tiny change in input gives a completely different hash.
- **Collision:** two inputs with the same hash. **MD5** has this problem, so don't use it.
- **Salt:** random text added to a password before hashing, which defeats **rainbow tables**.
- **Digital signature:** hash the message, encrypt the hash with the **private key**. Others verify with the **public key**. Gives integrity, authentication and non-repudiation.

## Obfuscation
Making data or code hard to read while it still works. Not the same as encryption (no key). Examples: code scrambling, data masking and tokenisation, hiding VPN traffic. Malware authors use it too.

## Blockchain
A shared ledger kept by many computers. Each block stores the previous block's hash, so changing old data breaks the chain and is easy to spot. Trade-offs: slow and expensive for some networks.


