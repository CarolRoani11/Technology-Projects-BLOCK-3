# Exploring Your System's Security

## Task 1 --- List System Users

Run:

    cat /etc/passwd

### Screenshot

(Add screenshot here)

### Questions

1.  How many users exist on the system?
Ans:-38
2.  Which accounts appear to be system accounts?
Ans:- The two regular login accounts shown are 'pithinkers' and 'makermavericks'. And rest of accounts are daemon, www-data, systemd-networks,messagebus and sshd.
3.  Why do operating systems create system accounts?
Ans- Operating system creates system accounts so services can run with their own permissions and access only the resources they neeed.

### Reflection

Explain why understanding system users is important for cybersecurity.
Understanding system is important for cybersecurity because knowing which accounts should be on the system helps me spot unexpected accounts and check who has access to sensitive files.
------------------------------------------------------------------------

## Task 2 --- Inspect Running Processes

Run:

    ps aux

### Screenshot

(Add screenshot here)

### Questions

1.  Which processes are running as `root`?
Ans: All the processes with user as root is being run as root.
2.  Why can processes running as root be dangerous?
Ans:- A process running as root has administrator privilages. If it has a bug or is compromised, it can affect the whole system, including files and settings used by other accounts.
3.  What could happen if a malicious program ran with root privileges?
Ans:- If a malicious program ran with out privilages then it could read private files, change or delete important system files, or disable securtiy controls.

### Reflection

What did you learn about system processes and security?
I learnt that every running process is associated with a user account. Checking which processes run as root helps me spot programs that might have more access than they need.
------------------------------------------------------------------------

## Task 3 --- Identify Open Network Ports

Run:

    ss -tuln

### Screenshot

(Add screenshot here)

### Questions

1.  Which ports are open?
Ans:- The TCP listening ports are 22, 111, 1883, and 5201. And the UDP ports are 111, 5353, 37719, 50153.
2.  Which services appear to be listening?
Ans:-22/TCP(SSH,used for remote login), 111/TCP and 111/UDP(rcpnind, used to locate RPC service), 1883/TCP(MQTT,likely mosquitto. It listens on loopback adressess, so it's reachable from the Pi itself.
3.  Why might open ports represent a security risk?
Ans:- An open port lets a service receive network traffic. if the service is reachable and has a vulnerability or weak authentication, someone could use it to gain unauthorised access.


### Reflection

Explain the relationship between open ports and potential attack
surfaces.
I learnt that each service reachable over the network adds to the system's attack surface, meaning the ways someone could try to access it. Closing unused ports or limiting who can reach them reduces that exposure.
