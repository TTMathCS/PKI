# PKI (Public Key Infrastructure) Guide

## Table of Contents

* [PKI Introduction](#pki-introduction)
* [The Goal of Certificates and PKI: Bind Names to Public Keys](#the-goal-of-certificates-and-pki-bind-names-to-public-keys)
* [PKI Related Terms](#pki-related-terms)
* [MACs and Signatures Authenticate Data](#macs-and-signatures-authenticate-data)
* [What Can Key Pairs Do?](#what-can-key-pairs-do)
* [Certificate Formats](#certificate-formats)
* [X.509 Certificate Structure (V3 defined in RFC5280)](#x509-certificate-structure-v3-defined-in-rfc5280)
* [What is ASN.1 (Abstract Syntax Notation One)?](#what-is-asn1-abstract-syntax-notation-one)
* [Certificate Binary Formats](#certificate-binary-formats)
* [Public-Key Cryptography](#public-key-cryptography)
* [Cryptography FAQ](#cryptography-faq)
* [Choosing SSH Keys](#choosing-ssh-keys)
* [TrustStores and KeyStores](#truststores-and-keystores)
* [Commands to Create Self-Signed Certificate Chain](#commands-to-create-self-signed-certificate-chain)
* [Commands to Import Certificate into TrustStore (JKS format)](#commands-to-import-certificate-into-truststore-jks-format)
* [Commands to Import X.509 Certificate and Private Key into Java Keystore](#commands-to-import-x509-certificate-and-private-key-into-java-keystore)
* [Commands to View a Certificate File](#commands-to-view-a-certificate-file)
* [Commands to View/Export Certificate of Remote Server](#commands-to-viewexport-certificate-of-remote-server)

---

## PKI Introduction

There are many PKI terms and resources available on the web, but unfortunately, many of them can be confusing and there don't seem to be easy, simple answers. Below is an outline of what I've learned about PKI:

1. **What information** should be included in a certificate? X.509 defines what data can go into a certificate, but at a high level of metadata.
2. **What abstract format** should X.509 use? It's like when saving data - should I use JSON or YAML? ASN.1 defines the abstract layer format of X.509 objects.
3. **What binary format** should a certificate be saved in? You can use text files, Word documents, or Apple Pages to save documents, each saving the data with different binary formats. For certificates, popular formats are DER, PEM, PKCS#7, and PKCS#12.

The above is a summary of these terms and their relationships. If you're interested in learning more, please continue reading below.

**Reference Links:**

- [Everything you should know about certificates and PKI but are too afraid to ask](https://smallstep.com/blog/everything-pki/)
- [Understanding X.509 digital certificate thumbprints](https://morgansimonsen.wordpress.com/2013/04/16/understanding-x-509-digital-certificate-thumbprints/)

---

## The Goal of Certificates and PKI: Bind Names to Public Keys

The rest is just implementation details.

---

## PKI Related Terms

- entity
- identity
- identifier
- name
- claim
- subscriber (end entity)
- certificate authority (CA) - issuer
- leaf certificates
- root certificate
- intermediate certificate
- relying party

---

## MACs and Signatures Authenticate Data

**MAC** = Message Authentication Code

MACs and digital signatures are both used to authenticate data, but they work differently:
- MACs use symmetric keys (same key for creation and verification)
- Digital signatures use asymmetric keys (private key for signing, public key for verification)

---

## What Can Key Pairs Do?

- **Encrypt data** with a public key, which can only be decrypted by the corresponding private key
- **Sign data** with a private key, which can be verified by the corresponding public key

---

## Certificate Formats

- **X.509 v3** (PKIX described in RFC 5280) - used for HTTPS over TLS when certificates are used without additional qualification
- **SSH** - used for SSH key authentication
- **PGP** - used for email encryption and signing

---

## X.509 Certificate Structure (V3 defined in RFC5280)

X.509 is a certificate standard that defines which data should go into certificates. Certificates are essentially objects containing the name of servers, the name of who signed the certificates, the signature, and other information as listed below:

**Required Fields:**
- **Version number** - X.509 version (typically v3)
- **Serial number** - Unique identifier for the certificate
- **Signature Algorithm ID** - Algorithm used to sign the certificate
- **Issuer Name** - Distinguished name of the certificate authority
- **Validity period**
  - **Not Before** - Certificate valid start date
  - **Not After** - Certificate expiration date
- **Subject name** - Distinguished name of the certificate holder
- **Subject Public Key Info**
  - **Public Key Algorithm** - Algorithm used for the public key
  - **Subject Public Key** - The actual public key

**Optional Fields:**
- **Issuer Unique Identifier** - Optional unique ID for the issuer
- **Subject Unique Identifier** - Optional unique ID for the subject
- **Extensions** - Additional certificate attributes (v3 feature)
- **Certificate Signature Algorithm** - Algorithm used for certificate signature
- **Certificate Signature** - Digital signature of the certificate

**Commands to Check Website Certificates:**

```shell
# With SNI (Server Name Indication)
openssl s_client -showcerts -servername www.google.ca -connect www.google.ca:443 </dev/null \
| openssl x509 -inform pem -text

# Without SNI
openssl s_client -showcerts -connect www.google.ca:443 </dev/null \
| openssl x509 -inform pem -text

# Check all certificates in a PEM file
while openssl x509 -noout -text; do :; done < _.google.com.pem
```

---

## What is ASN.1 (Abstract Syntax Notation One)?

How should we write our certificates in a computer format? There are countless ways to format a document, and if we don't agree on one standard, then we will never be able to ask a computer to parse an X.509 certificate. ASN.1 tells you exactly how you should structure your object/certificate, similar to formats like JSON or YAML, but it doesn't define how they are saved as bits/bytes (those are defined by encoding formats like DER, PEM, PKCS#, etc.).

ASN.1 is the metadata definition that specifies what data needs to be included (mandatory or optional), but it doesn't define the actual storage format used for saving.

**Key Points about ASN.1:**

- **ASN** stands for **Abstract Syntax Notation** (the "1" stands for "One")
- ASN.1 is a notation for defining data types
- You can think of it like JSON for X.509, but it's actually more like Protocol Buffers, Thrift, or SQL DDL
- RFC 5280 uses ASN.1 to define an X.509 certificate as an object containing various information: names, keys, signatures, etc.

**Abstract Nature:**
ASN.1 is abstract in the sense that the standard doesn't specify how data should be represented as bits and bytes. For that, there are various encoding rules that specify concrete representations for ASN.1 data values. It's an additional abstraction layer that's supposed to be useful but can be complex.

**Encoding Rules:**
There are many encoding rules for ASN.1, but there's only one commonly used for X.509 certificates and other cryptographic data:
- **DER** (Distinguished Encoding Rules) - the most common
- **BER** (Basic Encoding Rules) - occasionally used but non-canonical

DER is a simple type-length-value encoding, but you don't need to worry about the details since libraries handle most of the complexity.

**Reference:** [Understanding X.509 digital certificate thumbprints](https://morgansimonsen.wordpress.com/2013/04/16/understanding-x-509-digital-certificate-thumbprints/)


---

## Certificate Binary Formats

Understanding the relationship between certificate standards:
- **X.509** defines what data goes into certificates
- **ASN.1** defines the abstract format it should have (like JSON or YAML)
- **Encoding formats** decide how to convert the certificate into bits and bytes (PEM, PKCS#7, DER, and PKCS#12)

### Common Certificate File Formats

**Reference:** [SSL Certificate File Extension Explanation](https://comodosslstore.com/resources/a-ssl-certificate-file-extension-explanation-pem-pkcs7-der-and-pkcs12/)

#### DER (Distinguished Encoding Rules)
- **Type:** Binary format
- **Content:** Can include certificates and private keys of all types
- **Extensions:** `.cer`, `.der`
- **Usage:** Primarily used for single certificates

#### PEM (Privacy Enhanced Mail)
- **Type:** Base64 encoded DER data
- **Extensions:** `.pem`, `.crt`, `.cer`, `.key`
- **Content:** A PEM file may contain server certificates, intermediate certificates (in `.crt` or `.cer` files), and private keys (in `.key` files)
- **Format markers:**
  - **Certificate:** `-----BEGIN CERTIFICATE-----` ... `-----END CERTIFICATE-----`
  - **Private key:** `-----BEGIN PRIVATE KEY-----` ... `-----END PRIVATE KEY-----`
  - **CSR:** `-----BEGIN CERTIFICATE REQUEST-----` ... `-----END CERTIFICATE REQUEST-----`

#### P7B/PKCS#7
- **Type:** Base64 ASCII encoded
- **Extensions:** `.p7b`, `.p7c`
- **Content:** Only certificates (no private keys)
- **Usage:** Contains certificates and certificate chains only
- **Format markers:** `-----BEGIN PKCS7-----` ... `-----END PKCS7-----`
- **Platforms:** Commonly used by Microsoft Windows and Java Tomcat

#### PFX/P12/PKCS#12
- **Type:** Binary format (password-protected)
- **Extensions:** `.pfx`, `.p12`
- **Content:** Server certificate, intermediate certificate, and private key in a single file
- **Usage:** Personal Information Exchange format
- **Platforms:** Typically used on Windows platforms for importing/exporting certificates and private keys

### Other ASN.1 Encoding Rules
- Basic Encoding Rules (BER)
- Canonical Encoding Rules (CER)
- XML Encoding Rules (XER)
- Canonical XML Encoding Rules (CXER)
- Extended XML Encoding Rules (E-XER)
- Packed Encoding Rules (PER, unaligned: UPER, canonical: CPER)
- Generic String Encoding Rules (GSER)

---

## Public-Key Cryptography

**Reference:** [Public-key cryptography - Wikipedia](https://en.wikipedia.org/wiki/Public-key_cryptography)

### Modern Cryptography at a Glance

New to this? Read this part first, then
[P-256 and Elliptic Curves, Step by Step](P-256.md), which builds the most
common modern algorithm from scratch with numbers you can check by hand.

**Three jobs.** Almost everything in modern cryptography does one of these:

| Job | The question it answers | Where to read more |
|---|---|---|
| Keep it secret | Can anyone else read this? | [AES](AES.md) or [ChaCha20-Poly1305](ChaCha20-Poly1305.md), with a key agreed by [ECDH](P-256.md#10-key-exchange-ecdh), [X25519](X25519.md) or ML-KEM |
| Prove who sent it | Did this really come from them? | Signatures: [ECDSA](ECDSA.md) on P-256, [Ed25519](Ed25519.md), [RSA](RSA.md), ML-DSA. Certificates (the PKI half of this guide) tie a name to a public key. |
| Check nothing changed | Is this exactly what was sent? | [SHA](SHA.md) hashes, [HMAC](HMAC.md), and the tag built into AES-GCM |

**Two kinds of keys.**

- **Symmetric:** one shared key both locks and unlocks, like a house key you
  copy for a friend. It is very fast, but it has one problem: how do two
  strangers on the internet get the same key without anyone else seeing it?
- **Public-key (asymmetric):** a pair of keys. The **public key** can be shown
  to the world; the **private key** never leaves its owner. It solves the
  stranger problem, but it is much slower, so it is used only to agree on a
  symmetric key and to sign things.

**The trapdoor idea.** Every public-key system rests on a **trapdoor (one-way)
function**: a calculation that is easy to do and practically impossible to
undo. Think of mixing two paints: stirring is easy, un-mixing is impossible.
Your private key is the secret input, your public key is the output, and the
trapdoor is why publishing the output is safe.

| Family | Easy direction | Hard to undo |
|---|---|---|
| [RSA](RSA.md) | multiply two huge primes | split the product back into the primes |
| [Diffie-Hellman](Diffie-Hellman.md), [DSA](DSA.md) | raise a number to a power on a "clock" (mod p) | find the power |
| Elliptic curves: [P-256](P-256.md), [X25519](X25519.md), [Ed25519](Ed25519.md) | jump k times along a curve from a fixed point | count the jumps |
| [Post-quantum](Post-Quantum-Cryptography.md): ML-KEM, ML-DSA | mix a secret into many equations with small random errors | remove the errors |

**How they work together in one HTTPS connection** (TLS 1.3):

1. **Agree on a secret.** Browser and server do an elliptic-curve key exchange
   ([X25519](X25519.md) or [P-256](P-256.md#p-256-inside-one-https-connection)),
   increasingly combined with ML-KEM so it also resists future quantum computers.
2. **Turn it into keys.** [HKDF](Key-Derivation-and-Password-Hashing.md) turns
   the shared secret into [AES-GCM](AES.md) or
   [ChaCha20-Poly1305](ChaCha20-Poly1305.md) keys.
3. **Prove the server is real.** The server sends its certificate and signs the
   conversation with its private key (usually [ECDSA](ECDSA.md) on P-256, or
   [RSA](RSA.md)). Your browser checks the certificate chain up to a
   root it trusts: that is the PKI described in the first half of this guide.
4. **Send the data.** Everything after that is encrypted and tagged, so it can
   be neither read nor changed on the way.

**Suggested reading order:** [P-256, Step by Step](P-256.md) →
[Diffie-Hellman](Diffie-Hellman.md) → [ECDSA](ECDSA.md) → [X25519](X25519.md)
and [Ed25519](Ed25519.md) → [RSA](RSA.md) →
[Post-Quantum Cryptography](Post-Quantum-Cryptography.md) →
[Cryptography FAQ](Cryptography-FAQ.md).

### Public-Key (Asymmetric)

Different keys for the two directions: a public key anyone can use, a private key you keep.

- **[RSA](RSA.md)** - factoring-based encryption and signatures; the classic, still common in certificates
- **[DSA](DSA.md)** - discrete-log signatures; legacy, deprecated by NIST in 2023, kept for reference
- **[Diffie-Hellman](Diffie-Hellman.md)** - the original key exchange over finite fields
- **[P-256 and Elliptic Curves, Step by Step](P-256.md)** - start here for elliptic curves: pictures, a toy curve you can check by hand, then the real P-256 numbers
- **[ECDSA](ECDSA.md)** - elliptic-curve signatures; small keys, used in TLS and Bitcoin
- **[Ed25519](Ed25519.md)** - modern elliptic-curve signatures; fast, deterministic, hard to misuse
- **[X25519](X25519.md)** - modern elliptic-curve key exchange; the TLS 1.3 and SSH default

ECDSA, Ed25519, and X25519 are all elliptic-curve schemes — the same family of math, split between signing and key exchange.

### Symmetric

One shared key, fast enough for bulk data.

- **[AES](AES.md)** - the standard block cipher; use the AES-GCM authenticated mode
- **[ChaCha20-Poly1305](ChaCha20-Poly1305.md)** - fast software authenticated cipher; the AES-GCM alternative

### Hashing and Authentication

- **[SHA](SHA.md)** - hash family (SHA-256, SHA-3); fingerprints and integrity
- **[HMAC](HMAC.md)** - keyed hash; proves a message came from a holder of the secret

### Turning Secrets into Keys

- **[Key Derivation and Password Hashing](Key-Derivation-and-Password-Hashing.md)** - Argon2/scrypt/bcrypt/PBKDF2 for passwords, HKDF for session keys

### Post-Quantum

- **[Post-Quantum Cryptography](Post-Quantum-Cryptography.md)** - ML-KEM and ML-DSA, the quantum-resistant replacements for RSA and ECC

### Prime Number Tools

RSA and DSA need large random primes; these find and test them.

- **[Sieve of Eratosthenes](Sieve-of-Eratosthenes.md)** - ancient algorithm for listing small primes
- **[Miller-Rabin Primality Test](Miller-Rabin-Primality-Test.md)** - fast probabilistic primality test (the practical workhorse)
- **[Baillie-PSW Primality Test](Baillie-PSW-Primality-Test.md)** - strong probabilistic test with no known counterexamples
- **[Pocklington Primality Test](Pocklington-Primality-Test.md)** - deterministic proof for numbers of special form
- **[Mersenne Primes](Mersenne-Primes.md)** - primes of the form 2^p − 1
- **[Fermat Primes](Fermat-Primes.md)** - primes of the form 2^(2^n) + 1

---

## Cryptography FAQ

Generic questions that span the algorithms above (brute force, precomputation, rainbow tables, and why they fail):

- **[Cryptography FAQ](Cryptography-FAQ.md)**

---

## Choosing SSH Keys

Which key type to generate for GitHub, Bitbucket, and SSH logins — short answer, Ed25519:

- **[SSH Keys](SSH-Keys.md)**

---

## TrustStores and KeyStores

TrustStores and KeyStores are primarily used in Java applications. They can be JKS (Java KeyStore) or PKCS#12 keystore types.

### KeyStore
A KeyStore consists of a database containing:
- A private key and its associated certificate, OR
- An associated certificate chain
- The certificate chain includes the client certificate and one or more Certification Authority (CA) certificates

### TrustStore  
A TrustStore contains only certificates trusted by the client (hence "trust" store):
- These are typically CA root certificates
- Usually self-signed certificates
- Used to verify the authenticity of certificates presented by other parties

**Reference:** [KeyStores and TrustStores - IBM Documentation](https://www.ibm.com/docs/ro/zos-connect/zosconnect/3.0?topic=connect-keystores-truststores)

---

## Commands to Create Self-Signed Certificate Chain

```shell
# Create certificates for root CA
openssl genrsa -out root.key 2048
openssl req -x509 -sha256 -nodes -extensions v3_ca -key root.key \
  -subj "/C=CA/ST=ON/O=HelloWorld/CN=root.example.com" -days 3650 -out root.crt

# Create certificates for intermediate CA
openssl genrsa -out intermediate.key 2048
openssl req -new -sha256 -nodes -key intermediate.key \
  -subj "/C=CA/ST=ON/O=HelloWorld/CN=intermediate.example.com" -out intermediate.csr
openssl x509 -req -extensions v3_ca -in intermediate.csr -CA root.crt -CAkey root.key \
  -CAcreateserial -out intermediate.crt -days 500 -sha256

# Create certificates for end user
openssl genrsa -out enduser.key 2048
openssl req -new -sha256 -nodes -key enduser.key \
  -subj "/C=CA/ST=ON/O=HelloWorld/CN=enduser.example.com" -out enduser.csr
openssl x509 -req -in enduser.csr -CA intermediate.crt -CAkey intermediate.key \
  -CAcreateserial -out enduser.crt -days 500 -sha256

# Verify certificate chain
openssl verify -CAfile <(cat intermediate.crt root.crt) enduser.crt
openssl verify -CAfile <(cat root.crt intermediate.crt) enduser.crt
```

---

## Commands to Import Certificate into TrustStore (JKS format)

```shell
# Import certificate into existing Java truststore
# The "keytool -importcert" command can read certificates in both PEM and DER formats
keytool -importcert -file <openssl_crt.pem> -keystore <jks-file-name.jks> \
  -storepass jkspass -alias <alias-name> -keypass <keypass>

keytool -trustcacerts -keystore "/jdk/jre/lib/security/cacerts" -storepass changeit \
  -importcert -alias testalias -file "/opt/ssl/test.crt"

# Create new truststore and import the certificate
keytool -import -alias testalias -file test.crt -keypass keypass \
  -keystore test.jks -storepass test@123
```

---

## Commands to Import X.509 Certificate and Private Key into Java Keystore

Surprisingly, keytool does not provide basic functionality for importing private keys to keystores. You can use this workaround by merging a PKCS#12 file with a private key into a keystore:

```shell
# Step 1: Convert the X.509 certificate and key to a PKCS#12 file
# Note: Make sure to set a password on the PKCS#12 file to avoid null pointer exceptions
openssl pkcs12 -export -in server.crt -inkey server.key -out server.p12 \
  -name [some-alias] -CAfile ca.crt -caname root

# Step 2: Convert the PKCS#12 file to a Java keystore
keytool -importkeystore \
  -deststorepass [changeit] -destkeypass [changeit] -destkeystore server.keystore \
  -srckeystore server.p12 -srcstoretype PKCS12 -srcstorepass some-password \
  -alias [some-alias]
```

---

## Commands to View a Certificate File

```shell
# View the contents of a PEM certificate
openssl x509 -in certificate.crt -text -noout
openssl x509 -inform pem -noout -text -in 'cerfile.cer'
openssl x509 -inform der -noout -text -in 'cerfile.cer'
keytool -printcert -file certificate.pem

# Windows
certutil -dump C:\path\certfile.cer

# Display all certificates in a PEM bundle file
while openssl x509 -noout -text; do :; done < cert-bundle.pem

# View the contents of a DER format certificate
openssl x509 -inform der -in CERTIFICATE.der -text -noout

# List items in truststore/keystore
keytool -v -list -keystore /path/to/keystore
keytool -list -keystore /path/to/keystore -alias foo
```

---

## Commands to View/Export Certificate of Remote Server

```shell
# View certificate of a remote server
echo | openssl s_client -showcerts -servername gnupg.org -connect gnupg.org:443 2>/dev/null \
  | openssl x509 -inform pem -noout -text

# Shows the certificate chain with detailed information
keytool -printcert -sslserver $host[:$port]

# Export remote server certificate
curl --insecure -vvI https://www.example.com 2>&1 \
  | awk 'BEGIN { cert=0 } /^\* SSL connection/ { cert=1 } /^\*/ { if (cert) print }'

openssl s_client -showcerts -connect host.name.com:443 -servername host.name.com </dev/null \
  | sed -ne '/-BEGIN CERTIFICATE-/,/-END CERTIFICATE-/p' > host.name.com.pem

# Convert to DER format for desktop use
openssl x509 -inform PEM -in host.name.com.pem -outform DER -out host.name.com.cer
```
