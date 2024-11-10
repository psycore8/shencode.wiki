# AES Encryption Module

## Description

En-/Decrypt Shellcodes with AES

## Command

`python shencode.py --mode {encode,decode} --input file.txt --output file.aes --key S3cr3tP4ss`

## Example

```python
python shencode.py --mode encode --input reverse.raw --output reverse.aes --key 7n8oH_Hno8je4

[*] AES Encryption Module
[*] File reverse.raw loaded, size of shellcode 250 bytes
[+] AES encrypted shellcode created in reverse.aes
[+] [AES-ENC] Input: reverse.raw - e9b9c2fa1bf0b5e40cc4c4c61c94ed14ef177ad2
[+] [AES-ENC] Output: reverse.aes - bed8da6a25ae69afcf238778cdadabe94ae092c4
```