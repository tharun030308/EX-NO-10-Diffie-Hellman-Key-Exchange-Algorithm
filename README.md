# EX-NO-10-Diffie-Hellman-Key-Exchange-Algorithm

## AIM:
To Implement Diffie Hellman Key Exchange Algorithm 

## Algorithm:

1. Diffie-Hellman Key Exchange is used for securely sharing a secret key between two parties over an insecure channel.

2. Initialization: Agree on a large prime number \( p \) and a primitive root \( g \) modulo \( p \) (both are public values).

3. Key Exchange Process: 
   - Each party selects a private key and calculates their public key using the formula \( g^{\text{private key}} \mod p \).
   - Each party then shares their public key with the other.

4. Secret Key Computation: 
   - Each party computes the shared secret key using the received public key and their own private key.

5. Security: The difficulty of computing discrete logarithms ensures that the shared key remains secure even if public values are intercepted.

## Program:
```
#include <stdio.h>

long long power(long long g, long long a, long long p)
{
    long long result = 1;
    for (int i = 0; i < a; i++)
        result = (result * g) % p;
    return result;
}

int main()
{
    long long p, g, a, b, A, B, key1, key2;

    printf("Enter prime number: ");
    scanf("%lld", &p);

    printf("Enter primitive root: ");
    scanf("%lld", &g);

    printf("Enter Alice's private key: ");
    scanf("%lld", &a);

    printf("Enter Bob's private key: ");
    scanf("%lld", &b);

    A = power(g, a, p);
    B = power(g, b, p);

    key1 = power(B, a, p);
    key2 = power(A, b, p);

    printf("Alice's public key: %lld\n", A);
    printf("Bob's public key: %lld\n", B);

    printf("Alice's shared key: %lld\n", key1);
    printf("Bob's shared key: %lld\n", key2);

    return 0;
}
```



## Output:
<img width="280" height="175" alt="image" src="https://github.com/user-attachments/assets/ed3c15a8-158e-4d47-ba65-4c2abe642282" />



## Result:
  The program is executed successfully

