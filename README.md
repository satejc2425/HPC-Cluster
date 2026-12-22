# HPC-Cluster
Building cluster Step by Step
DNS in the HPC Cluster
The cluster uses a BIND9 DNS server for its domain param.com. It lets every node reach the others by name (for example master1 or compute-01) instead of remembering IP addresses. This matters for Slurm, which refers to controllers and compute nodes by hostname.
Why DNS is used here
·	Consistent names: every node resolves the same hostnames to the same IPs.
·	Slurm support: controllers (master1, master2) and compute nodes are found by name.
·	Access control: outside users can see only the head node, not the internal cluster.
Split-horizon DNS
One DNS server gives different answers depending on who asks.
Client	What it can resolve	Internet lookups
Internal (192.168.100.0/24)	All cluster hosts	Yes, through forwarders
External (any other IP)	head.param.com only	No

Cluster hosts
Name	Role
head	Head node and DNS server (192.168.100.128)
master1, master2	Slurm controllers
storage	Shared storage
compute-01 to compute-03	Compute nodes
login	Login node

How a query is answered
1.	A client sends a DNS query to the server.
2.	BIND checks the client's IP and picks a view: internal or external.
3.	The view answers only from its own zone files.
4.	Internal clients can also look up internet names through forwarders.
Main parts of the DNS setup
Part	Purpose
ACL	Defines which IPs count as internal
Views	Separate internal and external answers
Forward zone	Name to IP (master1.param.com to its IP)
Reverse zone	IP to name
Forwarders	Upstream DNS servers for internet names

Note
Split-horizon DNS only controls what names are revealed. Network access is still controlled by firewall rules.

