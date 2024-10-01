# Polymorphic XOR in-memory Decoder

## description

The polymorphic feature provides a multi layer protection from evasion:

1. The raw payload will be encoded by `XOR` with your custom key
2. The encoded payload will be appended to the `XOR`-decoder-stub[^1]
3. Your custom key will be replaced in the stub and appended to EOF
4. The final shellcode will be written to disc

After injection, the stub will decode your payload bitwise, until a NULL-byte is found.

![2024-250-Animation](https://github.com/user-attachments/assets/a480ed92-ffbd-4a9f-b435-b0fb5026fc9d)

Once the decoding is done, your payload will be executed.

## command

```python
python shencode.py xorpoly --input xor-encoded.raw --output output.raw ---key 63
```

[^1]: the stub is based on Ray Doyles work [check this article](https://www.doyler.net/security-not-included/shellcode-xor-encoder-decoder)
