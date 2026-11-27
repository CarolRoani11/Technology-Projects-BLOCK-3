Y
# Password Security

## Task 1 --- Test a Weak Password

Run:

    echo "password123" | cracklib-check

### Screenshot

(Add screenshot here)

### Questions

1.  What does the tool say about the password?
Ans:- cracklib-check reports that password123 is based on a dictionary word.
2.  Why is this password weak?
Ans:- This password is weak because it combines the common word password with the predictable number sequence 123. Adding those digits still leaves a pattern that's easy to guess.
### Reflection

Explain why weak passwords are dangerous.
Weak passwords are dangerous because they are easier to guess. If someone guessess a password, they could sign in without permission and access private information.Reusing that password puts other accounts at risk too.
------------------------------------------------------------------------

## Task 2 --- Test a Strong Password

Run:

    echo "Tr4!nBicyclePlanet" | cracklib-check

### Screenshot

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/13255c25-999a-40d4-93eb-78ecfcd7ccfd" />


### Questions

1.  What result did the tool return?
Ans:- cracklib-check returned ok, meaning the password that I entered passed the tool's checks.
2.  What characteristics make this password stronger?
Ans:- Its longer than password123 and combines several unrealated words. It also includes uppercase and lowercase, a number and a symbol.

### Reflection

Describe at least three characteristics of strong passwords.
A atrong passwrod is long, hard to predict and unique to each account. Length and unpredictibility make it harder to guess, using a different password for each acount limits the damage if one is exposed.
------------------------------------------------------------------------

## Task 3 --- Password Analysis

Evaluate the following passwords:

-   123456
-   qwerty
-   P@ssword1
-   correcthorsebatterystaple

### Questions

1.  Which passwords are weak?
Ans:- 123456 is a simple number sequence, qwerty follows a keyboard pattern, and P@sswod1 uses predictable changes to the common word.
2.  Which password is strongest?
3.  Why?

### Reflection

Explain what you learned about password strength.
