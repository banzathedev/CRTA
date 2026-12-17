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

using PowerView 

i listed users on domain 
![Users](users_powerview.png)

then get domain an for my suprise the ip `10.10.10.2` is the DC 
![Domain Discovery](domain_discovery.png)

also take the oportunity to get the domain SID 
![Domain SID](Domain_SID.png)


From here, we need to take a step back and plan our next steps:

- Privilege escalation?
- Maintaining persistence?
- Moving laterally?
- Full compromise?

All those questions depend on our objective and the scope that is given to us.

But escalate privileges and move laterally would be common choises here. 

For this session, I will end here for now.

![State_so_far](./state_so_far.jpeg)

## Remediation

* **Least Privilege & RDP Access Control (`Remote Desktop Users`):**
  * Apply the principle of least privilege so accounts only receive the permissions strictly required for their role.
   eg:restricting remote desktop access solely to users the realy need, and ensure to be monitoring user activities.
  * Avoid reusing or leaving active credentials exposed from leaks or former employees; enforce strong passwords, regular credential rotation, and MFA/NLA (Network Level Authentication) on RDP.
  * Restrict RDP access via firewall rules/allowlists so it is only reachable from authorized administrative jump hosts or subnets.
* **Internal Network Segmentation & Lateral Movement Prevention:**
  * Segment internal subnets (such as hosts `10.10.10.5`, `10.10.10.4`, and `10.10.10.2`) using host firewalls, VLANs, and strict ACLs to limit lateral movement and host discovery from compromised systems.
  * Restrict unnecessary administrative/remote protocols (like RDP and SMB) between internal workstations and servers, and monitor anomalous internal connections or port forwarding/tunneling activity.
* **User Profile & Sensitive Data Hardening:**
  * Review and restrict permissions on user profile directories (`Users` folders) and sensitive local files so standard users cannot enumerate account details or access unauthorized data.
