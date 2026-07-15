# RSA: Weak Prime Factorization

**Challenge Type:** Cryptography  
**Difficulty:** Medium  
**Tools:** Python, sympy / factordb

## Description

We are given `n` (2048-bit RSA modulus) and `e = 65537`, along with the ciphertext `c`. The objective is to recover the plaintext by factoring `n`.

## Solution

### Step 1: Analyze n

The modulus `n` is suspiciously small for 2048 bits and may be constructed from weak primes. We check if `n` exists in public factorization databases:

```python
import requests

n = 0x...  # given modulus
r = requests.get(f"http://factordb.com/api?query={n}")
data = r.json()
if data.get("status") == "FF":
    factors = [int(f[0]) for f in data["factors"]]
    p, q = factors[0], factors[1]
    print(f"p = {p}")
    print(f"q = {q}")
```

### Step 2: Decrypt

```python
from Crypto.PublicKey import RSA
from Crypto.Cipher import PKCS1_OAEP
import libnum

phi = (p - 1) * (q - 1)
d = pow(65537, -1, phi)
m = pow(c, d, n)
plaintext = libnum.n2s(int(m))
print(plaintext.decode())
```

### Step 3: Get Flag

Running the script reveals the plaintext containing the flag.

## Key Takeaways

- Always check FactorDB before attempting heavy factorization
- RSA with weak primes (close together, small difference) is trivially breakable
- Use `pycryptodome` or `libnum` for RSA operations in Python
