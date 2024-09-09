# output shellcode in different styles

## command

`python shencode.py output --filename shell.raw --syntax {inspect, [c, casm, cs, ps1, py, hex]}`
## language based

### C++

`--syntax c`

```stylus
[*] processing shellcode format...
"\x55\x48\x89\xe5\x48\x83\xec\x40\x48\x31\xc0\x48\x89\x45\xf8\x48"
"\x89\x45\xf0\x48\x89\x45\xe8\x48";
[+] DONE!
```

### C Inline ASM

`--syntax casm`

```stylus
[*] processing shellcode format...
".byte 0x55,0x48,0x89,0xe5,0x48,0x83,0xec,0x40,0x48,0x31,0xc0,0x48,0x89,0x45,0xf8,0x48\n\t"
".byte 0x89,0x45,0xf0,0x48,0x89,0x45,0xe8,0x48"
[+] DONE!
```

### C\#

`--syntax cs`

```stylus
[*] processing shellcode format...
0x55,0x48,0x89,0xe5,0x48,0x83,0xec,0x40,0x48,0x31,0xc0,0x48,0x89,0x45,0xf8,0x48
0x89,0x45,0xf0,0x48,0x89,0x45,0xe8,0x48
[+] DONE!
```


### Hex

`--syntax hex`

```stylus
[*] processing shellcode format...
554889e54883ec404831c0488945f8488945f0488945e848
[+] DONE!
```
### Powershell

`--syntax ps1`

```stylus
[Byte[]] $buf = 0x55,0x48,0x89,0xe5,0x48,0x83,0xec,0x40,0x48,0x31,0xc0,0x48,0x89,0x45,0xf8,0x48
0x89,0x45,0xf0,0x48,0x89,0x45,0xe8,0x48
```

### Python

`--syntax py`

```stylus
[*] processing shellcode format...
buf =  b''
buf += b'\x55\x48\x89\xe5\x48\x83\xec\x40\x48\x31\xc0\x48'
buf += b'\x89\x45\xf8\x48\x89\x45\xf0\x48\x89\x45\xe8\x48'
buf += b''
[+] DONE!
```

## additional outputs

### inspect

If you want to analyze a shellcode, try to use the `--syntax inspect` command. This will display 8 byte per line with additional offsets.

```stylus
[*] processing shellcode format...
0x00000000: 55 48 89 e5 48 83 ec 40
0x00000008: 48 31 c0 48 89 45 f8 48
0x00000016: 89 45 f0 48 89 45 e8 48
0x00000024:
[+] DONE!
```

### lines

You can add lines/offsets to your output for a better readability and analysis with `--lines --syntax c`

```stylus
[*] processing shellcode format...
0x00000000: "\x55\x48\x89\xe5\x48\x83\xec\x40\x48\x31\xc0\x48\x89\x45\xf8\x48"
0x00000016: "\x89\x45\xf0\x48\x89\x45\xe8\x48";
[+] DONE!
```

### write output in a template

You can prepare files to replace a variable with the generated output:

- TemplateFile.cpp:
```cpp
unsigned char buf[] =
!++BUFFER++!
```

`--syntax c --write TemplateFile.cpp` will replace `!++BUFFER++!` with the generated output:

```cpp
unsigned char buf[] =
"\x90\x01\..\xff";
```