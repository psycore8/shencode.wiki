
# encode shellcode

## encode msf internal ROR13 hashing to custom ROL

`encode --filename shell.raw --outputfile shell.enc --ror2rol --key 33`

### example output

```stylus
[+] Reading shellcode
[+] Changing ROR key
[*] Shellcode size: 274
[*] Writing bytes to file: dev\sc.tmp
[+] encoded shellcode created in dev\sc.tmp
[+] DONE!
```

## hide shellcodes in QR-Code images

`encode --filename shell.raw --outputfile shell.enc --qrcode`

### example output

```stylus
[+] reading calc2.raw successful!
[*] try to set output filename to: dev\qr3.png
Shellcode Size: 508
[+] QR-Code creation successful: dev\qr3.png
[+] DONE!
```

## obfuscate as UUIDs

`encode --filename shell.raw --uuid`

### example output

```stylus
[*] try to open file
[+] reading calc2.raw successful!
[*] try to generate UUIDs
std::vector<std::string> sID = {
"554889e5-4883-ec40-4831-c0488945f848",
"8945f048-8945-e848-8945-e0488945d848",
"8945d048-8945-c850-48b8-57696e457865",
"631148c1-e008-48c1-e808-50488965d848",
"31c0b060-6548-8b00-488b-4018488b4020",
"488b0048-8b00-488b-4020-4889c34831c9",
"8b433c48-01d8-4831-c980-c1888b040848",
"01d88b48-1448-894d-f88b-481c4801d948",
"894df08b-4820-4801-d948-894de88b4824",
"4801d948-894d-e048-31c0-4831c9488b75",
"d8488b7d-e8fc-8b3c-8748-01dfb108f3a6",
"740948ff-c048-3b45-f875-e2488b4de048",
"8b55f066-8b04-418b-0482-4801d8eb0048",
"31d24831-c951-48b9-6361-6c632e657865",
"514889e1-b201-4883-e4f0-4883ec20ffd0",
"4883c438-4883-c418-4883-c4085dc3" };
[+] DONE!
```

## encode with XOR

`encode --filename shell.raw --outputfile shell.enc --xor --xorkey 96`

### example output

```stylus
[*] Reading shellcode
[108, 113, 176, 220, 113, 186, 213, 121, 113, 8, 249, 113, 176, 124, 193, 113, 176, 124, 201, 113, 176, 124, 209, 113, 176, 124, 217, 113, 176, 124, 225, 113, 176, 124, 233, 113, 176, 124, 241, 105, 113, 129, 110, 80, 87, 124, 65, 92, 90, 40, 113, 248, 217, 49, 113, 248, 209, 49, 105, 113, 176, 92, 225, 113, 8, 249, 137, 89, 92, 113, 178, 57, 113, 178, 121, 33, 113, 178, 121, 25, 113, 178, 57, 113, 178, 57, 113, 178, 121, 25, 113, 176, 250, 113, 8, 240, 178, 122, 5, 113, 56, 225, 113, 8, 240, 185, 248, 177, 178, 61, 49, 113, 56, 225, 178, 113, 45, 113, 176, 116, 193, 178, 113, 37, 113, 56, 224, 113, 176, 116, 201, 178, 113, 25, 113, 56, 224, 113, 176, 116, 209, 178, 113, 29, 113, 56, 224, 113, 176, 116, 217, 113, 8, 249, 113, 8, 240, 113, 178, 76, 225, 113, 178, 68, 209, 197, 178, 5, 190, 113, 56, 230, 136, 49, 202, 159, 77, 48, 113, 198, 249, 113, 2, 124, 193, 76, 219, 113, 178, 116, 217, 113, 178, 108, 201, 95, 178, 61, 120, 178, 61, 187, 113, 56, 225, 210, 57, 113, 8, 235, 113, 8, 240, 104, 113, 128, 90, 88, 85, 90, 23, 92, 65, 92, 104, 113, 176, 216, 139, 56, 113, 186, 221, 201, 113, 186, 213, 25, 198, 233, 113, 186, 253, 1, 113, 186, 253, 33, 113, 186, 253, 49, 100, 250]
[+] XOR encoded shellcode created in dev\shell.tmp
[+] DONE!
```

