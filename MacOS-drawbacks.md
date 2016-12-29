## What is it all about ##

Basically, until v0.3.0 Shore did not use [Docker port binding to host](https://docs.docker.com/engine/userguide/networking/default_network/binding/) but static IP addresses through a custom network bridge.

From my point of view, using static IPs is far more convenient than port binding, for instance to spoof a domain name to your container IP in /etc/hosts file.

While my first tries for making Shore running on MacOS I stubble upon kind of a [Docker for Mac network glich](https://docs.docker.com/docker-for-mac/networking/#/per-container-ip-addressing-is-not-possible) : container Static IP addressing does not work on mac (well, not exactly, but static IP are defined in kind of a VM called "Moby" and are not reachable from host itself): Flub ! 

On Docker for Mac, port mapping is the only (cursed) way to reach your container from host. So, to be able to run Shore on MacOS I had to implement port binding on shore since v0.3.0, but I won't promote/explain this option in the documentation except here.

## How to fiddle with port binding ## 

[To write] ... ASAP :)



