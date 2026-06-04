# Network Troubleshooting - Two Server in the same subnet,There is issue to reach port on one of the server(Hint - firewall-cmd)

## Scenario :

* Both Server A and Server B reside in the same subnet.

* Basic network connectivity is confirmed, as ping tests between the servers succeed.

* OCI Security Lists and NSG configurations are already properly set up.

* However, attempts to connect on specific ports (such as 22 for SSH, 80 for HTTP, and 443 for HTTPS) fail.

* The root cause is likely related to the host-level firewall on the target Linux server (e.g., firewalld), which may be blocking access to these ports.

## Troubleshooting Steps

1.## Check IP Connectivity by ping Command

