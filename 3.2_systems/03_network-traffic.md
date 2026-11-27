# Observing Network Traffic on Rapsberry Pi

## Task 1 --- Install tcpdump

Run:

    sudo apt install tcpdump

### Screenshot
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/df996ff9-3bd9-4e84-be6f-cfbad67627ec" />


------------------------------------------------------------------------

## Task 2 --- Capture Network Traffic

Run:

    sudo tcpdump

Let the capture run for about 20 seconds.

### Screenshot

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/f8423b55-e900-4e7b-a1ce-3a3e2188d2ca" />


### Questions

1.  What types of traffic do you observe?
Ans- I observed TCP, ARP, DHCP, DNS and STP traffic. These protocols are used for communication, address resolution, IP address allocation, domain, name resolution and network loop prevention.
2.  Can you identify IP addresses?
Ans:- Yes, I cam identify several IP addresses, including 10.248.172.125 and 10.248.172.140
3.  Do you see DNS queries?
Ans:- Yes,I observed DNS queries and responses, including PTR queries which are used to find hostnames associated with IP addresses.

### Reflection

Explain what network monitoring can reveal about system activity.
Ans:- Network monitoring can reveal how devices communicate, which IP addresses are involved and what protocols are being used. It also helps identify unusual activity, network problems and potential security threats.

------------------------------------------------------------------------

## Task 3 --- Security Discussion

### Questions

1.  Could sensitive information appear in network traffic?
Ans:-Yes, sensitive information such as passwords, usernames and personal details can appear in network traffic, especially when data is transmitted without encryption.
2.  Why is HTTPS important for protecting communications?
Ans:- HTTPS is important because it encrypts data transmitted between a web browser and a server. It helps prevent unauthorised users from reading or modifying sensitive information during transmission.

### Reflection


Describe what you learned about network visibility and security.
Ans:- I learned that network monitoring allows us to observe communication between devices, identify IP addresses and understand different network protocols. I also learned that unencrypted network traffic can expose sensitive information. Therefore, encryption, firewalls and network monitoring are important for maintaining network security.
