---
sidebar_position: 2
---

# Key Types

The PHP JWT Wrapper supports two types of keys for signing and validating JWT tokens:

1. **HMAC Secret Keys**: Faster but less secure
2. **OpenSSL Keys**: More secure but requires more overhead

## HMAC Secret Keys

HMAC keys use a shared secret for both signing and verification. This is a simpler approach but requires the same secret to be available on both the signing and verifying sides.

### Creating an HMAC Secret Key

```php title="Creating HMAC Secret Key"
// Option 1: From a base64-encoded secret (the default)
$secret = new \ByJG\JwtWrapper\JwtHashHmacSecret($base64Secret);

// Option 2: From the raw key bytes, without base64 decoding
$secret = new \ByJG\JwtWrapper\JwtHashHmacSecret($rawKeyBytes, false);

// Option 3: Using the static factory method (same arguments as the constructor)
$secret = \ByJG\JwtWrapper\JwtHashHmacSecret::getInstance($base64Secret);
```

### Key Length

The key — after base64 decoding, unless `$decode` is `false` — must be at least as long as the
hash the algorithm produces. A shorter key is rejected with `Provided key is too short` when a
token is signed or validated:

| Algorithm | Minimum key length |
|---|---|
| HS256 | 32 bytes |
| HS384 | 48 bytes |
| HS512 (default) | 64 bytes |

A base64 string decodes to about three quarters of its length, so a default HS512 key is a
base64 string of 88 characters. Use a random key, not a passphrase: `"your_secret_key"` is 15
bytes and fails with every algorithm.

### Generating a Secure HMAC Secret

For production use, you should generate a secure random key:

```php title="Generating Secure Secret"
// Using the helper method: 64 random bytes, base64 encoded — the length HS512 needs
$secretValue = \ByJG\JwtWrapper\JwtWrapper::generateSecret(64);

// Or using OpenSSL directly
$secretValue = base64_encode(openssl_random_pseudo_bytes(64));
```

## OpenSSL Keys

OpenSSL keys use a public/private key pair. The private key is used for signing tokens, and the public key is used for verification. 
This approach is more secure as the verifying party only needs the public key, not the private key.

### Creating an OpenSSL Key Pair

```php title="Creating OpenSSL Key Pair"
// Option 1: Create from private and public key strings
$jwtKey = new \ByJG\JwtWrapper\JwtOpenSSLKey($privateKeyString, $publicKeyString);

// Option 2: Using the static factory method
$jwtKey = \ByJG\JwtWrapper\JwtOpenSSLKey::getInstance($privateKeyString, $publicKeyString);
```

### Generating OpenSSL Key Pairs

You can generate an RSA key pair using the following commands:

```bash title="Generate RSA Key Pair"
# Generate private key (-m PEM: without it ssh-keygen writes the OpenSSH format, which OpenSSL cannot read)
ssh-keygen -t rsa -m PEM -C "Jwt RSA Key" -b 2048 -f private.pem

# Extract public key
openssl rsa -in private.pem -outform PEM -pubout -out public.pem
```

:::caution
When generating keys, do not set a password for the private key if it will be used in automated processes.
:::

## Available Algorithms

The library supports the following algorithms:

### HMAC Algorithms
- HS256
- HS384 
- HS512 (default)

### OpenSSL Algorithms
- RS256
- RS384
- RS512 (default)
- ES256
- ES256K
- ES384
- PS256

The list comes from the Firebase JWT library (`JWT::$supported_algs`); call
`availableAlgorithm()` on a key to get the algorithms it accepts.

To set a specific algorithm:

```php title="Setting Algorithm"
$hmacSecret = new \ByJG\JwtWrapper\JwtHashHmacSecret($secret, true, 'HS384');
$rsaKey = new \ByJG\JwtWrapper\JwtOpenSSLKey($privateKey, $publicKey, 'RS384');
```

## See Also

- [Creating Tokens](creating-tokens.md) - Learn how to use these keys to create JWT tokens
- [Validating Tokens](validating-tokens.md) - Understand how to validate tokens using these keys 