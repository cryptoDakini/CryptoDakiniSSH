# CryptoDakiniSSH

### Pure Post-Quantum Secure Shell

**A dedicated SSH client and server distribution focused on pure post-quantum cryptography — not hybrid classical/post-quantum cryptography.**

CryptoDakiniSSH brings post-quantum SSH access to Windows and Debian/Ubuntu Linux through dedicated command-line tools, server installation packages, and straightforward installation guides.

The project aims to move beyond traditional public-key cryptography and hybrid transition configurations by using post-quantum cryptographic algorithms for its supported SSH identity and key-exchange mechanisms.

---

## Core philosophy

**Pure post-quantum cryptography. No classical/PQ hybrid combinations.**

CryptoDakiniSSH is designed around post-quantum cryptographic algorithms rather than combining a conventional classical asymmetric algorithm with a post-quantum algorithm in a hybrid construction.

The goal is to provide a dedicated post-quantum SSH environment for both client and server authentication and secure remote administration.

Post-quantum cryptography is based on mathematical problems believed to resist attacks from both classical and sufficiently capable quantum computers. It does not require users to own or connect to a quantum computer.

## Features

### 1. Windows post-quantum SSH client

CryptoDakiniSSH includes a Windows command-line bundle with dedicated commands:

- **`cdkeygen`** — Generate post-quantum SSH key pairs.
- **`cdssh`** — Connect to remote SSH servers using the CryptoDakiniSSH client.
- Dedicated CryptoDakiniSSH key naming.
- Passphrase-protected private keys.
- Windows-ready command bundle.
- No need to manually build the SSH client from source on Windows.

The objective is to make post-quantum SSH accessible through familiar Windows Command Prompt and PowerShell workflows.

### 2. Post-quantum SSH keys

CryptoDakiniSSH supports ML-DSA-65 SSH identity keys.

ML-DSA is a standardized post-quantum digital signature algorithm designed to resist attacks from quantum computers.

Users can generate their own key pairs and install the public key on their remote server.

**Private keys should remain on the user's own computer. Never share private keys with anyone.**

### 3. Debian and Ubuntu SSH server

The project provides a Debian/Ubuntu AMD64 server installation package.

The server package is designed to simplify deployment of the CryptoDakiniSSH server environment without requiring users to manually compile and configure every component.

The installation guide explains how to install the package, configure SSH access, and connect using the Windows client.

### 4. Independent client and server deployment

CryptoDakiniSSH provides separate components for:

- Windows client installation.
- Post-quantum key generation.
- Debian/Ubuntu server installation.
- Public-key authentication setup.
- Remote SSH connections.

This allows users to prepare their client and server independently.

### 5. Command-line workflow

The project is designed to keep SSH administration simple.

Generate a key pair:

```cmd
cdkeygen
```

Connect to a server:

```cmd
cdssh root@SERVER_IP
```

Install the public key on the server using the installation instructions supplied with the distribution.

---

## Cryptographic direction

CryptoDakiniSSH focuses on post-quantum cryptography, including:

- **ML-DSA-65:** Post-quantum digital signatures and SSH identity keys.
- **Post-quantum key exchange:** Intended to use pure post-quantum key exchange rather than a classical/PQ hybrid construction.
- **SSH transport protection:** Secure encrypted communication between client and server.

The exact algorithms negotiated depend on the installed build and server configuration. Users should verify the negotiated key-exchange and authentication algorithms rather than assuming that an ML-DSA identity key alone makes every part of an SSH connection post-quantum.

## Downloads

Official project repository:

https://github.com/cryptoDakini/CryptoDakiniSSH

### Available distribution packages

- **Windows client:** CryptoDakiniSSH Windows command bundle.
- **Debian/Ubuntu server:** AMD64 `.deb` installation package.
- **Installation documentation:** Step-by-step installation guide.

Visit the Releases page for the downloadable packages:

https://github.com/cryptoDakini/CryptoDakiniSSH/releases

## Installation overview

### Windows

1. Download the Windows client ZIP from Releases.
2. Extract the archive.
3. Follow the Windows installation guide.
4. Generate a post-quantum key pair using `cdkeygen`.
5. Install the public key on your server.
6. Connect using `cdssh`.

### Debian / Ubuntu

1. Download the Debian server package.
2. Transfer the package to your Linux server.
3. Install the `.deb` package using the instructions in the guide.
4. Configure the server and install your public key.
5. Connect from Windows using `cdssh`.

Refer to the installation guide for the exact commands and configuration requirements.

---

## Project goals

CryptoDakiniSSH aims to:

- Make pure post-quantum SSH practical and accessible.
- Provide a dedicated Windows post-quantum SSH client.
- Simplify post-quantum key generation and authentication.
- Provide a straightforward Debian/Ubuntu server distribution.
- Reduce dependence on classical asymmetric cryptography in supported SSH operations.
- Make installation and everyday SSH administration easier.

## Important security information

Post-quantum cryptography is an evolving field. Algorithm selection, implementation quality, protocol integration, and secure configuration all matter.

A post-quantum key type does not automatically guarantee that every SSH operation uses post-quantum cryptography.

Always verify the actual negotiated algorithms and test compatibility between client and server versions before production deployment.

Keep private keys protected, use strong passphrases, and maintain a separate recovery method for server access.

## Upstream acknowledgements

CryptoDakiniSSH builds upon upstream SSH and post-quantum cryptography work, including the Open Quantum Safe OpenSSH project.

Third-party software remains subject to its respective copyright notices and license terms. See the included distribution and upstream license notices.

## Project

**CryptoDakiniSSH**

Created and maintained by **cryptoDakini**.

Official repository:

https://github.com/cryptoDakini/CryptoDakiniSSH

**Pure Post-Quantum SSH.**
