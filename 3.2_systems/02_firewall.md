# Basic Firewall Configuration

## Task 1 --- Install the Firewall

Run:

    sudo apt install ufw

### Screenshot
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/bd51babd-b7d2-4cba-8cea-556e29c1ce5d" />

(Add screenshot)

------------------------------------------------------------------------

## Task 2 --- Enable the Firewall

Run:

    sudo ufw enable

### Screenshot

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/a0e68f24-e6ae-42a5-af5c-564c9d5094c1" />


### Questions

1.  What message appears after enabling the firewall?
Ans:- Firewall is active and enabled on system startup.
2.  Why are firewalls important?
Ans:- Firewalls are important because theyb protect computers and networks from unauthorised access by monitoring and outgoing network traffic.

------------------------------------------------------------------------

## Task 3 --- Allow SSH Access

Run:

    sudo ufw allow ssh
    sudo ufw status

### Screenshot
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/617aa9fb-c7a5-4081-986c-ad9d953ef71b" />


### Questions

1.  What rule was added?
Ans:- A firewall rule was added to allow incoming SSH connections through TCP port 22 for both IPv4 and IPv6.
2.  Why must SSH be allowed?
Ans:- SSH must be allowed when remote access is required so that authorised users access and manage the raspberry pi from another computer.

### Reflection

Explain how firewalls help protect systems from unauthorised access.
Ans:- Firewalls protect systems by monitoring and filtering network traffic based on security rules. They bloack unwanted connections whiole allowing permitted traffic, This helps prevent unauthorised access and reduces the risk of cyberattacks.

