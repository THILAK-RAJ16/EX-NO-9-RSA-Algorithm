# EX-NO-9-RSA-Algorithm

```text
EX-NO-9 – RSA ALGORITHM
NAME: THILAK RAJ . P (212224040353)
DATE: 30/11/2026
AIM
To implement the RSA (Rivest–Shamir–Adleman) encryption algorithm and perform encryption and decryption.
ALGORITHM
RSA is a public-key cryptographic algorithm. It uses a public key for encryption and a private key for decryption. Its security is based on the difficulty of factoring the product of two sufficiently large prime numbers.
Key Generation
1. Select two prime numbers, p and q.
2. Calculate n = p × q.
3. Calculate the Euler totient, φ(n) = (p − 1)(q − 1).
4. Choose a public exponent e such that 1 < e < φ(n) and gcd(e, φ(n)) = 1.
5. Calculate the private exponent d, where d is the modular inverse of e modulo φ(n).
6. The public key is (e, n), and the private key is (d, n).
Encryption
7. Convert each plaintext character into its numeric character code m, where 0 ≤ m < n.
8. Calculate the ciphertext using c = mᵉ mod n.
Decryption
9. Use the private key to calculate m = cᵈ mod n.
10. Convert the recovered numeric values back into characters to obtain the plaintext.
MATHEMATICAL REPRESENTATION
Encryption: E(m) = mᵉ mod n
Decryption: D(c) = cᵈ mod n
Key generation: n = p × q, φ(n) = (p − 1)(q − 1), d × e ≡ 1 (mod φ(n))
SECURITY FOUNDATION
RSA security relies on the computational difficulty of factoring a large composite number n into its prime factors p and q. Real-world RSA requires suitably large keys and secure padding. The small values used in this laboratory demonstration are only for learning and must not be used to protect real information.
PROGRAM (C)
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
for (i = 0; i < len; i++)
{
cipher[i] = modPow((unsigned char)msg[i], e, n);
printf("%lld ", cipher[i]);
}
printf("\nDecrypted: ");
for (i = 0; i < len; i++)
printf("%c", (char)modPow(cipher[i], d, n));
printf("\n");
return 0;
}
OUTPUT
RESULT
Thus, the C program for RSA encryption and decryption was executed successfully, and the original message was recovered after decryption.
```

## Sample output

![Sample output](images/output.svg)

*Illustrative sample run; the supplied PDF did not include an output screenshot.*
