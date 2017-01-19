# How to fake a domain name in a container #

As in a normal system, a container's system has a /etc/hosts that can be used to fake a domain name and bind it to an IP.
But unfortunately each time a container start, this file is rewrited by docker, deleting any change you made.

To deal with this you can add a and customize a start script in your project bundle : 
```bash
#!/bin/bash

. $(dirname "$0")/../../_common.sh

include_files

echo -e '172.18.0.11\my-domain-name-1.local' >> /etc/hosts
echo -e '172.18.0.10\my-domain-name-2.local' >> /etc/hosts
```

This way, every time a Shore environment starts starting a docker container, the /ect/hosts' rules are re-appended to it.