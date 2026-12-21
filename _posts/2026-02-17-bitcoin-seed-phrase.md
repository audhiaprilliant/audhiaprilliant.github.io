---
layout: post
title:  "Bitcoin Seed Phrases: From Random Bits to 12 Words"
subtitle: "How BIP-39 works, step by step, with Python you can run"
author: audhi
categories: [ project ]
tags: [ bitcoin, cryptography, python ]
math: true
---
A Bitcoin wallet is not a bank account. It is a secret number. If you know the number, you can spend the coins. If you lose it, nobody can give it back to you. There is no "forgot password" button.

In the early days, a wallet was a file with many random secret keys inside. You had to back up the file again and again, because each new address came from a new key. If your last backup was old, the money sent to your newest addresses was gone with your computer.

The fix came in two steps. **BIP-32** (2012) made it possible to create all keys from *one* master secret. **BIP-39** (2013) gave us a way to write that master secret as a list of ordinary words, so a human can copy it on paper. That list is the seed phrase, or recovery phrase.

In this post, I want to open the box. How does a computer turn random bits into 12 words? Why can you not pick the last word freely? And how do those words become keys? Everything below comes with code that I ran, and the outputs are real.

> **Safety note.** All examples here use public test values from the BIP-39 specification. Never use a seed phrase that you saw in an article, a video or a website, and never type your real phrase into a website or an app that you do not fully trust. Real wallets should be created on a hardware wallet or in well-known software, ideally offline.

### The big picture

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/seedphrase-pipeline.png" alt="Pipeline: random entropy, add checksum, split in 11-bit groups, words, PBKDF2, seed, master key" />
  <figcaption>Figure 1: From random bits to a master key. The first four boxes are the "words" part.</figcaption>
</figure>

There are only a few steps:

1. Make a random number (the **entropy**), for example 128 bits.
2. Add a short **checksum** at the end.
3. Cut the result into pieces of 11 bits.
4. Use each piece as a number from 0 to 2047 and look up a word in a fixed list of 2,048 words.

The words are not the key itself. They are a readable form of the entropy. To get the real key, a second process turns the words into a 512-bit **seed**, and then into a master key. I will show both parts.

### Step 1: a random number

For a 12-word phrase, you need 128 bits of randomness. That is 16 random bytes, and the number of possible values is

$$
2^{128} \approx 3.4 \times 10^{38}
$$

You cannot search a space that large. But this only works if the number is *really* random. In Python, the right tool is the `secrets` module, which asks the operating system for secure random bytes:

```python
import secrets
entropy = secrets.token_bytes(16)   # 16 bytes = 128 bits
```

There are other honest ways. You can roll a die: one roll gives about 2.58 bits, so 128 bits needs about 50 rolls (and 256 bits needs about 100). It is slow, but nobody else can control it.

And here is how *not* to do it. Python's normal `random` module is designed for games and simulations, not for secrets. It can be predicted. A worse idea is to seed it with the clock, like `random.seed(int(time.time()))`. A year has 31,536,000 seconds, which is only about 2²⁵ possible seeds. A computer can try all of them in a short time, and it does not matter that the phrase "looks" random.

This is not just theory. In 2013, a flaw in the random number generator on Android phones let attackers steal bitcoin from some wallets. In 2023, the "Milk Sad" bug showed the same lesson again: a wallet tool used a weak generator with only 32 bits of seed, and many wallets were emptied. The lesson is that the *source of randomness* matters more than anything else in this post.

### Step 2: the checksum

Now we add a few extra bits for error checking. The rule is:

$$
CS = \frac{ENT}{32}, \qquad MS = \frac{ENT + CS}{11}
$$

Here $$ENT$$ is the number of entropy bits, $$CS$$ is the number of checksum bits, and $$MS$$ is the number of words. The checksum itself is the **first $$CS$$ bits of the SHA-256 hash** of the entropy.

