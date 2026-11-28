# CipherBeast-CPP

A **C++ command-line Caesar cipher demonstration** built as a practical application of C++ fundamentals to explore basic encryption and decryption concepts.

---

## Overview

`CipherBeast-CPP` implements the classical **Caesar cipher** in standard C++. It demonstrates how a shift-based substitution cipher transforms plaintext into ciphertext and reverses the process using an integer shift key.

## How the Caesar Cipher Works

The Caesar cipher is a monoalphabetic substitution cipher that shifts each alphabetical letter by a fixed number of positions (`key`) in the 26-letter English alphabet:

- **Encryption:** Shifts each letter forward by `key` positions modulo 26:
  `E(x) = (x + key) mod 26`
- **Decryption:** Shifts each letter backward by `key` positions modulo 26:
  `D(x) = (x - key + 26) mod 26`

## Key Input & Example

- **Key Input:** Provide an integer shift value (for example, `3`; keys larger than `26` wrap around modulo `26`).
- **Worked Example (Key = `3`):**
  - **Plaintext:** `HELLO WORLD`
  - **Encrypted Ciphertext:** `KHOOR ZRUOG`
  - **Decrypted Output (Key = `3`):** `HELLO WORLD`

*(Check `main.cpp` for the exact interactive menu prompts and whether punctuation/spaces remain unchanged.)*

## Compiler Requirements

- A standard C++ compiler supporting **C++11 or later** (such as `g++`, `clang++`, or MSVC).
- No external libraries or third-party dependencies are required.

## Build & Execution

1. **Clone the repository:**
   ```bash
   git clone https://github.com/knockout23486/CipherBeast-CPP.git
   cd CipherBeast-CPP
   ```

2. **Compile `main.cpp`:**
   ```bash
   g++ -std=c++17 -O2 main.cpp -o cipherbeast
   ```
   *(On Windows with MinGW, use `g++ -std=c++17 -O2 main.cpp -o cipherbeast.exe`.)*

3. **Run the executable:**
   ```bash
   ./cipherbeast
   ```
   *(On Windows: `cipherbeast.exe`)*

## Project Structure

```text
CipherBeast-CPP/
├── main.cpp      # C++ Caesar cipher encryption and decryption source code
└── README.md     # Project documentation
```

## Cryptographic Security Warning

- **Educational Use Only:** The Caesar cipher has only **25 non-trivial shift keys** and can be broken instantly via brute force or frequency analysis.
- **Do Not Use for Real Security:** Never use this program to protect passwords, personal data, private messages, or production files. It does **not** implement modern cryptography such as AES, ChaCha20, or RSA.
- For real-world encryption, always use audited cryptographic libraries such as OpenSSL or libsodium.

