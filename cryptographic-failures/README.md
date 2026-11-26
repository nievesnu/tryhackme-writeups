# [Cryptographic Failures](https://tryhackme.com/module/cryptofailures) — TryHackMe module *(in progress)*

This module moves from "how encryption works" to "how it breaks". The idea is that encryption is rarely defeated by brute force: it fails because of how it is used, through weak keys, a bad cipher mode, predictable random numbers or a hash used where a MAC was needed. Each room takes one of those mistakes and exploits it in a realistic app, then looks at how to fix it.

| Room | Weakness | Status |
|---|---|---|
| [Breaking Crypto the Simple Way](https://tryhackme.com/room/breakingcryptothesimpleway) | Common, easy-to-spot crypto mistakes | ✅ [My notes](breaking-crypto.md) |
| [Insecure Randomness](https://tryhackme.com/room/insecurerandomness) | Predictable random number generators | Free room, pending |
| [Attacking ECB Oracles](https://tryhackme.com/room/attackingecboracles) | ECB mode leaks patterns in the plaintext | Subscriber room |
| [Padding Oracles](https://tryhackme.com/room/paddingoracles) | Recovering plaintext from padding error messages | Subscriber room |
| [Length Extension Attacks](https://tryhackme.com/room/lengthextensionattacks) | Appending data to a hashed message without the secret | Subscriber room |
