In this session, the objective is to explore more from inside the web server.

In the previous session, we discovered that there is one internal network connected to the web server.

![interfaces.png](./interfaces.png)

We know the fixed IP for the web server is `10.10.10.5`.
In the course, the professor assumes a lot of information, but I will try to keep it as realistic as possible.\
Knowing that `10.10.10.5` is on an internal network (since it is unreachable from our Kali) and could be a subnet of a larger network, I will try to look for other IPs that could be online on this network. For this, I will be using `nmap` with the `-sN` flag on the subnet range `0/24`.

![host_discoveries.png](./host_discoveries.png)

Here we can see another host alive with IP `10.10.10.4`.

Although we are on the web server, it is far more comfortable to work from our machine. For that, I set up a `proxychains` configuration to do port forwarding so I can access this subnet from my Kali attacker machine.

For this scenario, I will use credentials that, in real cases, we can assume might be leaked in some breach or by a disgruntled ex-employee.

![rdp_cli.png](./rdp_cli.png)

I chose to connect via RDP.

Once connected, I started to look around the machine.

![rpd_whoami](./rdp_whoami.png)

I checked the user that I connected as and the permissions that it has.

I did a simple host discovery.

![host_discoveries_rdp.png](./host_discoveries_rdp.png)

I discovered `10.10.10.2`.

Also, looking into the `Users` folders, I discovered two admins.

From here, we need to take a step back and plan our next steps:

- Privilege escalation?
- Maintaining persistence?
- Moving laterally?
- Full compromise?

All those questions depend on our objective and the scope that is given to us.

For this session, I will end here for now.

![State_so_far](./state_so_far.jpeg)