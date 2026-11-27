# Exploring the CIA Triad

## Objective

Understand the **Confidentiality, Integrity and Availability (CIA)** principles using practical tasks on a Raspberry Pi.

---

# Part 1 – Confidentiality

1. Create a confidential file.

    ```bash
    nano secrets.txt
    ```

1. Write some confidential information.

1. Save the file.

1. Now restrict access:
    ```bash
    chmod 600 secrets.txt
    ```
1. Check permissions:
    ```bash
    ls -l secrets.txt
    ```

**Questions**
- Who can read this file?
Ans:-Only file owner and privileged users such as root can read this file.
- How does file permission protect confidentiality?
Ans:-File permissions protect confidentiality by preventing unauthorised users from accessing sensitive information.

## Part 2 – Integrity

1. Create a hash of the file.
    ```bash
    sha256sum secrets.txt
    ```
    _What does "hash" do?
Ans:- A hash converts the contents of a file into a fixed-length digital fingerprint. It helps verify data intergrity by detecting whether the file has been modified.

1. Save the output.

1. Modify the file.
    ```bash
    nano secrets.txt
    ```

1. Run the hash again.


** Questions**
- Did the hash change?
Ans:-Yes, the hash changes when the contents of the file are modified, even if only one character is changed.
- Why do security systems use hashing?
Ans:- Security system use hashing to ensure data integrity and detect unauthorised modifications by comparing the original hash with the current hash of a file.


# Part 3 – Availability

1. Check system uptime:
    ```bash
    uptime
    ```

1. List running processes:
    ```bash
    top
    ```

**Questions**
- Why is system uptime important?
Ans:-System uptime is important because it indicates how long a system has been running without interruption. High uptime helps ensure that services remain available and reliable for users.
- What happens if a system is unavailable?
Ans:- If a system is unavailable, users cannot access its services or information. This can cause disruption, reduces productivity and financial losses.

## Deliverables
Include:
- Screenshot of file permissions
- Screenshot of hash results
- Answers to questions
- Reflection
    >Explain how this activity demonstrated the CIA triad.

