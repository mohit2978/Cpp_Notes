

## Characters

**Characters cannot be converted to binary**

- Solution: Develop binary **codes** for each char
- Scheme - Character **Encoding**, **Decoding**
- Different than Encryption / Decryption

Characters are encode and decoded!!Integers are converted to binary !!

Encode/Decode is different from Encrypted/Decrypted, Encytion/Decryption has privacy concern but Encoding/Decoding has no privacy concern anyone who knows encoding scheme can encode/decode!!

Type of Encoding 

1. ASCII --> every character is encode with 8 bit , used in C , but in manay lanaguages we have more characters than 256.

so a commitee created UNICODE encoding scheme

2. Unicode (UTF-8,UTF-16,UTF-32)--> UTF-8 does not mean 8 bit is used ,it can have 32 but!!

> Note: standard ASCII really uses only **7** bits (128 characters, 0–127); the 8th bit gives 256 only in "extended ASCII" code pages, which differ between countries — another reason Unicode was needed. "UTF-8 can have 32 bit" = one character can take up to **4 bytes** (32 bits).

### Unicode

- Every character has a unique **code point value**
- A **code point value** is represented using **code units**
- 8, 16, 32 represents **code unit size**

(Code point = the number of the character, written `U+XXXX` in hex. UTF-8 code unit = 1 byte, UTF-16 = 2 bytes, UTF-32 = 4 bytes.)

### Character Encodings

**Encoding types**

- ASCII - **Fixed** width - 1 bytes per character
- UTF-8 - **Variable** width encoding (1/2/3/4 code units)
- UTF-16 - **Variable** width encoding (1/2 code units)
- UTF-32 - **Fixed** width - 4 bytes per character

![Encodings compared](images/01-encodings-compared.svg)

### Popularity

- **ASCII** - Only **256** chars can be represented
- **UTF-16** - Only **65,536** chars can be represented
- **UTF-32** - Lot of wastage

UTF-8 is mostly used as

### UTF-8

- Widely used in www, Linux, Windows
- For Latin characters - same as ASCII
- **1,44,697** characters can be represented

Latin Char means A,B, (English Alphabet)!!

> ⚠ Corrections:
> - UTF-16 is **not** limited to 65,536 — as the slide above says, it uses 1 **or 2** code units; characters above U+FFFF (like emoji) use 2 units called a *surrogate pair* (e.g. 🍎 = `D83C DF4E`). UTF-8, UTF-16 and UTF-32 can all represent the full Unicode range (U+0000 … U+10FFFF, 1,114,112 code points).
> - 1,44,697 is the number of characters **assigned** in Unicode 14.0 (the count grows with each version — ~150,000 today), not a limit of UTF-8.
> - "Lot of wastage" for UTF-32: plain English text takes 4× the space of UTF-8.

## UTF-8 Encoding

**Encoding**

- Variable width encoding
- A char may be represented by 1/2/3/4 bytes

| From | To | Byte 1 | Byte 2 | Byte 3 | Byte 4 | Expand till |
|---|---|---|---|---|---|---|
| 0 | 127 | `0xxx xxxx` | | | | 8 bits |
| 128 | 2047 | `110x xxxx` | `10xx xxxx` | | | 11 bits |
| 2048 | 65535 | `1110 xxxx` | `10xx xxxx` | `10xx xxxx` | | 16 bits |
| 65536 | 1114111 | `1111 0xxx` | `10xx xxxx` | `10xx xxxx` | `10xx xxxx` | 21 bits |

![UTF-8 table](images/02-utf8-table.svg)

(Count the `x`s: 7, 11, 16, 21 bits of the code point fit in 1, 2, 3, 4 bytes. For the first row the slide's "8 bits" is the whole byte — `0` + 7 data bits. The leading 1s of byte 1 tell how many bytes the character has; every following byte starts with `10`.)

Let us do Unicode some value!!

### Example 1 — '£' = 163

```
'£'  = 163
10100011                 Binary
00010100011              Expand
1100 0010  1010 0011     Build
```

Expanded to 11 bits!! by adding 3 extra zeroes in begining to make 11 bits , now split into 2 parts one of 5 bits and 2nd of 6 bits!!

in 1st part we have `110` fixed and 2nd part `10` fixed as suggested by commitee!!

→ `110` + `00010` = `11000010` (C2), `10` + `100011` = `10100011` (A3) → '£' = **C2 A3** in UTF-8.

![Encode £](images/03-encode-pound-dryrun.svg)

Let us see 3 byte example 

### Example 2 — '➡' = 65515

```
'➡' = 65515
1111111111101011                  Binary
1111 | 111111 | 101011            Expand (split 4 / 6 / 6)
1110 1111  10 111111  10 101011   Build
```

65515 is in the 2048–65535 row → 3 bytes, 16 bits (already 16 bits long, so no padding). Result: `11101111 10111111 10101011` = **EF BF AB**.

![Encode 65515](images/04-encode-arrow-dryrun.svg)

> Note: code point 65515 (U+FFEB) is actually the *halfwidth rightwards arrow* "￫"; the slide shows it as a ➡ arrow picture.

Let us do decoding!!

## UTF-8 Decoding

```
11110000 10011111 10001101 10001110        Input
11110 000 10 011111 10 001101 10 001110    Interpret
000011111001101001110                      Build
127822 (or 1F34E)
```

seeing `11110` we get to know it is of last set!!

→ last row of the table = 4 bytes. Drop the prefixes (`11110`, `10`, `10`, `10`), join the rest: `000` `011111` `001101` `001110` = `0 0001 1111 0011 0100 1110` = **0x1F34E = 127822** (🍎 red apple emoji).

![Decode 4 bytes](images/06-decode-4byte-dryrun.svg)

Let us see another example!!

### Example — mixed stream

```
00101011 11001111 10000000 00100001        Input
0 0101011 | 110 01111 10 000000 | 0 0100001    Interpret (1, 2, 1 bytes)
0101011     01111000000     0100001        Build
43          960             33
```

- `0…` → 1 byte → 43 = `'+'`
- `110…` + `10…` → 2 bytes → 960 = `'π'` (U+03C0)
- `0…` → 1 byte → 33 = `'!'`

So the 4 bytes are 3 characters: **`+π!`**.

![Decode mixed stream](images/07-decode-stream-dryrun.svg)

## Unicode in C++

```cpp
// Unicode value U+611B or decimal 24859
// translates to hexadecimal 3-byte sequence E6 84 9B
unsigned char eh[ ] = { 0xE6, 0x84, 0x9B, 0x0 } ;
string streh = "\xE6\x84\x9B" ;
cout << eh << endl ;
cout << streh << endl ;
cout << "\u611B" << endl ;
```

Output (each line): `愛` `愛` `愛`

All three send the same 3 bytes `E6 84 9B` to the terminal, which decodes them as UTF-8 → 愛.

![Encode 愛](images/05-encode-ai-dryrun.svg)

> Notes:
> - This works only when the terminal uses UTF-8 (Linux/macOS by default; on Windows run `chcp 65001` or set the console to UTF-8).
> - `"\u611B"` is turned into UTF-8 bytes by the compiler (g++ uses UTF-8 for narrow strings by default). C++ also has `u8"…"` (UTF-8), `u"…"` (UTF-16, `char16_t`), `U"…"` (UTF-32, `char32_t`) literals.
> - `streh.size( )` is **3** (bytes), not 1 — `std::string` counts bytes, not characters.
