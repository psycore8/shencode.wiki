# ShenCode Arguments and Commands

| **Command** | **Subcommand** | **Short** | **Description**                                                                       |     |
| ----------- | -------------- | --------- | ------------------------------------------------------------------------------------- | --- |
| create      |                |           | create a shellcode using msfvenom                                                     |     |
|             | --cmd          | -c        | msfvenom command line, use quotation marks and equal sign e.g --cmd=\"-p ...\"        |     |
|             | --xor-stub       | -x        | create payload from a raw file, encode with xor, add to xor stub                      |           |
|             | --xor-filename   | -f        | Input file to use with xor stub                                                       |           |
|             | --xor-outputfile | -o        | outputfile for xor stub                                                               |           |
|             | --xor-key        | -k        | the XOR key to use    
| encode      |                |           | Shellcode encoding                                                                    |     |
|             | --filename     | -f        | raw input file with shellcode                                                         |     |
|             | --ror2rol      | -r        | encode windows function hashes to ROL                                                 |     |
|             | --key          | -rk       | ROL key for encoding                                                                  |     |
|             | --xor          | -x        | use additional XOR encoding                                                           |     |
|             | --xorkey       | -xk       | XOR key for encoding                                                                  |     |
|             | --uuid         | -u        | Obfuscate Shellcode as UUID                                                           |     |
| extract     |                |           |                                                                                       |     |
|             | --filename     | -f        | binary input file                                                                     |     |
|             | --outputfile   | -o        | name of the outputfile                                                                |     |
|             | --first-byte   | -fb       | first byte to extract                                                                 |     |
|             | --last-byte    | -lb       | last byte to extract                                                                  |     |
| inject      |                |           | inject shellcode                                                                      |     |
|             | --filename     | -f        | raw input file with shellcode to inject                                               |     |
|             | --processname  | -p        | process name to inject                                                                |     |
|             | --startprocess | -s        | if set, process will be started                                                       |     |
| output      |                |           | create formatted output by filename                                                   |     |
|             | --filename     | -f        | raw input file with shellcode                                                         |     |
|             | --lines        | -l        | adding line offsets                                                                   |     |
|             | --syntax       | -s        | formatting the shellcode, choose between `c, casm, cs, hex, inspect, ps1, py`         |     |
|             | --write        | -w        | write output to the given filename (replacing  `!++BUFFER++!` placeholder in the file |     |
| --output    |                |           | formatting the shellcode in C, Casm, C#, Powershell, python or hex                    |     |
