# Experiment 9: RSA Algorithm

**Date:** 30-11-2026  
**Language:** C

## Aim
To implement the RSA (Rivest–Shamir–Adleman) encryption algorithm and perform encryption and decryption.

## Algorithm
### Key Generation
1. Select two prime numbers, `p` and `q`.
2. Calculate `n = p × q`.
3. Calculate Euler's totient, `φ(n) = (p − 1)(q − 1)`.
4. Choose `e` such that `1 < e < φ(n)` and `gcd(e, φ(n)) = 1`.
5. Calculate `d`, the modular inverse of `e` modulo `φ(n)`.
6. The public key is `(e, n)`; the private key is `(d, n)`.

### Encryption and Decryption
7. Convert each plaintext character to its numeric character code `m`.
8. Encrypt with `c = mᵉ mod n`.
9. Decrypt with `m = cᵈ mod n`.
10. Convert the recovered values back to characters.

## Mathematical Representation
- Encryption: `E(m) = mᵉ mod n`
- Decryption: `D(c) = cᵈ mod n`
- Key generation: `n = p × q`, `φ(n) = (p − 1)(q − 1)`, and `d × e ≡ 1 (mod φ(n))`

## Program
```c
#include <stdio.h>
#include <string.h>

long long modPow(long long base, long long exp, long long mod)
{
    long long result = 1;
    base %= mod;
    while (exp > 0)
    {
        if (exp % 2 == 1)
            result = (result * base) % mod;
        base = (base * base) % mod;
        exp /= 2;
    }
    return result;
}

int main()
{
    const long long p = 61, q = 53;
    const long long n = p * q;
    const long long phi = (p - 1) * (q - 1);
    const long long e = 17, d = 2753;

    char msg[100];
    long long cipher[100];
    int len, i;

    printf("Enter Text: ");
    scanf("%99s", msg);
    len = strlen(msg);

    printf("\nPublic Key: (%lld, %lld)", e, n);
    printf("\nPrivate Key: (%lld, %lld)", d, n);
    printf("\nOriginal: %s", msg);

    printf("\nEncrypted: ");
    for (i = 0; i < len; i++) {
        cipher[i] = modPow((unsigned char)msg[i], e, n);
        printf("%lld ", cipher[i]);
    }

    printf("\nDecrypted: ");
    for (i = 0; i < len; i++)
        printf("%c", (char)modPow(cipher[i], d, n));

    printf("\n");
    return 0;
}
```

## Sample Output
For input `HI`:
```text
Public Key: (17, 3233)
Private Key: (2753, 3233)
Original: HI
Encrypted: 3000 1486
Decrypted: HI
```

![RSA algorithm sample output](images/output.svg)

> **Output image note:** The supplied PDF has an empty OUTPUT section. This is an illustrative sample run. The small fixed key values are for learning only; they are not suitable for protecting real information.

## Security Note
Practical RSA requires suitably large keys and secure padding. This small demonstration is educational only.

## Result
The C program for RSA encryption and decryption was executed successfully, and the original message was recovered after decryption.
