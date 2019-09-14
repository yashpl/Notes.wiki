## Port - tools

* 22 - nmap scripts
* 111 - RPC bind 
* 389 - LDAP
* 8067 - IRC services , `ncat <ip> <port>`

## IRC protocol

Can connect to server using `ncat <ip> <port>` then to authenticate type in terminal - 

`PASS blah`

`NICK blah`

`USER blah1 blah2 blah3 : blah4`

Refer RFC document for more, search exploits for info gained. 

## LDAP protocol

**Anonymous login -**

`ldapsearch -x -h <IP>`


## General - tools

* [pspy](https://github.com/DominicBreuker/pspy) - Monitor linux processes without root permissions