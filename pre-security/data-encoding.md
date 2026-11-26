# Data Encoding — TryHackMe

Room: [Data Encoding](https://tryhackme.com/room/dataencoding)

How a computer turns characters into bytes, from ASCII to Unicode and UTF-8.

The word `TryHackMe` plus a newline, saved as ASCII, looks like this:

```
binary: 01010100 01110010 01111001 01001000 01100001 01100011 01101011 01001101 01100101 00001010
hex:    54 72 79 48 61 63 6b 4d 65 0a
octal:  124 162 171 110 141 143 153 115 145 012
```

## What I learned

- **ASCII** only uses 7 bits (128 characters), enough for English but not for letters like ñ, ü or ç.
- Using the 8th bit gives 128 more characters, but not enough for every European language, so the **ISO-8859** family split them into several tables: **Latin-1** for Western Europe (Spanish, French, German, Nordic…) and **Latin-2** for Central and Eastern Europe (Polish, Czech, Hungarian…).
- The problem with that approach: sender and receiver must use the *same* table, or the text arrives broken.
- **Unicode** fixes it by giving every character of every writing system its own code point, so I no longer have to pick an encoding per language. UTF-8 is the usual way of storing those code points as bytes.

<img width="216" height="175" alt="Room completed" src="https://github.com/user-attachments/assets/0ca7c936-39b1-435b-b709-3806614b8445" />
