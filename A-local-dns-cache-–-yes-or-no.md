A quick explanation of who is writing this: I retired from my job as an IT teacher before I knew about ltsp. Since then I have helped set up many labs with ltsp, usually with less than 20 clients and always with only one server that was also the leader’s pc. I am a simple user, not a developer.

I entirely agree that the default set up should not include such a cache. In the spirit of “less is more” the simpler the default is the more easily useable it is for all the possible configurations you, the target group, will eventually have.

Dnsmasq is like a swiss army knife and yet has a simple conf file in which to manipulate the possibilities. Thus the command

     ltsp dnsmasq

generates /etc/dnsmasq.d/ltsp-dnsmasq.conf and makes use of 5 options. It is equivalent to

    ltsp dnsmasq -–dns=0 -–proxy-dhcp=1 -–real-dhcp=1 -–tftp=1

the fifth option is a space separated list of dns servers that only applies to the server and not including this option defaults to allowing the server to autodetect these servers.

The option dns=0 means that dnsmasq will not act as the local dns cache. For some it could be better to activate this option since a local dns cache allows for a quicker response for those web pages asked for on a second or further request. Also, when dnsmasq acts as a local dns cache there opens the further possibility of blocking undesirable web pages.

So when I setup ltsp where the server has only one network interface (nic) I use:

      ltsp dnsmasq -–dns=1 -–proxy-dhcp=1

and for two nics:

      ltsp dnsmasq -–dns=1 -–proxy-dhcp=0

which activates the local dns cache for the server and insert the line:

    DNS=1

in /etc/ltsp/ltsp.conf under the heading:

     [common]
     DNS=1

which then gives the clients access to this cache.

Once I make these alterations I need to run the commad:

     ltsp initrd

Whenever we edit these files this command then allows the clients to see them. Otherwise they go on as if we never made the changes.

Richard Kweskin 08-Oct-2019