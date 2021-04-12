https://linuxhint.com/check_memory_usage_process_linux/

`$ ps -o pid,user,%mem,command ax | sort -b -k3 -r`

`$ sudo pmap 917`