| Entropy (bits) | Checksum (bits) | Total (bits) | Words |
|---|---|---|---|
| 128 | 4 | 132 | 12 |
| 160 | 5 | 165 | 15 |
| 192 | 6 | 198 | 18 |
| 224 | 7 | 231 | 21 |
| 256 | 8 | 264 | 24 |

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/seedphrase-entropy-checksum.png" alt="Stacked bar chart of entropy and checksum bits for 12, 15, 18, 21 and 24 words" />
  <figcaption>Figure 2: More words means more entropy bits. The checksum is always a small part, one bit for every 32 bits of entropy.</figcaption>
</figure>

Every row works because the total is a multiple of 11. For example, 132 / 11 = 12 words, and 264 / 11 = 24 words. This is also why the allowed sizes are not random: the numbers were chosen so that nothing is left over.

### Step 3: bits to words

The word list has exactly 2,048 words, and $$2048 = 2^{11}$$. So 11 bits can point to exactly one word: the 11-bit number is the position in the list, starting from 0. You can [download the official English list](https://github.com/bitcoin/bips/blob/master/bip-0039/english.txt). It has a nice feature: the first four letters of every word are enough to know which word it is.

Let me do a full example by hand. I will use a public test value from the BIP-39 specification: 16 bytes, all equal to `7f`. In binary, `7f` is `01111111`, so the entropy is that pattern 16 times.

1. **Hash it.** The SHA-256 hash of these 16 bytes starts with `87` in hexadecimal.
2. **Take 4 bits.** The first hex digit is `8`, which is `1000` in binary. This is our checksum.
3. **Join and cut.** 128 entropy bits + 4 checksum bits = 132 bits, cut into 12 pieces of 11 bits.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/seedphrase-bit-layout.png" alt="Grid of 132 bits in 12 columns of 11 bits, with the last 4 bits in orange as the checksum, and the index and word under each column" />
  <figcaption>Figure 3: The 132 bits of the example. Each column is one word. The four orange bits are the checksum, and they sit in the last word.</figcaption>
</figure>

For the first column, the bits are `01111111011`. As a decimal number, this is 1019, and word number 1019 in the list is `legal`. Doing this for every column gives:

| # | Bits | Index | Word |
|---|---|---|---|
| 1 | 01111111011 | 1019 | legal |
| 2 | 11111011111 | 2015 | winner |
| 3 | 11011111110 | 1790 | thank |
| 4 | 11111110111 | 2039 | year |
| 5 | 11110111111 | 1983 | wave |
| 6 | 10111111101 | 1533 | sausage |
| 7 | 11111101111 | 2031 | worth |
| 8 | 11101111111 | 1919 | useful |
| 9 | 01111111011 | 1019 | legal |
| 10 | 11111011111 | 2015 | winner |
| 11 | 11011111110 | 1790 | thank |
| 12 | 11111111000 | 2040 | yellow |

The last row is the interesting one. The first 7 bits (`1111111`) still belong to the entropy, and the last 4 bits (`1000`) are the checksum we just calculated. Keep this in mind for later.

Here is the same process in Python. It matches the official test vector:

```python
import hashlib

WORDS = open("english.txt").read().split()   # the 2,048 BIP-39 English words


def to_bits(data: bytes, length: int) -> str:
    return bin(int.from_bytes(data, "big"))[2:].zfill(length)


def entropy_to_words(entropy: bytes) -> list[str]:
    ent_bits = len(entropy) * 8                       # 128, 160, 192, 224 or 256
    cs_bits = ent_bits // 32                          # checksum length

    bits = to_bits(entropy, ent_bits)
    checksum = to_bits(hashlib.sha256(entropy).digest(), 256)[:cs_bits]

    all_bits = bits + checksum                        # 132 bits for 12 words
    return [WORDS[int(all_bits[i:i + 11], 2)] for i in range(0, len(all_bits), 11)]
```

```python
>>> " ".join(entropy_to_words(bytes.fromhex("7f" * 16)))
'legal winner thank year wave sausage worth useful legal winner thank yellow'
```

With real random bytes, you would call `entropy_to_words(secrets.token_bytes(16))` and get 12 words. With 32 bytes, you get 24.

### Step 4: the last word is not free

Now to the question I find the most fun. If you choose the first 11 words yourself, which words can be the 12th?

The first 11 words carry $$11 \times 11 = 121$$ bits. But we need 128 bits of entropy, so 7 more bits are needed. The last word has 11 bits: 7 for the entropy and 4 for the checksum. You can choose the 7 bits freely, but the 4 checksum bits are **fixed by the math**, because they are the start of the hash of the whole entropy.

So the number of valid last words is:

$$
\text{valid last words} = 2^{\,11 - CS}
$$

For 12 words, $$CS = 4$$, so there are $$2^7 = 128$$ valid words out of 2,048. That is 1 in 16. For 24 words, $$CS = 8$$, and only $$2^3 = 8$$ words out of 2,048 are valid, which is 1 in 256.

This also tells you the chance that 12 random words make a valid phrase: $$2^{-CS} = 1/16$$.

The way to find the last word is:

1. Convert the first 11 words to 121 bits.
2. Pick 7 bits for the end of the entropy (any value from 0 to 127).
3. Compute the SHA-256 hash of the full 128 bits and take its first 4 bits.
4. Join the 7 bits and the 4 bits. This gives an 11-bit number, which is your last word.

Let me try three choices of the 7 free bits, using the first 11 words from our example (`legal winner thank year wave sausage worth useful legal winner thank`):

| Free 7 bits | Hash starts with | Checksum (4 bits) | Last word |
|---|---|---|---|
| 0000000 | 38 | 0011 | about |
| 1111111 | 87 | 1000 | yellow |
| 1010101 | c9 | 1100 | process |

All three phrases are valid, and so are 125 more. The orange squares below are the 128 words that work for these 11 words. They look scattered, because the SHA-256 hash behaves like a random function.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/seedphrase-last-word.png" alt="Grid of 2048 squares for the whole word list, with 128 orange squares marking the valid last words" />
  <figcaption>Figure 4: For these 11 words, 128 of the 2,048 possible words give a valid phrase.</figcaption>
</figure>

Here are the functions that check a phrase and list all valid last words:

```python
def is_valid(words: list[str]) -> bool:
    all_bits = "".join(to_bits(WORDS.index(w).to_bytes(2, "big"), 16)[5:] for w in words)
    ent_bits = len(all_bits) * 32 // 33
    entropy = int(all_bits[:ent_bits], 2).to_bytes(ent_bits // 8, "big")
    checksum = to_bits(hashlib.sha256(entropy).digest(), 256)[: ent_bits // 32]
    return all_bits[ent_bits:] == checksum


def valid_last_words(first_words: list[str]) -> list[str]:
    prefix = "".join(to_bits(WORDS.index(w).to_bytes(2, "big"), 16)[5:] for w in first_words)
    total_words = len(first_words) + 1
    ent_bits = total_words * 11 * 32 // 33
    cs_bits = ent_bits // 32
    free_bits = 11 - cs_bits                          # bits we can choose freely

    result = []
    for free in range(2 ** free_bits):
        bits = prefix + bin(free)[2:].zfill(free_bits)
        entropy = int(bits, 2).to_bytes(ent_bits // 8, "big")
        checksum = to_bits(hashlib.sha256(entropy).digest(), 256)[:cs_bits]
        result.append(WORDS[int(bits[len(prefix):] + checksum, 2)])
    return sorted(result, key=WORDS.index)
```

```python
>>> words = "legal winner thank year wave sausage worth useful legal winner thank yellow".split()
>>> is_valid(words)
True
>>> is_valid(words[:-1] + ["abandon"])
False
>>> candidates = valid_last_words(words[:-1])
>>> len(candidates), candidates[:6]
(128, ['about', 'admit', 'age', 'amazing', 'analyst', 'apple'])
>>> len(valid_last_words(["abandon"] * 23))      # a 24-word phrase
8
```

A few practical points:

- **Dice wallets.** People who roll dice to create a phrase use exactly this: they pick the first 11 words from their rolls and calculate the last word.
- **The last word is not a secret shortcut.** It has only 7 bits of real entropy, not 11. The total entropy is still 128 bits, which is what matters.
- **Typos get caught.** If you change one word of a valid phrase to a random other word, the checksum still passes only about 1 time in 16. I tested this with 20,000 random changes, and 6.5% of them stayed valid, close to the expected 6.25%. So a wallet notices about 94% of single-word mistakes.
- **A lost word is not the end.** If you forgot one word, the checksum cuts the 2,048 candidates to about 128. That is a small search. But it does not work with two or three lost words, and I would not plan on it.
- **Do not use online calculators for a real phrase.** If a website calculates your last word, it also sees your other 11 words.

### Step 5: from words to a seed

So far we have only made a readable form of the entropy. Wallets do not use the entropy directly. The words go through a slow function called **PBKDF2** with HMAC-SHA512:

$$
\text{seed} = \text{PBKDF2}\big(\text{HMAC-SHA512},\ P = \text{mnemonic},\ S = \text{"mnemonic"} + \text{passphrase},\ c = 2048,\ dkLen = 512 \text{ bits}\big)
$$

In words: the phrase is the password, the salt is the text `mnemonic` plus an optional passphrase, and the function repeats 2,048 times to make guessing slow. The result is 64 bytes (512 bits).

```python
import hmac

def words_to_seed(words: list[str], passphrase: str = "") -> bytes:
    return hashlib.pbkdf2_hmac(
        "sha512",
        " ".join(words).encode("utf-8"),
        ("mnemonic" + passphrase).encode("utf-8"),
        2048,
    )
```

You can check this against another test vector from the specification. The phrase `abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about` with the passphrase `TREZOR` gives this seed:

```
c55257c360c07c72029aebc1b53c05ed0362ada38ead3e3e9efa3708e53495531f09a6987599d18264c1e1c92f2cf141630c7a3c4ab7c81b2f001698e7463b04
```

That is exactly what my function returns.

The passphrase is sometimes called the "25th word". It is optional, but it is powerful: **every different passphrase gives a completely different wallet, and the software never says "wrong passphrase".** It just opens another, empty wallet. This is useful for hiding funds, and dangerous if you forget it.

### Step 6: the master key

The last step is from BIP-32. We run one more HMAC-SHA512, with the fixed key `Bitcoin seed`:

```python
def seed_to_master_key(seed: bytes):
    digest = hmac.new(b"Bitcoin seed", seed, hashlib.sha512).digest()
    return digest[:32], digest[32:]                   # private key, chain code
```

The left 32 bytes are the **master private key**, and the right 32 bytes are the **chain code**. From this pair, wallets create a whole tree of keys using "derivation paths" such as `m/84'/0'/0'/0/0`. This is why one phrase can control thousands of addresses, and why you only need one backup.

### What I take from this

- **A seed phrase is just a number in a readable form.** The 12 words and the 128-bit number are the same information.
- **The checksum is for humans, not for security.** It catches typos. It does not make the phrase harder to guess.
- **All of the security is in the randomness.** 128 bits is huge, but only if they are really random. A weak generator can turn $$2^{128}$$ into $$2^{25}$$.
- **The last word is a good exercise.** It shows how a hash function can act as a "check digit", like the last digit of a credit card number or a book ISBN.

If you want to learn more, try changing the code: build a 24-word phrase, make your own dice-based phrase with test values, or write the full path from the seed to a Bitcoin address. But please keep your experiments away from real money, and keep real phrases away from your computer's clipboard and your screenshots.

**References**
- [BIP-39: Mnemonic code for generating deterministic keys](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki), including the test vectors used above.
- [BIP-39 English word list](https://github.com/bitcoin/bips/blob/master/bip-0039/english.txt)
- [BIP-32: Hierarchical Deterministic Wallets](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki)
